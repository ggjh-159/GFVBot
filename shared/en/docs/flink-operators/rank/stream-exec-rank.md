# stream-exec-rank

Scope: Apache Flink `release-1.19.3`, plus the local GFV shadow planner and native runtime.
Flink paths are relative to `apache/flink`; GFV and Nexmark paths are target-project workspace paths under `repos/`.

## Name and hierarchy

- `@ExecNodeMetadata` names this node `stream-exec-rank`, with JSON plan/state compatibility starting at Flink 1.15.
- SQL is first represented as a window plus a calc. `FlinkLogicalRankRuleBase#onMatch` creates `FlinkLogicalRank`, and `RankUtil#extractRankRange` extracts a one-based, inclusive rank range.
- `StreamPhysicalRankRule#matches` accepts a logical rank only when `RankUtil#canConvertToDeduplicate` is false; `#convert` requires hash distribution on the partition key, or singleton distribution for a global rank.
- `StreamPhysicalRank#translateToExecNode` creates `StreamExecRank`. `RankProcessStrategy#analyzeRankProcessStrategies` supplies `AppendFastStrategy`, `UpdateFastStrategy`, or `RetractStrategy` from changelog, upsert-key, and monotonicity metadata.
- The executable layer is `StreamExecRank` -> `KeyedProcessOperator` -> an `AbstractTopNFunction` implementation. This is distinct from `StreamExecWindowRank`.

Sources: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/logical/FlinkLogicalRankRule.scala` (`FlinkLogicalRankRuleBase#onMatch`); `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalRankRule.scala` (`StreamPhysicalRankRule#matches`, `#convert`); `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalRank.scala` (`StreamPhysicalRank#translateToExecNode`); `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/utils/RankProcessStrategy.java` (`RankProcessStrategy#analyzeRankProcessStrategies`).

## Parameters

| Field or option | Meaning and actual constraint |
| --- | --- |
| `rankType` | The planner carries `ROW_NUMBER`, `RANK`, and `DENSE_RANK`, but `StreamExecRank#translateToPlanInternal` accepts only streaming `ROW_NUMBER`. |
| `partitionSpec` | Input field indices for independent rankings. It also becomes the transformation's keyed-state selector. |
| `sortSpec` | Ordered field indices, ascending/descending flags, and NULL ordering; translation generates a sort-key comparator. |
| `rankRange` | Inclusive `[rankStart, rankEnd]`. Constant and variable upper bounds reach the runtime; `ConstantRankRangeWithoutEnd` is rejected by `AbstractTopNFunction`. |
| `outputRankNumber` | If true, appends the current rank as the last output field. It is true only when the rank field survives the projection. |
| `rankStrategy` | Selects append-only, monotonic-upsert, or fully retractable processing; it is not a SQL hint. |
| `generateUpdateBefore` | Derived by `ChangelogPlanUtils` and controls `UPDATE_BEFORE` emission. |
| `table.exec.rank.topn-cache-size` | Cache budget for TopN implementations, not the value of N and not a correctness bound. |
| State TTL | `stateMetadataList` carries the configured retention into `StateTtlConfig`; TTL is a cleanup policy, not a rank window. |
| Rowtime | Rank has no separate `rowtime` field or keep-first/keep-last flag. A rowtime column is simply a possible sort key. |

Sources: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecRank.java` (`StreamExecRank#translateToPlanInternal`); `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/rank/AbstractTopNFunction.java` (`AbstractTopNFunction#open`, `#isInRankRange`, `#createOutputRow`).

## Purpose and changelog behavior

Rank continuously maintains the qualifying rows in each partition. A newly competitive row can displace an old row, and a retraction can promote another row; output therefore describes changes to the current TopN rather than a one-time batch result.

- Append-only paths emit `INSERT` and, when a row leaves a projected TopN, `DELETE` or update messages as required by the chosen algorithm.
- When rank numbers or offsets are output, rank changes are emitted as `UPDATE_BEFORE`/`UPDATE_AFTER` pairs when requested; otherwise the helper can suppress the before image.
- `FastTop1Function#processElement` replaces the current winner only when the new composite sort key compares better. Equal keys are not an implicit uniqueness rule.
- Streaming `RANK()` and `DENSE_RANK()` fail explicitly; the rank discussed here is `ROW_NUMBER()` TopN, including offset/range processing where supported.

## Flink implementation

1. **Translation.** `StreamExecRank#translateToPlanInternal` builds sort-key selectors and a generated comparator, obtains state TTL and cache size, chooses a process function, and installs partition-key state metadata on a `OneInputTransformation`.
2. **Append fast.** A single ascending processing-time key uses `AppendOnlyFirstNFunction` and a counter. Top-1 uses `FastTop1Function` with `ValueState<RowData>` plus an LRU cache. Other cases use `AppendOnlyTopNFunction`: `MapState<sortKey, List<RowData>>` plus a heap `TopNBuffer` cache.
3. **Update fast.** Top-1 again uses `FastTop1Function`; other eligible monotonic upserts use `UpdatableTopNFunction`, keyed by row key with a TopN buffer and row-key map. Its planner preconditions exclude deletes and non-monotonic updates.
4. **Retraction.** `RetractableTopNFunction` accepts all change kinds and maintains `MapState<sortKey, List<RowData>>` plus a managed sorted map of sort-key counts, using an equaliser to retract the correct row.
5. **Timers and cleanup.** These TopN functions do not register event-time rank timers. Descriptors enable state TTL when configured, and append/update LRU caches use matching expiration. A rowtime sort key does not itself expire state; premature TTL cleanup can invalidate later retraction, as documented by `RetractableTopNFunction#stateStaledErrorHandle`.
6. **Checkpoint.** Managed keyed state is snapshotted by Flink. `FastTop1Function#snapshotState` and `UpdatableTopNFunction#snapshotState` implement `CheckpointedFunction` to flush cached entries during checkpointing; other buffers are restored from their managed state when needed.

Runtime sources: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/rank/AppendOnlyFirstNFunction.java`, `FastTop1Function.java`, `AppendOnlyTopNFunction.java`, `UpdatableTopNFunction.java`, and `RetractableTopNFunction.java`; methods `#open`, `#processElement`, and `#snapshotState` where present.

## Nexmark mapping

| Query | Rank parameters | Planner consequence |
| --- | --- | --- |
| q9 | Partition by `A.id`; order by `B.price DESC, B.dateTime ASC`; range `[1,1]`; outer projection drops `rownum`. | This is Top-1 Rank, not Deduplicate: the two-column sort fails the single-time-key deduplication condition. The runtime function still depends on the inferred rank strategy. |
| q19 | Partition by `auction`; order by `price DESC`; range `[1,10]`; `SELECT *` and the sink retain `rank_number`. | This is Top-10 Rank with rank output. Neither the range nor the output projection is eligible for Deduplicate. |

Sources: `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q9.sql` and `q19.sql`; `ddl_gen.sql` defines the watermarked event timestamp, while `ddl_views.sql` exposes `auction` and `bid`.

## GFV mapping and boundaries

- The local shadow `StreamExecRank#translateToPlanInternal` retains Flink's `ROW_NUMBER` guard and maps partition/sort fields to Velox expressions and `SortOrder` objects.
- It then hard-codes `int limit = 1`. With rank output it constructs `TopNRowNumberNode`; without rank output it constructs `TopNNode`. Both are wrapped in `StreamTopNNode`, then partitioned `StreamRankNode`, `StatefulPlanNode`, and `GlutenOneInputOperator`.
- The shadow method does not use `rankRange` or `rankStrategy` to choose that limit or a Flink runtime variant. Consequently q19's Flink Top-10 semantics are **not** fully implemented by this mapping; q9 only happens to have a Top-1 range.
- The source itself warns that Velox row-number behavior may differ from Flink. Do not infer equivalence for offsets, variable bounds, retractions, or arbitrary N from the shared node name.
- `StatefulPlanner#transformStreamRankOperator` creates `StreamKeyedOperator`; `#transformOperator` maps `StreamTopNNode` to `AppendOnlyTopNRanker` around a Velox TopN operator.
- `AppendOnlyTopNRanker#processElements` is explicitly append-only and batch-oriented, and `#open` leaves TTL as a TODO. These are local implementation boundaries, not Flink 1.19 limitations.

GFV sources: `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecRank.java`; `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`; `repos/velox/velox/experimental/stateful/rank/AppendOnlyTopNRanker.cpp`; `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamRankNode.java` and `StreamTopNNode.java`.

## Common confusions

- `rownum <= 1` alone never proves Deduplicate eligibility; inspect the sort, output rank, and the optimized plan.
- TopN cache size, rank end, and state TTL are three independent controls.
- Rank output is part of the row and its changelog; hiding `rownum` changes `outputRankNumber` but not the ranking rule.
- A non-total `ORDER BY` leaves tied rows without a deterministic winner unless the query supplies a suitable tie-breaker.
- Use `EXPLAIN` to distinguish `StreamExecRank`, `StreamExecDeduplicate`, and window-specific operators; do not rewrite q9 as Deduplicate merely because N is one.
