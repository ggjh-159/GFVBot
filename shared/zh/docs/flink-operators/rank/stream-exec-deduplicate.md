# stream-exec-deduplicate

范围：Apache Flink `release-1.19.3`，以及本地 GFV shadow planner 和 native runtime。
下文 Flink 路径相对于 `apache/flink` 仓库；GFV 与 Nexmark 路径为目标项目工作区中的 `repos/` 路径。

## 名称与层次

- `@ExecNodeMetadata` 将节点命名为 `stream-exec-deduplicate`，JSON plan/state 的兼容起点均为 Flink 1.15。
- 该节点是逻辑 `ROW_NUMBER` Top-1 的专用优化，不是独立 SQL 语法，也不是通用的重复行删除算子。
- `StreamPhysicalDeduplicateRule#matches` 调用 `RankUtil#canConvertToDeduplicate`；`StreamPhysicalRankRule#matches` 处理互补的 Rank 情况。
- `StreamPhysicalDeduplicateRule#convert` 创建 `StreamPhysicalDeduplicate`，对 unique key 要求 hash distribution，空 key 则要求 singleton distribution。
- `StreamPhysicalDeduplicate#translateToExecNode` 创建 `StreamExecDeduplicate`；translate 再选择 event-time 或 processing-time、普通或 mini-batch runtime operator。

源码：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalDeduplicateRule.scala`（`StreamPhysicalDeduplicateRule#matches`、`#convert`）；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalDeduplicate.scala`（`StreamPhysicalDeduplicate#translateToExecNode`）；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/RankUtil.scala`（`RankUtil#canConvertToDeduplicate`、`#sortOnTimeAttribute`）。

## 参数

| 字段或配置 | 含义与实际约束 |
| --- | --- |
| `uniqueKeys` | 构成去重 key 和 keyed-state selector 的输入字段索引，来自 Rank partition key。 |
| `isRowtime` | 区分 rowtime indicator 与 processing-time indicator。rowtime translator 查找第一个 rowtime 类型的输入字段。 |
| `keepLastRow` | 由 time 降序或升序推导。降序保留最大 event/processing 时间戳，升序保留最小时间戳。 |
| `generateUpdateBefore` | 由下游 changelog 需求推导，控制替换旧行时是否产生 `UPDATE_BEFORE`。 |
| State TTL | `stateMetadataList` 向受管 state descriptor 提供保留时间。过期是清理机制，不是 event-time 去重语义。 |
| `table.exec.mini-batch.enabled` / `.size` | 选择带 `CountBundleTrigger` 的 `KeyedMapBundleOperator`；启用时 size 必须大于 0。 |
| `table.exec.deduplicate.insert-update-after-sensitive-enabled` | 控制 `generateInsert`，包括下游是否必须区分首次插入与更新结果。 |
| `table.exec.deduplicate.mini-batch.compact-changes-enabled` | 对 rowtime mini-batch，选择 `RowTimeMiniBatchLatestChangeDeduplicateFunction` 而非 `RowTimeMiniBatchDeduplicateFunction`。 |
| Rank 专用字段 | 此节点没有 `sortSpec`、`rankRange`、`rankStrategy` 或 `outputRankNumber`；输出 row type 与输入相同。 |

源码：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecDeduplicate.java`（`StreamExecDeduplicate#translateToPlanInternal`、`DeduplicateOperatorTranslator#getMiniBatchSize` 和两个 operator translator）。

## 作用和 changelog

Deduplicate 按时间顺序为每个 unique key 保留一条完整行。keep-last 中较新的行替换状态及下游值；keep-first 中只有更早的行才能替换。它不只是保存时间戳，也不等同于普通聚合。

- `RowTimeDeduplicateFunction#deduplicateOnRowTime` 要求 `INSERT` 输入。`DeduplicateFunctionHelper#isDuplicate` 对 keep-last 接受满足 `current >= previous` 的候选行，对 keep-first 接受 `current < previous`。
- 因此 rowtime 相等时，keep-last 会替换前一行，keep-first 不会替换。
- `DeduplicateFunctionHelper#updateDeduplicateResult` 根据 `generateUpdateBefore` 和 `generateInsert` 发出首次 `INSERT` 或 update 记录。
- processing-time keep-first 只保存标记；processing-time keep-last 可保存前一行以生成所需 update。rowtime 处理保存前一条完整行。
- `StreamPhysicalDeduplicate#requireWatermark` 对 rowtime 为 true，但 watermark 传播不会把该算子变成 window 或 event-time timer。

Runtime 源码：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/deduplicate/RowTimeDeduplicateFunction.java`、`DeduplicateFunctionHelper.java`。

## Flink 实现

1. **适用条件。** `RankUtil#canConvertToDeduplicate` 要求 `ROW_NUMBER`、精确范围 `[1,1]`、不输出 rank 列，并且只有一个类型为 rowtime 或 proctime indicator 的 sort 字段。排序方向单独决定 keep-last 或 keep-first。
2. **Translate。** `StreamExecDeduplicate#translateToPlanInternal` 委托 `RowtimeDeduplicateOperatorTranslator` 或 `ProcTimeDeduplicateOperatorTranslator`，然后在 transformation 上设置 unique-key selector 和 key type。
3. **普通 rowtime。** `RowTimeDeduplicateFunction` 在 `KeyedProcessOperator` 中运行。`DeduplicateFunctionBase#open` 创建名为 `deduplicate-state` 的受管 `ValueState`；处理时比较时间戳，只在接受候选行时更新状态。
4. **普通 proctime。** translate 选择 `ProcTimeDeduplicateKeepFirstRowFunction` 或 `ProcTimeDeduplicateKeepLastRowFunction`；keep-last 使用生成的 row equaliser 和 changelog 敏感的状态处理。
5. **Mini-batch。** rowtime 和 proctime 变体在 `KeyedMapBundleOperator` 下运行。可选的 latest-change rowtime 变体压缩 bundle 内的变化；这是执行优化，不会扩大去重 key。
6. **Timer 与清理。** 这些去重 function 不注册 event-time 清理 timer。配置保留时间后，`DeduplicateFunctionBase#open` 在受管 value state 上启用 TTL。状态过期后到达的行会被视为新行，因此保留时间必须满足正确性要求。
7. **Checkpoint。** 前行/标记状态是受管 keyed state，由 Flink state backend 纳入 checkpoint。transformation 的 key selector 维持算子的分区和状态寻址。

源码：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/deduplicate/DeduplicateFunctionBase.java`、`ProcTimeDeduplicateKeepFirstRowFunction.java`、`ProcTimeDeduplicateKeepLastRowFunction.java`、`RowTimeMiniBatchDeduplicateFunction.java`、`RowTimeMiniBatchLatestChangeDeduplicateFunction.java`；planner translate 位于 `StreamExecDeduplicate.java`。

## Nexmark 对应关系

q18 按 `(bidder, auction)` 分区 `bid`，只按 `dateTime DESC` 排序，过滤 `rank_number <= 1`，并在 projection 中去掉 `rank_number`。结合 `ddl_gen.sql` 中带 watermark 的 `dateTime`，它符合 rowtime Deduplicate 且 `keepLastRow=true` 的逻辑形态：为每个 bidder/auction key 保留事件时间最新的一条完整 bid 行。

实际优化计划仍是最终依据：应通过 `EXPLAIN` 确认 `StreamExecDeduplicate`，不能假定所有文本上的 Top-1 都会转换。相反，q9 有两个 sort key，q19 的范围是 `[1,10]` 且输出 rank，两者都不能描述为这个去重优化。尤其是 q9，即使谓词为 `rownum <= 1`，也必须仍按 Rank 理解。

源码：`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q18.sql`、`q9.sql`、`q19.sql`、`ddl_gen.sql`、`ddl_views.sql`。

## GFV 映射与边界

- 本地 shadow `StreamExecDeduplicate#translateToPlanInternal` 只支持 `isRowtime=true`；另一分支抛出 `RuntimeException("ProcTime in deduplicate is not supported.")`。
- rowtime 分支定位 rowtime 类型字段，并构造携带 output type、retention、rowtime index、update-before、generate-insert 和 keep-last 标志的 `DeduplicateNode`。随后由 keyed `StreamRankNode` 包裹，再接入 `GlutenOneInputOperator`。
- 与 Flink translate 不同，这个 shadow 分支不会实例化 Flink 可配置的 mini-batch operator 变体。不能把 native 的按批输入处理表述为支持全部 Flink mini-batch 配置。
- `StatefulPlanner#transformStreamRankOperator` 提供 keyed 分区，`#transformOperator` 把 `DeduplicateNode` 映射为 `RowTimeDeduplicateRanker`。
- `RowTimeDeduplicateRanker#open` 请求 `ValueState`，但 TTL 仍为 TODO。`#processElements` 实现了相同方向的时间戳比较，同时明确注明每批只输出一次，以及 update-before/insert 行为仍是 TODO。
- 本地 C++ 源码的更新分支还声明了第二个局部 `output` 变量，因此该方法返回的外部指针仍为 null。这进一步说明不能宣称 q18 已有完整且验证通过的 runtime 实现。
- 这些限制只属于当前检出的 GFV 代码，不改变 Flink 1.19 的 rowtime keep-last 语义或其受管状态 checkpoint 设计。

GFV 源码：`repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecDeduplicate.java`；`repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`；`repos/velox/velox/experimental/stateful/rank/RowTimeDeduplicateRanker.cpp`；`repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/DeduplicateNode.java`。

## 易混淆点

- Deduplicate 不是 `DISTINCT`，不是任意 ORDER BY Top-1，也不是 window deduplication。
- keep-last 表示计划中最大的 rowtime/proctime，不是简单保留最后到达的记录。
- 此优化保留完整行；不能等同于独立计算 `MAX(rowtime)` 后再选择其他列。
- 隐藏 rank 列是必要的适用条件。q19 输出 rank，q9 使用复合排序，所以两者属于 Rank 计划。
- SQL 形态只说明可能优化，最终选 Rank 还是 Deduplicate 由优化后的计划决定。
