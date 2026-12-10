# MIN

范围：Apache Flink `release-1.19.3`、本地 Nexmark SQL 和当前检出的 GFV 源码。下文 GFV 结论均为静态源码观察，不表示结果已验证。

## SQL 契约

| 项目 | 契约 |
| --- | --- |
| SQL 名称与签名 | `MIN(value)`；恰好一个值参数；它是聚合调用，不是标量 `LEAST` 函数 |
| 参数 | 可排序、可比较的值；1.19.3 factory 覆盖 TINYINT、SMALLINT、INTEGER、BIGINT、FLOAT、DOUBLE、DECIMAL、BOOLEAN、CHAR/VARCHAR、DATE、TIME、TIMESTAMP 和 TIMESTAMP_LTZ |
| 返回类型 | Calcite 使用 `ARG0_NULLABLE_IF_EMPTY`：值类型取 ARG0；全局聚合（`groupCount == 0`）或带 FILTER 时强制可空，否则保留 ARG0 原有可空性；decimal 和 timestamp 实现保留各自类型参数 |
| Nexmark 类型 | `price` 和计数字段别名 `num` 是 BIGINT；`DATE_FORMAT(..., 'HH:mm')` 是 VARCHAR；指定的五个查询中只有 q17 直接调用 MIN |
| 限定符 | `AggregateCall` 还可携带 DISTINCT 和 FILTER 元数据；它们不改变 MIN 每组返回一个极值这一事实 |

`MIN(DISTINCT value)` 不可能改变极值，但仍可能影响规划与状态。不能由这种等价性推断实际执行计划。

## NULL 与比较语义

- 忽略 NULL 输入。只含 NULL 的组产生 NULL；对空输入做全局聚合产生 NULL。GROUP BY 不会为空输入凭空创造分组。
- 无 retraction 时，`MinAggFunction#accumulateExpressions` 对 NULL 输入保留旧 accumulator，采用首个非 NULL 值，否则使用 `lessThan(input, min)`。
- 有 retraction 时，`MinWithRetractAggFunction` 使用内部值的 `Comparable#compareTo`；相等值共享一个计数项。
- MIN 返回值，而不是来源行或该行的其他列。并列值对聚合不可区分；选择 bid 的其他列需要另一个关系运算。
- 指定的 q16 MAX 案例比较补零的 `HH:mm` 字符串。同一天内，这种字典序与当日分钟顺序一致；它不是对 TIMESTAMP 做 MIN/MAX。

## Planner：从 AggregateCall 到实现

1. SQL validation 通过 Calcite `SqlStdOperatorTable.MIN` 表示 MIN，它是 kind 为 `SqlKind.MIN` 的 `SqlMinMaxAggFunction`。`AggregateCall` 保存参数下标、类型、名称、DISTINCT 标志和 FILTER 下标。
2. `AggregateUtil#transformToAggregateInfoList` 将调用转成 `AggregateInfo`；`AggFunctionFactory#createAggFunction` 把 `SqlMinMaxAggFunction` 分派到 `createMinAggFunction`。
3. `AggregateUtil#deriveAggCallNeedRetractions` 先依据输入是否包含 update/delete，再在元数据证明输入为 `DECREASING` 时清除 MIN 的 per-call 标志。
4. 该标志为 false 时，factory 选择 planner `MinAggFunction` 的某个有类型的子类，即 `DeclarativeAggregateFunction`；为 true 时选择 runtime `MinWithRetractAggFunction<T>`。
5. 此 tag 中没有 `MinMaxAggFunction` 源码实现。Calcite `SqlMinMaxAggFunction` 是共享的 SQL operator 类，不是合并 MIN/MAX 的 Flink runtime accumulator。

## 官方 runtime 行为

| 模式 | 生命周期操作 | 真实实现 |
| --- | --- | --- |
| 无 retraction | create/reset | 一个 buffer 字段 `min`，由 `initialValuesExpressions` 初始化为 NULL；buffer 类型就是结果类型 |
| 无 retraction | accumulate | `NULL -> min`、首个值 `-> input`，否则为 `input < min ? input : min` |
| 无 retraction | retract | `retractExpressions` 为空；此模式忽略 retraction，仅在 planner 判定无需处理时才有效 |
| 无 retraction | merge | 对 partial accumulator 使用相同的 NULL 规则和 `mergeOperand(min) < min` 比较 |
| 无 retraction | finalize | `getValueExpression` 返回 `min`；不存在字面名为 `finalize` 的方法 |
| Retraction | accumulator | `MinWithRetractAccumulator` 保存可空 `min`、`mapSize` 和 `MapView<T, Long>` 计数 |
| Retraction | accumulate | 跳过 NULL；状态为空或出现更小值时更新 `min`；增加值计数，并在计数从零转为正时增加 `mapSize` |
| Retraction | retract | 跳过 NULL；减少计数；移除零计数项并减少 `mapSize`；状态为空时清空 `min`，当前最小值消失时重扫 map |
| Retraction | merge | 合并极值和逐值计数，处理正/负/零转换，并在合并使当前最小值失效时重扫 |
| Retraction | reset/finalize | `resetAccumulator` 清空所有字段；仅当 `mapSize > 0` 时 `getValue` 返回 `min`，否则返回 NULL |

声明式模式由 `DeclarativeAggCodeGen` 将表达式内联到生成的 `AggsHandleFunction`；`MinAggFunction` 上并没有命令式 Java `accumulate` 方法。Retraction 模式是经命令式聚合代码生成调用的 `BuiltInAggregateFunction`。

## Changelog 与状态

- 非窗口流式分组聚合中，新 key 输出 INSERT；结果变化时输出 UPDATE_AFTER，并按需先输出 UPDATE_BEFORE。禁用 state TTL 时可抑制新旧值相等的结果。
- `GroupAggFunction#processElement` 调用生成 handler 的 `accumulate` 或 `retract`，再调用 `getValue`。记录数归零时输出 DELETE 并清理状态。
- 输入带 retraction 并不强制每个调用都使用基于 map 的实现：per-call monotonicity 可使 MIN 无需 retract。Append-only 输入同样不需要该 map；实现由 planner 选择，而不是由 SQL 拼写选择。
- MIN 的无 retraction buffer 是每个 key/window namespace 一个值。Retraction 状态还保存不同非 NULL 值的计数，因此大小不受单个值限制。
- 两种模式的 MIN 都支持 merge，但可 merge 本身不会创建 local/global operator。分组两阶段规则还分别要求 mini-batch、非 ONE_PHASE 策略以及不满足要求的输入分布。

## Nexmark SQL 覆盖

所有文件位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。以下均为 SQL 事实，不是保存的 EXPLAIN 输出，也不证明选中了哪种 runtime 模式。

| 查询 | MIN 的作用与相关 MAX 边界 |
| --- | --- |
| `q4.sql` | 没有 MIN 调用。内层 `MAX(B.price)` 按 auction id/category 分组并供给按 category 分组的外层 `AVG(Q.final)`；这些用户手写层次不是 local/global 优化 |
| `q5.sql` | 没有 MIN 调用。`MAX(CountBids.num)` 将第二个 HOP/COUNT 分支按 window bounds 分组并以 `num >= maxn` 连接；该 MAX 是非窗口分组聚合候选 |
| `q7.sql` | 没有 MIN 调用。`MAX(price)` 属于 10 秒 event-time TUMBLE；外层等值 join 可选出每一条并列该值的 bid |
| `q16.sql` | 没有 MIN 调用。`MAX(DATE_FORMAT(dateTime, 'HH:mm')) AS minute` 是按 channel/day 分组的 VARCHAR 聚合，不是 TIMESTAMP 聚合或 grouping key |
| `q17.sql` | `MIN(price) AS min_price` 和 `MAX(price) AS max_price` 按 auction/day 分组，与 AVG、SUM 和 COUNT 并列；sink 将两个极值都声明为 BIGINT |

使用真实 DDL 和配置运行 EXPLAIN，才能区分 group、TVF window 和实际的 local/global 节点。

## GFV 映射与边界

- `AggregateCallConverter#toCall` 用 `toLowerCase()` 转换聚合名，映射参数 field access，并用 `AggregateCall#getType` 作为结果类型。因此 MIN 成为名为 `min` 的通用 `CallTypedExpr`，没有 Flink 的 retraction 模式选择。
- `toAggregate` 创建带 raw input type、`mask = null`、空排序列表及原 DISTINCT 标志的 Velox `Aggregate`。它不转换 `filterArg`；该限制关系的是 q16/q17 的 filtered COUNT 邻近调用，而不是 q17 的 MIN 调用自身带 FILTER。
- Shadow `StreamExecGroupAggregate` 虽计算聚合列表，却没有把它传给 `GroupAggsHandlerNode`。Native `GroupAggregator` 接收明确不完整的 `AggsHandleFunction`，其 accumulator/value 方法仍是 stub；因此不能确立 group-aggregate 结果正确性。
- Shadow TVF `StreamExecWindowAggregate` 把调用放入 `AggregationNode(AggregateStep.SINGLE)`，这与相关 q5 HOP COUNT 和 q7 MAX 路径有关，但不是这里的直接 MIN 示例。内部 event-time `localAgg` 也使用 SINGLE，不能作为 planner local/global 的证明。
- 本地 Velox `MinMaxAggregateBase` 实现普通 raw/intermediate min/max 处理。它的存在既不是 Flink 中缺失的 `MinMaxAggFunction`，也不是 GFV 对任意 retract/count-map 的支持。
- 映射 MIN 并不会验证 q17 的 DATE_FORMAT、分组、其他聚合或输出；仅有 MAX 的 q4/q5/q7/q16 也不是 MIN 覆盖。这里不宣称 GFV 结果等价。

## 易混淆点

- MIN 是聚合 ExecNode 的 `aggCalls` 中的一项；不存在独立的 `StreamExecMin` operator。
- q4 的嵌套 MAX/AVG 和 q5 的嵌套 COUNT/MAX 表达用户查询阶段，不是自动 local/global 拆分，也不是额外的 MIN 调用。
- `MinAggFunction` 与 `MinWithRetractAggFunction` 的状态和 retract 行为不同；描述时不可互相替代。
- q5 的外层 MAX 虽以 HOP 结果为输入，仍是非窗口聚合；q7 的 MAX 位于 TVF window aggregation 内；两者都不是 MIN 调用。
- MIN(value) 不同于 `MIN_BY(row, value)`、标量 `LEAST` 和集合函数 `ARRAY_MIN`。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`，`#createAggFunction/#createMinAggFunction`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala`，`#transformToAggregateInfoList/#deriveAggCallNeedRetractions/#doAllSupportPartialMerge`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/MinAggFunction.java`，声明式生命周期表达式与有类型的子类。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/functions/aggregate/MinWithRetractAggFunction.java`，`#createAccumulator/#accumulate/#retract/#merge/#resetAccumulator/#getValue`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` 和 `AggsHandlerCodeGenerator.scala`，表达式内联与生成生命周期方法。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`，`#processElement`；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedAggregateRule.scala`，`#matches/#onMatch`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`，`#toAggregate/#toCall/#convertAggregation`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java` 和 `StreamExecWindowAggregate.java`，shadow translation。
- `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h` 和 `repos/velox/velox/experimental/stateful/agg/GroupAggregator.cpp`；`repos/velox/velox/functions/lib/aggregates/MinMaxAggregateBase.cpp` 属于另一 native 层。
- `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`：`q4.sql`、`q5.sql`、`q7.sql`、`q16.sql`、`q17.sql`；`ddl_gen.sql` 和 `ddl_views.sql` 定义所引用的字段类型。
