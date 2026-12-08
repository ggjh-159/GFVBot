# StreamExecLocalWindowAggregate

Scope: Apache Flink `release-1.19.3` for the 1.19.3 line. This is a planner-generated P1 physical-plan variant of TVF WindowAggregate, not an independent SQL operator; metadata `version = 1`, minimum plan/state version 1.15.

## Name and hierarchy

| Layer | Name |
| --- | --- |
| Origin | `StreamPhysicalWindowAggregate` over `StreamPhysicalExchange`, rewritten by `TwoStageOptimizedWindowAggregateRule` |
| Physical RelNode | `StreamPhysicalLocalWindowAggregate`, stage 1 before global shuffle |
| ExecNode | `StreamExecLocalWindowAggregate`, serialized as `stream-exec-local-window-aggregate` |
| Transformation | `local-window-aggregate` |
| Runtime | `LocalSlicingWindowAggOperator` with `RecordsWindowBuffer` and `LocalAggCombiner` |
| Required peer | `StreamPhysicalGlobalWindowAggregate` / `StreamExecGlobalWindowAggregate` |

## Purpose and changelog

- Partitions input by group key and non-overlapping slice end, then pre-aggregates each key/slice before the global shuffle to reduce network and global-state work.
- Its row type contains forwarded group keys, partial accumulators, and a final `slice_end` or `window_end` field; it does not expose the query's final window properties.
- It emits partial accumulator rows for downstream merging, not user-visible final query rows. Treating its output as final COUNT/AVG results is incorrect.
- The upstream local operator supports event-time only. Processing-time must be materialized in a single node, and SESSION has no slicing-based two-stage path.

## Parameters and configuration

| Field or option | Meaning |
| --- | --- |
| `grouping` | Original input field indexes forwarded as local group keys |
| `aggCalls` | Original calls converted to partial accumulator semantics |
| `windowing` | Original slicing strategy and rowtime field |
| `needRetraction` | Enables retraction in the generated local namespace handler |
| `table.local-time-zone` | Used to create the assigner and determine watermark flush boundaries |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` prevents the rewrite; `AUTO`/`TWO_PHASE` allow the other predicates to decide |
| Distribution and aggregate metadata | An unsatisfied required distribution and partial-merge support are mandatory, but are not SQL options |

## Flink implementation

### Generation and translation

1. `TwoStageOptimizedWindowAggregateRule#matches` requires a WindowAggregate/Exchange pattern, event time, non-SESSION, non-`ONE_PHASE`, all calls supporting partial merge, and input not already satisfying distribution.
2. `onMatch` creates the local node before exchange and a global node after it. Global grouping indexes become `0..grouping.length-1`, and the local end field becomes global slice/window input.
3. `StreamPhysicalLocalWindowAggregate#deriveRowType` derives the accumulator row type with non-state-backend data views. `translateToExecNode` creates the serialized ExecNode.
4. `StreamExecLocalWindowAggregate#translateToPlanInternal` requires a `SliceAssigner`, derives heap-oriented accumulator metadata, generates `LocalWindowAggsHandler`, and uses half the full window operator's managed-memory ratio.

### Buffer, watermark, checkpoint, and merge

- The handler enables `accumulate` and `merge`; `RecordsWindowBuffer.LocalFactory` installs `LocalAggCombiner` to combine records for equal key/slice in memory.
- `LocalSlicingWindowAggOperator#processElement` extracts the key, assigns a slice end, and adds the row to the buffer. It may emit early when buffer capacity requires it.
- `processWatermark` advances buffered progress and flushes eligible partial accumulators, then forwards the watermark. It registers no per-window timer and owns no keyed window state.
- `prepareSnapshotPreBarrier` flushes the in-memory buffer before the checkpoint barrier. The buffer is not a substitute for checkpointed keyed state.
- Local merge is only stage 1. Correct final results require the global operator to merge partial accumulators into state and, for shared-slice windows, merge slices into final windows.

## Nexmark evidence and non-binding

No local EXPLAIN JSON or text binds a Nexmark query to this node. SQL alone can only describe possible inputs to the upstream rule.

| SQL file | Safe conclusion |
| --- | --- |
| `q5.sql` | Contains two event-time HOP COUNT branches, but each branch still needs mergeability and distribution proof; no local-node binding is claimed |
| `q7.sql` | Contains event-time TUMBLE MAX, a possible shape only, not proof of two-stage selection |
| `q8.sql` | Contains two event-time TUMBLE grouping branches with no explicit aggregate calls; do not assume eligibility or node creation |
| `q12.sql` | Uses `PROCTIME()` and is explicitly ineligible for this optimization |
| `q11.sql` | Uses legacy SESSION and is neither this TVF path nor an eligible slicing rewrite |

All referenced files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. Run EXPLAIN with the real DDL/configuration and look for adjacent `LocalWindowAggregate` and `GlobalWindowAggregate` before assigning any query as a case.

## GFV mapping and local limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLocalWindowAggregate.java`, `StreamExecLocalWindowAggregate#translateToPlanInternal`, builds `StreamWindowAggregationNode` with `isLocalAgg = true`, null internal `localAgg`, and window-property indexes `-1`.
- It uses `GlutenOneInputOperator`, not upstream `LocalSlicingWindowAggOperator`. Its nested aggregation uses `AggregateStep.SINGLE`, so this structural mapping alone does not prove partial/final accumulator semantics.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`, `StatefulPlanner#transformStreamWindowAggregationOperator`, selects native `LocalWindowAggregator` when `isLocalAgg` is true.
- `repos/velox/velox/experimental/stateful/LocalWindowAggregator.cpp`, `LocalWindowAggregator#advance/#processWatermarkInternal`, buffers by key/slice and appends slice end on watermark flush; time-zone shift remains TODO in its header.
- No local pre-barrier flush is visible in that native class, and `GlutenOneInputOperator#prepareSnapshotPreBarrier` only delegates to its superclass. Do not claim upstream checkpoint-flush equivalence without a dedicated test.
- The local GFV tree has shadow ExecNode code but no query plan proving the two-stage rule fired. It must not be described as an optimization used by every Nexmark query.

## Easy to confuse

- LocalWindowAggregate is not the local half of q4's user-written nested aggregations and is not LocalGroupAggregate.
- Slicing and local/global are independent optimizations that can be discussed together but are not synonyms.
- q12 processing-time TUMBLE remains a WindowAggregate candidate, not a local/global example.
- A native field named `localAgg` inside another node does not prove a standalone local ExecNode.

## Source map

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`, `TwoStageOptimizedWindowAggregateRule#matches/#onMatch`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalLocalWindowAggregate.scala`, `StreamPhysicalLocalWindowAggregate#deriveRowType/#translateToExecNode`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLocalWindowAggregate.java`, `StreamExecLocalWindowAggregate#translateToPlanInternal/#createAggsHandler`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/LocalSlicingWindowAggOperator.java`, `LocalSlicingWindowAggOperator#processElement/#processWatermark/#prepareSnapshotPreBarrier`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`, `GlutenOneInputOperator#prepareSnapshotPreBarrier/#processWatermark`.
- `repos/velox/velox/experimental/stateful/LocalWindowAggregator.h`, `LocalWindowAggregator#processWatermark`.
