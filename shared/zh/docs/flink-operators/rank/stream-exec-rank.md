# stream-exec-rank

范围：Apache Flink `release-1.19.3`，以及本地 GFV shadow planner 和 native runtime。
下文 Flink 路径相对于 `apache/flink` 仓库；GFV 与 Nexmark 路径为目标项目工作区中的 `repos/` 路径。

## 名称与层次

- `@ExecNodeMetadata` 将节点命名为 `stream-exec-rank`，JSON plan/state 的兼容起点均为 Flink 1.15。
- SQL 最初表示为 window 加 calc。`FlinkLogicalRankRuleBase#onMatch` 创建 `FlinkLogicalRank`，`RankUtil#extractRankRange` 提取从 1 开始、包含边界的 rank range。
- `StreamPhysicalRankRule#matches` 只接受不能被 `RankUtil#canConvertToDeduplicate` 转换的逻辑 Rank；`#convert` 对 partition key 要求 hash distribution，全局 Rank 则要求 singleton distribution。
- `StreamPhysicalRank#translateToExecNode` 创建 `StreamExecRank`。`RankProcessStrategy#analyzeRankProcessStrategies` 根据 changelog、upsert key 和单调性元数据提供 `AppendFastStrategy`、`UpdateFastStrategy` 或 `RetractStrategy`。
- 可执行层次为 `StreamExecRank` -> `KeyedProcessOperator` -> 某种 `AbstractTopNFunction` 实现。它不同于 `StreamExecWindowRank`。

源码：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/logical/FlinkLogicalRankRule.scala`（`FlinkLogicalRankRuleBase#onMatch`）；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalRankRule.scala`（`StreamPhysicalRankRule#matches`、`#convert`）；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalRank.scala`（`StreamPhysicalRank#translateToExecNode`）；`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/utils/RankProcessStrategy.java`（`RankProcessStrategy#analyzeRankProcessStrategies`）。

## 参数

| 字段或配置 | 含义与实际约束 |
| --- | --- |
| `rankType` | planner 可携带 `ROW_NUMBER`、`RANK`、`DENSE_RANK`，但 `StreamExecRank#translateToPlanInternal` 只接受流式 `ROW_NUMBER`。 |
| `partitionSpec` | 各分区内独立排名的输入字段索引，同时成为 transformation 的 keyed-state selector。 |
| `sortSpec` | 有序的字段索引、升降序及 NULL 顺序；translate 阶段生成 sort-key comparator。 |
| `rankRange` | 包含两端的 `[rankStart, rankEnd]`。常量和可变上界可进入 runtime；`AbstractTopNFunction` 拒绝 `ConstantRankRangeWithoutEnd`。 |
| `outputRankNumber` | 为 true 时把当前 rank 追加为最后一个输出字段；只有 rank 字段保留在 projection 中时才为 true。 |
| `rankStrategy` | 选择 append-only、单调 upsert 或完整 retract 处理；它不是 SQL hint。 |
| `generateUpdateBefore` | 由 `ChangelogPlanUtils` 推导，控制是否发出 `UPDATE_BEFORE`。 |
| `table.exec.rank.topn-cache-size` | TopN 实现的 cache 预算，不是 N 的值，也不是正确性边界。 |
| State TTL | `stateMetadataList` 将配置的保留时间传入 `StateTtlConfig`；TTL 是清理策略，不是 rank window。 |
| Rowtime | Rank 没有独立的 `rowtime` 字段或 keep-first/keep-last 标志；rowtime 列只是可能的 sort key。 |

源码：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecRank.java`（`StreamExecRank#translateToPlanInternal`）；`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/rank/AbstractTopNFunction.java`（`AbstractTopNFunction#open`、`#isInRankRange`、`#createOutputRow`）。

## 作用和 changelog

Rank 持续维护每个分区内满足条件的行。新的有竞争力的行会挤走旧行， retract 也可能提升其他行；因此输出描述当前 TopN 的变化，而非一次性批结果。

- append-only 路径发出 `INSERT`；当行离开需要输出的 TopN 时，按算法要求发出 `DELETE` 或 update 消息。
- 输出 rank 或处理 offset 时，如果下游需要，rank 变化以 `UPDATE_BEFORE`/`UPDATE_AFTER` 对发出；否则 helper 可以省略 before image。
- `FastTop1Function#processElement` 仅在新的复合 sort key 比较结果更优时替换当前胜者；相等 key 并不隐含唯一性规则。
- 流式 `RANK()` 和 `DENSE_RANK()` 会明确失败；这里讨论的是 `ROW_NUMBER()` TopN，并在支持范围内处理 offset/range。

## Flink 实现

1. **Translate。** `StreamExecRank#translateToPlanInternal` 构造 sort-key selector 和生成的 comparator，取得 state TTL 与 cache size，选择 process function，并在 `OneInputTransformation` 上设置 partition-key state 元数据。
2. **Append fast。** 单个升序 processing-time key 使用 `AppendOnlyFirstNFunction` 和计数器。Top-1 使用带 `ValueState<RowData>` 与 LRU cache 的 `FastTop1Function`。其他情况使用 `AppendOnlyTopNFunction`：`MapState<sortKey, List<RowData>>` 加堆内 `TopNBuffer` cache。
3. **Update fast。** Top-1 仍使用 `FastTop1Function`；其他符合条件的单调 upsert 使用 `UpdatableTopNFunction`，按 row key 保存状态并维护 TopN buffer 与 row-key map。其 planner 前提排除 delete 和非单调 update。
4. **Retraction。** `RetractableTopNFunction` 接受所有 change kind，维护 `MapState<sortKey, List<RowData>>` 和受管 sorted map（sort key 到计数），并用 equaliser 撤回正确的行。
5. **Timer 与清理。** 这些 TopN function 不注册 event-time rank timer。配置后各 state descriptor 启用 TTL，append/update LRU cache 也采用相应过期时间。rowtime sort key 本身不会清理状态；过早的 TTL 清理会使后续 retract 失去正确性，`RetractableTopNFunction#stateStaledErrorHandle` 也记录了这一点。
6. **Checkpoint。** 受管 keyed state 由 Flink 快照。`FastTop1Function#snapshotState` 和 `UpdatableTopNFunction#snapshotState` 实现 `CheckpointedFunction`，在 checkpoint 过程中冲刷 cache；其他 buffer 在需要时从受管状态恢复。

Runtime 源码：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/rank/AppendOnlyFirstNFunction.java`、`FastTop1Function.java`、`AppendOnlyTopNFunction.java`、`UpdatableTopNFunction.java`、`RetractableTopNFunction.java`；对应方法为 `#open`、`#processElement` 以及存在时的 `#snapshotState`。

## Nexmark 对应关系

| 查询 | Rank 参数 | 计划层面的结论 |
| --- | --- | --- |
| q9 | 按 `A.id` 分区；按 `B.price DESC, B.dateTime ASC` 排序；范围 `[1,1]`；外层 projection 丢弃 `rownum`。 | 这是 Top-1 Rank，不是 Deduplicate：两列排序不满足单一 time key 的去重条件。具体 runtime function 仍取决于推导出的 rank strategy。 |
| q19 | 按 `auction` 分区；按 `price DESC` 排序；范围 `[1,10]`；`SELECT *` 和 sink 均保留 `rank_number`。 | 这是输出 rank 的 Top-10 Rank。其范围和输出 projection 都不符合 Deduplicate 条件。 |

源码：`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q9.sql`、`q19.sql`；`ddl_gen.sql` 定义带 watermark 的事件时间戳，`ddl_views.sql` 暴露 `auction` 与 `bid`。

## GFV 映射与边界

- 本地 shadow `StreamExecRank#translateToPlanInternal` 保留 Flink 的 `ROW_NUMBER` 检查，并把 partition/sort 字段映射为 Velox expression 和 `SortOrder`。
- 随后代码硬编码 `int limit = 1`。输出 rank 时构造 `TopNRowNumberNode`，不输出时构造 `TopNNode`；二者再依次包入 `StreamTopNNode`、带分区的 `StreamRankNode`、`StatefulPlanNode` 和 `GlutenOneInputOperator`。
- 该 shadow 方法没有使用 `rankRange` 或 `rankStrategy` 推导 limit 或选择 Flink runtime 变体。因此 q19 的 Flink Top-10 语义**并未**被此映射完整实现；q9 只是恰好属于 Top-1 范围。
- 源码明确提示 Velox row-number 行为可能不同于 Flink。不能因节点同名就推定 offset、可变上界、retract 或任意 N 的语义等价。
- `StatefulPlanner#transformStreamRankOperator` 创建 `StreamKeyedOperator`；`#transformOperator` 把 `StreamTopNNode` 映射为包裹 Velox TopN operator 的 `AppendOnlyTopNRanker`。
- `AppendOnlyTopNRanker#processElements` 明确是 append-only、按批输出的实现，`#open` 中 TTL 仍是 TODO。这些是本地实现边界，不是 Flink 1.19 的限制。

GFV 源码：`repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecRank.java`；`repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`；`repos/velox/velox/experimental/stateful/rank/AppendOnlyTopNRanker.cpp`；`repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamRankNode.java`、`StreamTopNNode.java`。

## 易混淆点

- 仅凭 `rownum <= 1` 不能证明可转成 Deduplicate；必须检查 sort、rank 输出和优化后的计划。
- TopN cache size、rank end 和 state TTL 是三个独立控制项。
- rank 输出属于结果行及其 changelog；隐藏 `rownum` 会改变 `outputRankNumber`，但不改变排名规则。
- 非全序 `ORDER BY` 遇到并列行时没有确定性的胜者，除非查询提供合适的 tie-breaker。
- 用 `EXPLAIN` 区分 `StreamExecRank`、`StreamExecDeduplicate` 和 window 专用算子；不能只因 N 为 1 就把 q9 写成 Deduplicate。
