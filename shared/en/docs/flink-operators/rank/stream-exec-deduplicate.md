# stream-exec-deduplicate

Scope: Apache Flink `release-1.19.3`, plus the local GFV shadow planner and native runtime.
Flink paths are relative to `apache/flink`; GFV and Nexmark paths are target-project workspace paths under `repos/`.

## Name and hierarchy

- `@ExecNodeMetadata` names this node `stream-exec-deduplicate`, with JSON plan/state compatibility starting at Flink 1.15.
- The node is a specialized optimization of logical `ROW_NUMBER` Top-1, not a separate SQL syntax and not a general duplicate-removal operator.
- `StreamPhysicalDeduplicateRule#matches` calls `RankUtil#canConvertToDeduplicate`; `StreamPhysicalRankRule#matches` handles the complementary Rank cases.
- `StreamPhysicalDeduplicateRule#convert` creates `StreamPhysicalDeduplicate`, with hash distribution on unique keys or singleton distribution for an empty key.
- `StreamPhysicalDeduplicate#translateToExecNode` creates `StreamExecDeduplicate`; translation then selects event-time or processing-time and regular or mini-batch runtime operators.

Sources: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalDeduplicateRule.scala` (`StreamPhysicalDeduplicateRule#matches`, `#convert`); `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalDeduplicate.scala` (`StreamPhysicalDeduplicate#translateToExecNode`); `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/RankUtil.scala` (`RankUtil#canConvertToDeduplicate`, `#sortOnTimeAttribute`).

## Parameters

| Field or option | Meaning and actual constraint |
| --- | --- |
| `uniqueKeys` | Input field indices forming the deduplication key and the keyed-state selector. It comes from the Rank partition key. |
| `isRowtime` | Distinguishes a rowtime indicator from a processing-time indicator. The rowtime translator locates the first rowtime-typed input field. |
| `keepLastRow` | Derived from descending versus ascending time order. Descending keeps the greatest event/processing timestamp; ascending keeps the smallest. |
| `generateUpdateBefore` | Derived from downstream changelog requirements and controls whether a replaced row produces `UPDATE_BEFORE`. |
| State TTL | `stateMetadataList` supplies retention to the managed state descriptor. Expiration is cleanup, not event-time deduplication semantics. |
| `table.exec.mini-batch.enabled` / `.size` | Selects `KeyedMapBundleOperator` with `CountBundleTrigger`; size must be positive when enabled. |
| `table.exec.deduplicate.insert-update-after-sensitive-enabled` | Controls `generateInsert`, including whether the first/update result must be distinguishable by downstream consumers. |
| `table.exec.deduplicate.mini-batch.compact-changes-enabled` | For rowtime mini-batch, selects `RowTimeMiniBatchLatestChangeDeduplicateFunction` instead of `RowTimeMiniBatchDeduplicateFunction`. |
| Rank-only fields | This node has no `sortSpec`, `rankRange`, `rankStrategy`, or `outputRankNumber`; its output row type is the input row type. |

Source: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecDeduplicate.java` (`StreamExecDeduplicate#translateToPlanInternal`, `DeduplicateOperatorTranslator#getMiniBatchSize`, and the two operator translators).

## Purpose and changelog behavior

Deduplicate keeps one complete row per unique key according to time order. For keep-last, a newer row replaces the stored row and downstream value; for keep-first, only an earlier row can replace it. This is stronger than retaining only a timestamp or computing an aggregate.

- `RowTimeDeduplicateFunction#deduplicateOnRowTime` requires `INSERT` input. `DeduplicateFunctionHelper#isDuplicate` accepts a candidate when `current >= previous` for keep-last, or `current < previous` for keep-first.
- Equal rowtime therefore replaces the previous row in keep-last mode, but does not replace it in keep-first mode.
- `DeduplicateFunctionHelper#updateDeduplicateResult` emits an initial `INSERT` or update records according to `generateUpdateBefore` and `generateInsert`.
- Processing-time keep-first stores only a marker; processing-time keep-last can store the previous row to produce required updates. Rowtime processing stores the previous complete row.
- `StreamPhysicalDeduplicate#requireWatermark` is true for rowtime, but watermark propagation does not turn this operator into a window or an event-time timer.

Runtime sources: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/deduplicate/RowTimeDeduplicateFunction.java` and `DeduplicateFunctionHelper.java`.

## Flink implementation

1. **Eligibility.** `RankUtil#canConvertToDeduplicate` requires `ROW_NUMBER`, exact range `[1,1]`, no output rank column, and exactly one sort field whose type is a rowtime or proctime indicator. Direction alone chooses keep-last versus keep-first.
2. **Translation.** `StreamExecDeduplicate#translateToPlanInternal` delegates to `RowtimeDeduplicateOperatorTranslator` or `ProcTimeDeduplicateOperatorTranslator`, then sets the unique-key selector and key type on the transformation.
3. **Regular rowtime.** `RowTimeDeduplicateFunction` runs in `KeyedProcessOperator`. `DeduplicateFunctionBase#open` creates managed `ValueState` named `deduplicate-state`; processing compares timestamps and updates that state only for an accepted row.
4. **Regular proctime.** Translation chooses `ProcTimeDeduplicateKeepFirstRowFunction` or `ProcTimeDeduplicateKeepLastRowFunction`; keep-last uses a generated row equaliser and changelog-sensitive state handling.
5. **Mini-batch.** Rowtime and proctime variants run under `KeyedMapBundleOperator`. The optional latest-change rowtime variant compacts changes within the bundle; this is an execution optimization, not a larger deduplication key.
6. **Timers and cleanup.** These deduplication functions do not register event-time cleanup timers. `DeduplicateFunctionBase#open` enables TTL on managed value state when retention is configured. Rows arriving after state expiry can be treated as unseen, so retention must match the correctness requirements.
7. **Checkpoint.** The previous-row/marker state is managed keyed state and is included in Flink checkpoints through the state backend. The transformation's key selector preserves partitioning and state addressing across the operator.

Sources: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/deduplicate/DeduplicateFunctionBase.java`, `ProcTimeDeduplicateKeepFirstRowFunction.java`, `ProcTimeDeduplicateKeepLastRowFunction.java`, `RowTimeMiniBatchDeduplicateFunction.java`, and `RowTimeMiniBatchLatestChangeDeduplicateFunction.java`; planner translation is in `StreamExecDeduplicate.java`.

## Nexmark mapping

q18 partitions `bid` by `(bidder, auction)`, orders only by `dateTime DESC`, filters `rank_number <= 1`, and projects `rank_number` away. With the watermarked `dateTime` defined by `ddl_gen.sql`, it satisfies the logical shape for rowtime Deduplicate with `keepLastRow=true`: retain the complete bid row having the latest event timestamp for each bidder/auction key.

The actual optimized plan remains authoritative: use `EXPLAIN` to confirm `StreamExecDeduplicate` rather than assuming that every textual Top-1 query is converted. In contrast, q9 has two sort keys, and q19 has range `[1,10]` and outputs its rank, so neither may be described as this deduplication optimization. In particular, q9 must remain Rank even though its predicate is `rownum <= 1`.

Sources: `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q18.sql`, `q9.sql`, `q19.sql`, `ddl_gen.sql`, and `ddl_views.sql`.

## GFV mapping and boundaries

- The local shadow `StreamExecDeduplicate#translateToPlanInternal` supports only `isRowtime=true`; its other branch throws `RuntimeException("ProcTime in deduplicate is not supported.")`.
- For rowtime it locates a rowtime-typed field and constructs `DeduplicateNode` with output type, retention, rowtime index, update-before, generate-insert, and keep-last flags. A keyed `StreamRankNode` wraps it before `GlutenOneInputOperator`.
- Unlike Flink translation, this shadow branch does not instantiate Flink's configurable mini-batch operator variants. Native batch input processing must not be presented as support for all Flink mini-batch options.
- `StatefulPlanner#transformStreamRankOperator` supplies keyed partitioning, while `#transformOperator` maps `DeduplicateNode` to `RowTimeDeduplicateRanker`.
- `RowTimeDeduplicateRanker#open` requests `ValueState`, but leaves TTL as a TODO. `#processElements` implements the same timestamp comparison direction, while explicitly noting once-per-batch output and TODO support for update-before/insert behavior.
- In the local C++ source, the update branch declares a second local `output` variable; the returned outer pointer therefore remains null in that method. This further prevents claiming a complete, verified q18 runtime implementation.
- These limitations concern the checked-out GFV code only. They do not change Flink 1.19's rowtime keep-last semantics or its checkpointed managed-state design.

GFV sources: `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecDeduplicate.java`; `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`; `repos/velox/velox/experimental/stateful/rank/RowTimeDeduplicateRanker.cpp`; `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/DeduplicateNode.java`.

## Common confusions

- Deduplicate is not `DISTINCT`, not arbitrary ORDER BY Top-1, and not window deduplication.
- Keep-last means greatest rowtime/proctime according to the plan, not simply the last record to arrive.
- The optimization retains a full row; it is not equivalent to selecting `MAX(rowtime)` independently from other columns.
- A hidden rank column is a necessary eligibility condition. q19 outputs rank and q9 has a composite sort, so both belong to Rank planning.
- SQL shape suggests an optimization, but the optimized plan decides between Rank and Deduplicate.
