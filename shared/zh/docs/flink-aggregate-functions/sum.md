# SUM

范围：Apache Flink `release-1.19.3`。`SUM` 是分组、窗口或 over 聚合中的一个聚合调用，不是独立的 `StreamExec` 算子，也不存在 `StreamExecSum`。

## SQL 名称、参数与返回类型

签名：`SUM([ALL | DISTINCT] numeric)`，后可接 `FILTER (WHERE predicate)`。默认使用 `ALL`；只接受一个 numeric 参数。

| 输入类型 | SQL 返回类型 | accumulator 中的 sum 字段类型 |
| --- | --- | --- |
| `TINYINT` | `TINYINT` | `TINYINT` |
| `SMALLINT` | `SMALLINT` | `SMALLINT` |
| `INTEGER` | `INTEGER` | `INTEGER` |
| `BIGINT` | `BIGINT` | `BIGINT` |
| `FLOAT` | `FLOAT` | `FLOAT` |
| `DOUBLE` | `DOUBLE` | `DOUBLE` |
| `DECIMAL(p, s)` | `DECIMAL(38, s)` | `DECIMAL(38, s)` |

- Calcite 的 `SqlSumAggFunction` 使用 `ReturnTypes.AGG_SUM`；Flink 的 `FlinkTypeSystem#deriveSumType` 委托给 `LogicalTypeMerging#findSumAggType`。
- 非 decimal 结果保持输入类型，不会把所有整数统一拓宽为 `BIGINT`。SQL 推导会将全局无分组调用或带 FILTER 的调用设为 nullable；其他情况下，推导类型保留输入的 nullability。运行时 `NULL` 语义仍然适用。
- Planner 的 `AggregateCall` 携带 `SqlAggFunction`、参数下标、`distinct`、`filterArg` 和结果类型。`AggregateUtil` 将这些调用转换为 `AggregateInfoList`/`AggregateInfo` 条目。

## NULL 与空输入语义

- `NULL` 参数不改变 sum。全为 `NULL` 的组，或 `FILTER` 未接受任何行的组，结果为 `NULL`。
- 空输入上的全局聚合输出一行，其 sum 为 `NULL`。空输入上的分组聚合不输出任何组记录。
- 输入值为零不同于没有输入。`SUM0`/`SqlSumEmptyIsZeroAggFunction` 是空集返回零的另一个函数，不是 SQL `SUM` 的语义。
- 支持 retraction 的 sum 变体还维护非 `NULL` 输入计数。该计数为零时，其 value expression 返回 `NULL`；外围分组算子另外使用输入记录计数器，在 key 变空时删除 key 并清理状态。

## Planner 选择与生成的 runtime

1. `StreamPhysicalGroupAggregate#translateToExecNode` 推导 `aggCallNeedRetractions`、`generateUpdateBefore` 和 `needRetraction`；同样的调用也可由 local/global 或窗口聚合节点承载。
2. `AggFunctionFactory#createAggFunction` 识别 Calcite 的 `SqlSumAggFunction`。每个调用的 retraction 标志为 false 时，选择类型对应的 `SumAggFunction` 子类；为 true 时，选择对应的 `SumWithRetractAggFunction` 子类。
3. 这些是真实存在的声明式定义，不是独立 runtime 算子。`DeclarativeAggCodeGen` 解析其表达式，`AggsHandlerCodeGenerator#generateAggsHandler` 生成一个查询专用、包含全部聚合调用的 Java `AggsHandleFunction`。
4. `createAccumulators`、`setAccumulators`、`getAccumulators`、`accumulate`、`retract`、`merge` 和最终 `getValue` 都生成在该 handler 中。`SumAggFunction.java` 与 `SumWithRetractAggFunction.java` 提供真实表达式；不能用假设的 imperative 实现代替这条路径。

| 阶段 | 不支持 retraction 的 `SumAggFunction` | `SumWithRetractAggFunction` |
| --- | --- | --- |
| 初始状态 | 一个 nullable `sum` 字段，初值为 `NULL` | nullable `sum = NULL`，另有非空 `BIGINT count = 0` |
| Accumulate | 忽略 `NULL` 参数；首个值初始化 `sum`，后续加上参数 | sum 更新相同，且仅在参数非 `NULL` 时递增 `count` |
| Retract | `retractExpressions` 抛出 `TableException`；该变体不支持 retraction | 忽略 `NULL` 参数；否则减去参数并递减 `count` |
| Merge | 对另一个 partial 的 `sum` 做 null-aware 加法 | 对 sum 做 null-aware 加法，并累加双方 count |
| Finalize | 生成的 `getValue` 返回 `sum` | 生成的 `getValue` 在 `count = 0` 时返回 `NULL`，否则返回 `sum` |

`DeclarativeAggCodeGen` 将 `FILTER` 生成在 accumulate 和 retract 更新之外。`DISTINCT` 先由 `DistinctAggCodeGen` 与 distinct state 处理，再进入 sum 更新；不能把它理解为只在算术表达式中增加一个 boolean。

## 溢出、精度、changelog 与状态

- 整数累加通过 `ScalarOperatorGens` 生成 Java primitive `+`/`-`，不会拓宽为任意精度值。特别是 `BIGINT` sum 在输出前就可能发生 `BIGINT` 溢出。
- Decimal 累加使用聚合专用的 `aggDecimalPlus`/`aggDecimalMinus`，避免普通标量精度规则替换 `DECIMAL(38, s)`。固定 precision 仍可能溢出，不会回退到无界精度。
- `FLOAT`/`DOUBLE` 累加是近似计算，并受 merge/顺序影响；不能要求任意 partial 聚合顺序下都得到逐位相同的结果。
- 在无界分组聚合中，accumulator row 按 key 存在 `GroupAggFunction` 的 `ValueState<RowData>` 中，并纳入 state backend checkpoint。Mini-batch 改变缓冲方式，不改变聚合表达式。
- 新 key 输出 `INSERT`；结果变化输出 `UPDATE_AFTER`，并可按需先输出 `UPDATE_BEFORE`。最后一条输入记录被撤回时输出 `DELETE` 并清理状态。这些是算子行为，不是 `SumAggFunction` 自身输出的记录。
- Local/global 聚合调用生成的 `merge`；存在 merge 并不表示 SQL `SUM` 变成了独立 ExecNode。

## Nexmark q17

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q17.sql` 按 `auction` 和 `DATE_FORMAT(dateTime, 'yyyy-MM-dd')` 对 bid 分组。它恰好有 8 个调用：`COUNT(*)`、3 个带 FILTER 的 `COUNT(*)`、`MIN(price)`、`MAX(price)`、`AVG(price)` 和 `SUM(price)`。

`ddl_gen.sql` 与 `ddl_kafka.sql` 将 `bid.price` 定义为 `BIGINT`，`bid` view 保持该类型。因此 native Flink 将 `SUM(price)` 推导为 `BIGINT`，与 q17 sink 的 `sum_price BIGINT` 字段一致。day 表达式是普通分组键，不是窗口。该 SQL 不是保存下来的物理计划，不能仅凭它断定 local/global 布局或 retraction 变体。

## GFV 映射与本地源码边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java` 将 `SUM` 转为小写 `sum`，并用 Calcite 结果类型构造 `CallTypedExpr`；因此 q17 在此转换点映射为 `BIGINT`。
- `repos/velox4j/src/main/cpp/main/velox4j/init/Init.cc` 中的 `initForFlink` 先调用 `initForSpark`，再调用 `functions::flinksql::registerFunctions`。Spark 聚合注册覆盖 Presto baseline。本地 `repos/velox/velox/functions/flinksql/Register.cpp` 只注册 `regexp_extract`，没有 Flink 专用的 `sum` 覆盖实现。
- 本地注册的 Spark `sum` 签名把所有整数输入映射为 `BIGINT` 状态/结果。这与 q17 的 `BIGINT` 场景一致，但不同于 Flink 的 `TINYINT`、`SMALLINT`、`INTEGER` 结果；q17 类型一致不能推广为通用语义等价。
- GFV shadow `StreamExecGroupAggregate` 中，转换得到的 `aggregates` 列表没有传给 `GroupAggsHandlerNode`。Native `StatefulPlanner` 反而用未完成的 `AggsHandleFunction` 构造 `GroupAggregator`，其 accumulator/value 方法均为 stub。这只能证明映射路径，不能证明 q17 已成功执行。
- `AggregateCallConverter` 将 Velox aggregate mask 设为 `null`，且不转换 `filterArg`；因此不能声称包含 3 个 filtered count 的完整 q17 已具备语义一致性。本页不宣称存在本地运行验证。

## 易混淆点

- SQL `SUM` 空集返回 `NULL`，内部 `SUM0` 返回零。普通 `SUM` 定义不支持 retract，planner 选择的 `SUM_RETRACT` 定义则支持。
- `AggregateCall`、`AggregateInfo`、`DeclarativeAggregateFunction`、生成的 `AggsHandleFunction` 与 `GroupAggFunction` 属于不同层次。
- 同名 Velox/Spark 聚合注册不能证明 Flink 类型、retraction、溢出或 changelog 语义等价。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`，`createAggFunction` 与 `createSumAggFunction`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/SumAggFunction.java`，全部表达式方法。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/SumWithRetractAggFunction.java`，全部表达式方法。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-common/src/main/java/org/apache/flink/table/types/logical/utils/LogicalTypeMerging.java`，`findSumAggType`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` 与 `AggsHandlerCodeGenerator.scala`，表达式到 handler 的生成。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`，`open` 与 `processElement`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/test/resources/org/apache/flink/table/planner/plan/stream/sql/agg/AggregateTest.xml`，`testSum` 与 `testSumWithRetract`。
- GFV 依据：上述 q17 及其 DDL；`repos/velox/velox/functions/sparksql/aggregates/SumAggregate.cpp`、`repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h` 与 `repos/velox/velox/experimental/stateful/agg/GroupAggregator.cpp`。
