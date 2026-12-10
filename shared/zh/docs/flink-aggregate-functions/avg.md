# AVG

范围：Apache Flink `release-1.19.3`。`AVG` 是由分组、窗口或 over 聚合承载的聚合调用，不是独立的 `StreamExec` 算子，也不存在 `StreamExecAvg`。

## SQL 名称、参数、返回类型与 accumulator

签名：`AVG([ALL | DISTINCT] numeric)`，后可接 `FILTER (WHERE predicate)`。默认使用 `ALL`；只接受一个 numeric 参数。

| 输入类型 | Flink SQL 返回类型 | `sum` accumulator 类型 | `count` accumulator 类型 |
| --- | --- | --- | --- |
| `TINYINT` | `TINYINT` | `BIGINT` | `BIGINT` |
| `SMALLINT` | `SMALLINT` | `BIGINT` | `BIGINT` |
| `INTEGER` | `INTEGER` | `BIGINT` | `BIGINT` |
| `BIGINT` | `BIGINT` | `BIGINT` | `BIGINT` |
| `FLOAT` | `FLOAT` | `DOUBLE` | `BIGINT` |
| `DOUBLE` | `DOUBLE` | `DOUBLE` | `BIGINT` |
| `DECIMAL(p, s)` | `DECIMAL(38, max(6, s))` | `DECIMAL(38, s)` | `BIGINT` |

- Calcite 的 `SqlAvgAggFunction` 使用 `ReturnTypes.AVG_AGG_FUNCTION`；Flink 的 `FlinkTypeSystem#deriveAvgAggType` 委托给 `LogicalTypeMerging#findAvgAggType`。
- Flink 并非一律返回 `DOUBLE`：整数输入保留对应整数结果类型，`FLOAT` 返回 `FLOAT`。Decimal precision/scale 来自 decimal 除法推导，不是原样沿用输入类型。
- SQL 推导会将全局无分组调用或带 FILTER 的调用设为 nullable；其他情况下，推导类型保留输入 nullability。与此独立，runtime 在没有计入任何非 `NULL` 值时返回 `NULL`。
- Planner 的 `AggregateCall` 记录 `SqlAggFunction`、参数下标、`distinct`、`filterArg` 和结果类型。`AggregateUtil` 将其转成 `AggregateInfo`，其中包括两个外部 accumulator 字段和结果类型。

## NULL、空输入与 DISTINCT/FILTER

- Accumulate 和 retract 遇到 `NULL` 参数时都不更新 sum 和 count。分母是非 `NULL` 值的数量，而不是输入行数。
- 全 `NULL` 输入、FILTER 未接受任何行、空的全局输入都产生 `NULL`。完全空输入上的分组聚合不产生任何组。
- 空的全局聚合仍有一个结果行。某组最后一条输入被撤回时，外围算子用 `DELETE` 删除该组，不会永久保留一个值为 `NULL` 的组。
- `FILTER` 对生成的 accumulate/retract 代码进行门控。`DISTINCT` 由 `DistinctAggCodeGen` 和 distinct state 在进入底层 average 更新前处理，所以 `AVG(DISTINCT x)` 不等同于 `AVG(x)`。

## Planner 与真实 runtime 实现

1. `AggFunctionFactory#createAggFunction` 匹配 kind 为 `AVG` 的 Calcite `SqlAvgAggFunction`，并按参数类型选择 `AvgAggFunction.ByteAvgAggFunction`、`ShortAvgAggFunction`、`IntAvgAggFunction`、`LongAvgAggFunction`、`FloatAvgAggFunction`、`DoubleAvgAggFunction` 或 `DecimalAvgAggFunction`。
2. 与 SUM 不同，AVG 只有一个声明式函数族，其 `retractExpressions` 对所有受支持类型均有定义，不需要单独的 `AvgWithRetractAggFunction`。
3. `StreamPhysicalGroupAggregate#translateToExecNode` 推导每个调用及输入的 retraction 需求。`AggregateUtil` 创建函数元数据，`AggFunctionFactory` 提供声明式函数。
4. `DeclarativeAggCodeGen` 将函数表达式解析到输入和 accumulator 字段。`AggsHandlerCodeGenerator#generateAggsHandler` 生成查询专用的 Java `AggsHandleFunction`；最终值由 `getValue` 产生，并不存在字面名为 `finalize` 的方法。
5. `GroupAggFunction`、mini-batch、local/global 和窗口 runtime 调用生成的 handler。因此真实源码是 `AvgAggFunction` 的表达式加这条生成路径，而不是假设手写的 `AvgAggFunction#accumulate` 方法。

| 阶段 | `AvgAggFunction` 的真实行为 |
| --- | --- |
| 初始状态 | `sum = 0`，类型为 `getSumType()`；`count = 0`，类型为 `BIGINT`；浮点和 decimal 子类提供相应类型的零字面量 |
| Accumulate | 输入非 `NULL` 时执行 `sum = sum + input`、`count = count + 1`；否则保留两个字段 |
| Retract | 输入非 `NULL` 时执行 `sum = sum - input`、`count = count - 1`；否则保留两个字段 |
| Merge | 将另一个 partial 的 `sum`、`count` 加到当前字段；零值/空 partial 只贡献零 |
| Finalize | `count = 0` 时返回 `NULL`；否则生成 `CAST(sum / count AS getResultType())` |

对于整数输入，公开结果是该除法和 cast 之后的整数类型，所以数学平均值的小数部分不会以 `DOUBLE` 表示。对于 decimal 输入，聚合专用 decimal 加减法保留 AVG sum 类型，不采用普通标量加减法的类型推导。

## 溢出、精度、changelog 与状态

- 整数 sum 更新使用生成的 Java primitive 算术。即使每个输入都是合法 `BIGINT`，`BIGINT` sum 也可能在除法前溢出；AVG 没有任意精度 sum 回退。
- `FLOAT`/`DOUBLE` 的 sum 和除法是近似计算，受 accumulate/merge 顺序影响。NaN 和无穷值遵循生成的浮点算术，而不是 decimal 语义。
- Decimal AVG 使用固定的 `DECIMAL(38, s)` sum 和 `DECIMAL(38, max(6, s))` 结果。除法按目标 scale 舍入；超出固定 precision 的值不会被静默提升为无界 decimal。
- 无界分组聚合中，`(sum, count)` 属于 `GroupAggFunction` 的 `ValueState` 内每个 key 的 accumulator `RowData`，由 state backend checkpoint。DISTINCT 增加独立状态；mini-batch 不改变这些表达式。
- 结果变化由承载它的算子输出为 `INSERT`、`UPDATE_AFTER`、可选的 `UPDATE_BEFORE`，key 变空时输出 `DELETE`。AVG 表达式本身不输出 changelog。
- Merge 支持使 local/global partial 聚合成为可能；聚合调用仍位于这些物理节点内部。

## Nexmark q17：BIGINT 不是 DOUBLE

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q17.sql` 按 `auction` 和 day 分组。它恰好有 8 个调用：`COUNT(*)`、3 个 `COUNT(*) FILTER (...)`、`MIN(price)`、`MAX(price)`、`AVG(price)` 和 `SUM(price)`。

源 DDL `ddl_gen.sql` 和 `ddl_kafka.sql` 将 `bid.price` 定义为 `BIGINT`，`ddl_views.sql` 保持该类型。Native Flink 因此选择 `LongAvgAggFunction`：结果和 sum 均为 `BIGINT`，count 为 `BIGINT`，最终除法后 cast 为 `BIGINT`。这与声明的 `avg_price BIGINT` sink 字段一致；不能将其写成 double-precision average。本页没有假设存在保存的 q17 EXPLAIN。

## GFV 映射及源码可证差异

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java` 将 `AVG` 映射为小写 `avg`，但为 `CallTypedExpr` 硬编码 `new DoubleType()`。这明确不同于 q17 的 Flink `BIGINT` 调用结果，尽管 q17 sink 同样是 `BIGINT`。
- 本地 `repos/velox/velox/functions/flinksql/Register.cpp` 只注册 `regexp_extract`；没有可归功于本地实现的 flinksql AVG。`repos/velox4j/src/main/cpp/main/velox4j/init/Init.cc` 先调用 `initForSpark`，再调用 flinksql 标量注册。
- `initForSpark` 注册的 Spark 聚合 baseline 将整数 AVG 声明为 `DOUBLE`，中间状态为 `row(double,bigint)`。`repos/velox/velox/functions/sparksql/aggregates/AverageAggregate.cpp` 对 BIGINT 输入使用 double sum 和 BIGINT count 状态，并在 count 为零时返回 `NULL`。共享 sum/count 与空集 NULL 的思路相似，但 q17 的结果类型和 sum 精度不同。
- GFV shadow `StreamExecGroupAggregate` 中，转换后的 aggregate 列表没有传入 `GroupAggsHandlerNode`。Native `StatefulPlanner` 用未完成的 `AggsHandleFunction` 构造 `GroupAggregator`；其 create/get accumulator 和 value 方法均为 stub，且 `GroupAggregator` 只调用 accumulate。这些代码没有证明 q17 runtime 语义一致。
- `AggregateCallConverter` 没有把 `filterArg` 转为 Velox mask，因此 q17 的 3 个 filtered count 还构成完整查询的另一项限制。这些只是静态本地源码结论，不表示 GFV 已完成或通过运行验证。

## 易混淆点

- Flink AVG 的结果取决于输入类型；`AVG(BIGINT)` 返回 `BIGINT`，而本地 Spark/Velox baseline 使用 `DOUBLE`。
- AVG 通过声明式表达式支持 retraction，但生成 handler 的调用及输出 row kind 属于承载它的聚合算子。
- 在聚合实现之外编写 `SUM / COUNT`，不自动具备与 `AVG` 相同的类型和精度，整数与 decimal 输入尤其如此。
- 抽象 `AvgAggFunction` 及其类型专属嵌套类真实存在，但其方法返回表达式；可执行 handler 按查询代码生成。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/AvgAggFunction.java`，全部初始化、更新、merge、final 表达式及类型专属子类。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`，`createAggFunction` 与 `createAvgAggFunction`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-common/src/main/java/org/apache/flink/table/types/logical/utils/LogicalTypeMerging.java`，`findAvgAggType`、`findSumAggType` 与 decimal 除法推导。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/calcite/FlinkTypeSystem.java`，`deriveAvgAggType`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` 与 `AggsHandlerCodeGenerator.scala`，生成的 accumulate/retract/merge/getValue 路径。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`，状态与 changelog 调用。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/test/resources/org/apache/flink/table/planner/plan/stream/sql/agg/AggregateTest.xml`，`testAvgOnDifferentTypes` 与 `testAvgWithRetract`。
- GFV 依据：上述 q17 及其 DDL；`repos/velox/velox/functions/sparksql/aggregates/AverageAggregate.cpp`、`repos/velox/velox/functions/lib/aggregates/AverageAggregateBase.h` 与 `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h`。
