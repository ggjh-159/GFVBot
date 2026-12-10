# COUNT

范围：Apache Flink `release-1.19.3`，planner 元数据使用 Calcite 1.32.0。共享修饰机制的详情见 [DISTINCT 与 FILTER](distinct-and-filter.md)。

## SQL 名称、签名与参数

`COUNT` 是聚合函数，不是标量函数；`DISTINCT` 和 `FILTER` 也不是独立函数。

```sql
COUNT(*)
COUNT(expr)
COUNT(DISTINCT expr)
COUNT(*) FILTER (WHERE predicate)
COUNT(DISTINCT expr) FILTER (WHERE predicate)
```

| 参数 | 含义 |
| --- | --- |
| `*` | 统计每个输入行；没有需要检查 NULL 的值表达式。 |
| `expr` | 一个输入表达式。`COUNT(expr)` 只统计非 NULL 值；精确 `COUNT(DISTINCT expr)` 统计去重后的非 NULL 值。 |
| `predicate` | 可选的调用级 BOOLEAN 条件；只有 TRUE 才接纳该行，FALSE 和 UNKNOWN 都不接纳。 |

返回类型为 `BIGINT`。已产生的 COUNT 结果不会为 NULL：空输入、表达式全为 NULL 或 FILTER 无匹配时均得到 `0`。Flink 1.19.3 的 `AggFunctionFactory` 接受 `COUNT(*)` 的空参数列表和其他 COUNT 形式的单参数，并拒绝多于一个参数的 COUNT。

```sql
SELECT COUNT(*), COUNT(bidder), COUNT(DISTINCT bidder),
       COUNT(*) FILTER (WHERE price >= 100)
FROM bid;
```

## DISTINCT/FILTER 的位置与作用

`DISTINCT` 位于括号内、聚合参数之前；`FILTER (WHERE ...)` 位于右括号之后。二者只修饰一个 `AggregateCall`，因此 `COUNT(DISTINCT bidder) FILTER (WHERE price < 10000)` 只对满足条件的非 NULL bidder 去重计数。FILTER 不会像查询级 WHERE 那样从其他并列聚合中移除输入行。

## Planner 表示

| 阶段 | 真实类与职责 |
| --- | --- |
| SQL 与类型 | Calcite `SqlCountAggFunction` 定义 COUNT 及其 BIGINT 结果。 |
| 关系调用 | Calcite `AggregateCall` 携带 `aggregation`、`argList`、`type`、`distinct` 和 `filterArg`；无 FILTER 时 `filterArg = -1`。 |
| Flink 逻辑/物理层 | `FlinkLogicalAggregate` 保留调用；`StreamPhysicalGroupAggregateRule` 创建 `StreamPhysicalGroupAggregate`，后者再创建 `StreamExecGroupAggregate`。 |
| 函数选择 | `AggregateUtil` 构造 `AggregateInfoList`；`AggFunctionFactory` 对空 `argList` 选择 `Count1AggFunction`，否则选择 `CountAggFunction`。 |
| 可执行 handler | `AggsHandlerCodeGenerator`、`DeclarativeAggCodeGen`，以及精确 DISTINCT 使用的 `DistinctAggCodeGen` 共同生成 `AggsHandleFunction`。 |

此路径不存在独立的精确 `CountDistinctAggFunction`。`APPROX_COUNT_DISTINCT` 属于另一条近似实现路径，不在本页范围内。

## 官方 accumulate/retract/merge/finalize 实现

两个内建实现都继承 `DeclarativeAggregateFunction`。其表达式被编译进生成的 handler；这些类本身并不实现 imperative `accumulate()` 方法。

| 阶段 | `Count1AggFunction`：COUNT(*) | `CountAggFunction`：COUNT(expr)，也用作精确 DISTINCT 的内层调用 |
| --- | --- | --- |
| 缓冲区 | 一个 BIGINT `count1`，初始化为 `0L`。 | 一个 BIGINT `count`，初始化为 `0L`。 |
| `accumulateExpressions` | 每行执行 `count1 + 1`。 | NULL 时保持 `count`，否则执行 `count + 1`。 |
| `retractExpressions` | 每个 retract 行执行 `count1 - 1`。 | NULL 时保持 `count`，否则执行 `count - 1`。 |
| `mergeExpressions` | 加上 `mergeOperand(count1)`。 | 加上 `mergeOperand(count)`。 |
| Finalize | `getValueExpression()` 返回 `count1`。 | `getValueExpression()` 返回 `count`，所以全 NULL 输入仍得到零。 |

对精确 DISTINCT，`AggregateUtil#extractDistinctInformation` 将内层调用改为非 distinct，并把 FILTER 元数据移入 `DistinctInfo`。`DistinctAggCodeGen` 维护从参数 key 到各调用存在位或出现次数的 `MapView`。第一次满足条件的出现触发内层 accumulate；在 retract 流中，最后一次 retraction 触发内层 retract。Merge 合并 map 负载并按零/非零跨越更新内层计数；最终输出仍来自内层 COUNT 缓冲区。

因此，bidder 7 插入两次后撤回一次，`COUNT(DISTINCT bidder)` 仍为 1；第二次撤回后才变为 0。非 DISTINCT COUNT 则分别响应每个非 NULL 插入和撤回。

## Changelog 与状态

- `GroupAggFunction` 将 accumulator 行存入名为 `accState` 的 keyed `ValueState<RowData>`；精确 DISTINCT 还使用 state-backed map data view。
- 输入时，生成的 handler 执行 `accumulate` 或 `retract`，再执行 `getValue`。新 key 输出 `INSERT`；已有 key 的结果变化时输出 `UPDATE_AFTER`，并按需先输出 `UPDATE_BEFORE`。
- Retraction 删除某 key 的最后一条输入记录时，operator 输出 `DELETE`，清理 accumulator 状态和 data view。未启用 state TTL 时可抑制新旧结果相同的输出。
- COUNT 值为零本身不表示删除分组。`RecordCounter` 使用不带 FILTER、非 DISTINCT、非近似的 COUNT(*) accumulator；retract 计划需要时，`AggregateUtil` 会插入一个隐藏计数器。

## Nexmark 覆盖候选

查询文件位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。

| 文件 | 与 COUNT 相关的 SQL 事实 |
| --- | --- |
| `q15.sql` | 按 day：恰好 12 个调用，包括 4 个 bid 的 COUNT(*)、4 个 bidder 的 COUNT(DISTINCT)、4 个 auction 的 COUNT(DISTINCT)；其中 9 个带 FILTER。 |
| `q16.sql` | 按 channel/day：上述 12 个调用再加 `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`，共 13 个；其中 9 个 COUNT 带 FILTER。 |
| `q17.sql` | 按 auction/day：恰好 8 个调用，包括 4 个 COUNT(*)（3 个带 FILTER），另有 MIN、MAX、AVG、SUM；没有 DISTINCT。 |

这些只是 SQL 覆盖候选，不是保存的物理计划或正确性结果。本地 Nexmark harness 对这些 blackhole-sink 查询检查有界任务完成或 Kafka RUNNING 状态，并不比较聚合结果。本页不声称已完成 GFV 验证。

## GFV 映射与当前边界

- `AggregateCallConverter#toAggregate` 将 `COUNT` 转为小写 Velox `count`，把 `argList` 映射为字段访问和 raw type，转换结果类型，并把 `AggregateCall.isDistinct()` 复制到 `Aggregate.distinct`。COUNT(*) 因此对应空参数向量。
- 同一个构造函数始终传入 `mask = null`，从不读取 `filterArg`。这段代码没有把 FILTER 谓词映射为 Velox BOOLEAN mask。
- Shadow `StreamExecGroupAggregate` 虽计算出转换后的 aggregate 列表，却未把它传给 `GroupAggsHandlerNode` 或 `GroupAggregationNode`。存在映射代码不等于分组 COUNT 链路完整。
- `aggCallNeedRetractions` 只经过校验，没有用于 translate；`needRetraction` 虽传到 `GroupAggsHandlerNode`，native `GroupAggregator#processElements` 却始终调用 `accumulate`，且 native `AggsHandleFunction` 的 accumulator/value 方法仍是 stub。
- Velox 自身也有普通 `CountAggregate`，但该实现和已传递的 DISTINCT 标志都不能证明 GFV 已具备 Flink 兼容的 FILTER、DISTINCT retraction、merge、changelog 或 Nexmark 行为。

## 易混淆点

- `COUNT(*)` 统计行数，`COUNT(expr)` 统计非 NULL 值，`COUNT(DISTINCT expr)` 统计去重后的非 NULL 值。
- `Count1AggFunction` 表示统计所有行，并非专指 `COUNT(1)`；planner 改写可能改变 SQL 文本与调用之间的表面对应关系。
- 带 FILTER 的 COUNT(*) 或任何带 DISTINCT 的调用都不能充当用于分组删除的隐藏输入记录计数器。
- 这里的 `COUNT(DISTINCT ...)` 是精确计数，不是 `APPROX_COUNT_DISTINCT`；SQL `SELECT DISTINCT` 是关系去重，不是这种调用修饰。

## 源码索引

- `apache/flink@release-1.19.3`：[`AggregateUtil.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala)、[`AggFunctionFactory.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala)。
- `apache/flink@release-1.19.3`：[`Count1AggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/Count1AggFunction.java)、[`CountAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/CountAggFunction.java)。
- `apache/flink@release-1.19.3`：[`AggsHandlerCodeGenerator.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/AggsHandlerCodeGenerator.scala)、[`DeclarativeAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala)、[`DistinctAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DistinctAggCodeGen.scala)。
- `apache/flink@release-1.19.3`：[`GroupAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java)、[`RecordCounter.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/RecordCounter.java)、[`AggsHandleFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/generated/AggsHandleFunction.java)。
- `apache/calcite@calcite-1.32.0`：[`AggregateCall.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/rel/core/AggregateCall.java)、[`SqlCountAggFunction.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/sql/fun/SqlCountAggFunction.java)。
- GFV：`repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`；shadow `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java`；`repos/velox/velox/experimental/stateful/agg/{AggsHandleFunction.h,GroupAggregator.cpp}` 与 `repos/velox/velox/functions/prestosql/aggregates/CountAggregate.cpp`。
