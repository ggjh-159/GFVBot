# DISTINCT 与 FILTER

范围：Apache Flink `release-1.19.3` 与 Calcite 1.32.0。COUNT 专用缓冲区和 NULL 行为见 [COUNT](count.md)。

## SQL 状态、位置与参数

`DISTINCT` 和 `FILTER` 是聚合调用的修饰符，不是独立 SQL 函数。这里没有独立的 `DISTINCT(expr)` 聚合调用，也没有与该语法等价的标量 `FILTER(predicate)`。

```sql
aggregate(expr)
aggregate(DISTINCT expr)
aggregate(expr) FILTER (WHERE predicate)
aggregate(DISTINCT expr) FILTER (WHERE predicate)
```

| 元素 | 位置与作用 |
| --- | --- |
| `aggregate` | 宿主聚合，例如 COUNT、SUM、MIN、MAX 或 AVG；宿主自身的支持规则仍然适用。 |
| `DISTINCT` | 位于调用括号内、参数列表之前；要求每个宿主调用按去重后的参数 key 更新。 |
| `expr` | 宿主参数表达式；其输入下标形成 `AggregateCall.argList`。 |
| `FILTER` | 位于右括号之后；其 WHERE 谓词只选择当前调用的输入。 |
| `predicate` | BOOLEAN 表达式，通常被投影为输入字段；TRUE 通过，FALSE 和 UNKNOWN 均被排除。 |

两个修饰符都不改变宿主返回类型。空输入和 NULL 输出仍由宿主决定：COUNT 产生 BIGINT 零，而 SUM 等聚合可以产生 NULL。DISTINCT 不会替宿主定义新的 NULL 策略；COUNT 的内层实现仍然忽略 NULL 参数。

```sql
SELECT COUNT(*) FILTER (WHERE price < 10000),
       COUNT(DISTINCT bidder) FILTER (WHERE price < 10000),
       SUM(price) FILTER (WHERE price < 10000)
FROM bid;
```

FILTER 以调用为单位：上述三个调用可以共存，未加修饰的并列调用仍能看到未被过滤的输入。两个修饰符同时出现时，先由 FILTER 选出当前调用满足条件的行，再更新该调用的 DISTINCT 可见性。

## AggregateCall 与 planner 路径

Calcite `AggregateCall` 表示一个带修饰的调用；下列内容都是该对象的字段或属性，而不是额外的函数调用。

| 属性 | 含义 |
| --- | --- |
| `getAggregation()` | `SqlAggFunction`，例如 `SqlCountAggFunction`。 |
| `getArgList()` | 宿主参数的输入下标；COUNT(*) 时为空。 |
| `isDistinct()` | DISTINCT 标志；精确 DISTINCT 还要求 `!isApproximate()`。 |
| `filterArg` / `hasFilter()` | 已投影 BOOLEAN 谓词的输入下标；无 FILTER 时分别为 `-1`/false。它不是谓词表达式本身。 |
| `getType()` | 宿主结果类型；仅增加这两个修饰符不会改变它。 |

对非窗口流，`FlinkLogicalAggregate` 保留这些调用。`StreamPhysicalGroupAggregateRule` 创建 `StreamPhysicalGroupAggregate`；后者推导输入级和调用级 retraction 及 changelog 需求，再创建 `StreamExecGroupAggregate`。仅凭 SQL 修饰符不能证明输入是否带 retraction。

`AggregateUtil#transformToStreamAggregateInfoList` 创建实现元数据。`AggFunctionFactory` 仍负责选择宿主函数；精确 DISTINCT 并不是通过为每个宿主虚构一个独立 SQL 函数实现的。

## Codegen、状态与 runtime 阶段

### 不带 DISTINCT 的 FILTER

`AggsHandlerCodeGenerator#createFilterExpression` 解析 filter 输入字段并检查 BOOLEAN 类型；在该 tag 中，创建表达式时的判断是 `filterArg > 0`。`DeclarativeAggCodeGen` 只用 filter 条件包裹当前调用生成的 accumulate 和 retract 代码，其他调用仍处理该行。Merge 合并已经过滤的 partial accumulator，不会再次计算原始行谓词；finalize 仍走宿主的 `getValueExpression` 路径。

### 精确 DISTINCT（可带 FILTER）

1. `AggregateUtil#extractDistinctInformation` 按参数下标把调用归入 `DistinctInfo`，记录 `filterArgs` 和 `aggIndexes`。它把每个内层调用重建为 `distinct = false`、`filterArg = -1`，由外层 wrapper 负责过滤。
2. `DistinctAggCodeGen` 创建以参数值或参数行为 key 的 `MapView`。参数相同的调用可以共享 map，同时保留各自的宿主缓冲区和调用级 filter 状态。
3. Append-only 输入下，map 负载使用存在位：最多 64 个关联调用用一个 `long`，更多调用使用 `long[]`。Retracting 输入下则保存出现次数：单调用用一个 `long`，多调用用 `long[]`。
4. Accumulate 只更新谓词通过的调用。0 到 1/首次出现触发对应内层 accumulate，重复出现不触发。Retract 使用相同谓词，只在最后一次出现时触发内层 retract；空负载会被移除。
5. Merge 合并 map 条目及负载，在合并计数跨越零时调用内层 accumulate/retract；append-only 合并对存在位取并集。Finalize 并非直接神奇地返回 map 基数，而是由各内层宿主生成结果，例如 `CountAggFunction#getValueExpression`。

若共享同一 distinct key 的所有调用都有 FILTER，生成代码可对各谓词取 OR，从而避免让不匹配任何调用的行触碰 map 状态。因此 FILTER 会影响分支、输入宽度，并可能减少状态；DISTINCT 会增加 map 和状态跃迁逻辑。两个修饰符都不会为本身不支持 retraction 的宿主自动补齐通用 retract 能力。

## Changelog 与状态边界

`GroupAggFunction` 把宿主 accumulator 保存在 keyed `ValueState<RowData>` 中，把 distinct map 保存在 state data view 中。结果变化会产生 `INSERT`、`UPDATE_AFTER`、可选的 `UPDATE_BEFORE`；当 key 不再拥有输入记录时最终产生 `DELETE`。FILTER 改变哪些行有贡献，但它自身不发出 changelog 行。

分组删除使用不带 FILTER、非 DISTINCT、非近似的 COUNT(*) 和 `RecordCounter`，必要时插入隐藏计数器。带 FILTER 的 COUNT(*) 变为零并不能证明分组已空。State TTL、mini-batch 和 local/global planning 可改变存储及 merge 时机，但不改变调用级修饰语义。

## Nexmark 覆盖候选

下列路径相对于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。

| 文件 | 准确的 SQL 调用事实 |
| --- | --- |
| `q15.sql` | 按 day 共 12 个调用：4 个 bid COUNT(*)、4 个 bidder COUNT(DISTINCT)、4 个 auction COUNT(DISTINCT)。其中 9 个带 FILTER，三族各有 3 个。 |
| `q16.sql` | 按 channel/day 共 13 个调用：q15 的 12 个加 `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`；仍有 9 个 FILTER 和 8 个精确 DISTINCT。 |
| `q17.sql` | 按 auction/day 共 8 个调用：4 个 COUNT(*)（3 个带 FILTER），另有 MIN、MAX、AVG、SUM；没有 DISTINCT。 |

这些查询使用 blackhole sink。本地 harness 检查有界任务完成或 Kafka RUNNING，不检查修饰结果或 retract 正确性。这些 SQL 文件只是测试候选；本页不声称已有 EXPLAIN 或 GFV 结果验证。

## GFV 映射与当前边界

- `AggregateCallConverter#toAggregate` 把 `AggregateCall.isDistinct()` 复制到 Velox4j `Aggregate.distinct`，但始终传入 `mask = null`，且从不读取 `filterArg`。
- Velox 的 mask 是指向已投影 BOOLEAN 列的 `FieldAccessTypedExpr`；`AggregationMasks` 只允许非 NULL 的 TRUE。实现 FILTER 因而需要谓词投影、字段下标重映射、mask 构造及 accumulate/retract 测试，而不只是转发一个整数。
- 仅转发 `distinct` 并不会自动复现 Flink 的 `DistinctInfo`、共享 `MapView`、每 filter 负载或 retract 跃迁。普通 Velox distinct 支持的存在也不证明二者语义等价。
- Shadow `StreamExecGroupAggregate` 计算出 aggregate 列表，却未附加到 `GroupAggsHandlerNode`/`GroupAggregationNode`；`aggCallNeedRetractions` 未被消费。`needRetraction` 虽被转发，native `GroupAggregator` 却始终调用 `accumulate`，native `AggsHandleFunction` 方法仍是 stub。
- 因此，q15/q16 的 FILTER+DISTINCT 和 q17 的 FILTER 只是源码层面的覆盖目标，不是已验证的 GFV 能力；retracting-input 正确性同样尚未建立。

## 易混淆点

- `SELECT DISTINCT` 对结果行去重；`aggregate(DISTINCT expr)` 只修饰一个聚合输入。
- 查询级 WHERE 在整个聚合 operator 前移除行；FILTER 只从当前调用排除行。
- DISTINCT 与 FILTER 可在同一调用中组合；二者都不是独立函数，FILTER 也不能放进参数括号内。
- Merge 不会再次执行 FILTER，因为 partial state 已只包含被接纳的贡献。
- 精确 COUNT(DISTINCT) 使用 `CountAggFunction` 加 `DistinctAggCodeGen`；`APPROX_COUNT_DISTINCT` 走另一条实现路径。

## 源码索引

- `apache/calcite@calcite-1.32.0`：[`AggregateCall.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/rel/core/AggregateCall.java)。
- `apache/flink@release-1.19.3`：[`AggregateUtil.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala)、[`aggregation.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/aggregation.scala)、[`AggFunctionFactory.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala)。
- `apache/flink@release-1.19.3`：[`AggsHandlerCodeGenerator.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/AggsHandlerCodeGenerator.scala)、[`DeclarativeAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala)、[`DistinctAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DistinctAggCodeGen.scala)。
- `apache/flink@release-1.19.3`：[`StreamPhysicalGroupAggregate.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupAggregate.scala)、[`StreamPhysicalGroupAggregateRule.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupAggregateRule.scala)、[`StreamExecGroupAggregate.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java)。
- `apache/flink@release-1.19.3`：[`GroupAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java)、[`RecordCounter.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/RecordCounter.java)。
- GFV：`repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`；`repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/aggregate/Aggregate.java`；`repos/velox/velox/exec/{AggregationMasks.cpp,DistinctAggregations.cpp}`；`repos/velox/velox/experimental/stateful/agg/{AggsHandleFunction.h,GroupAggregator.cpp}`。
