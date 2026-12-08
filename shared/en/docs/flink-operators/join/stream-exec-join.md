# StreamExecJoin: regular streaming join

Scope: Apache Flink `release-1.19.3` on the `release-1.19` line, compared with the local GFV source snapshot. SQL text identifies a candidate workload, not a physical operator; use `EXPLAIN` for classification.

## Name and hierarchy

| Item | Value |
|---|---|
| ExecNode / transformation | `stream-exec-join` (metadata version 1) / `join` |
| Planning chain | `FlinkLogicalJoin` -> `StreamPhysicalJoinRule` -> `StreamPhysicalJoin` -> `StreamExecJoin` |
| Exec hierarchy | `ExecNodeBase<RowData>`, `StreamExecNode<RowData>`, `SingleTransformationTranslator<RowData>` |
| Native runtime | `StreamingJoinOperator` for INNER/LEFT/RIGHT/FULL; `StreamingSemiAntiJoinOperator`; optional `MiniBatchStreamingJoinOperator` |
| GFV shape | shadow `StreamExecJoin` -> `StreamJoinNode` -> `StatefulPlanner` -> `StreamJoin`, hosted by `GlutenTwoInputOperator` |

## Parameters and configuration

| Field or option | Meaning |
|---|---|
| `joinSpec` | `FlinkJoinType`, left/right equi-key indexes, optional non-equi condition, and null-key filters |
| `leftUpsertKeys`, `rightUpsertKeys` | Unique-key metadata used by `JoinUtil#analyzeJoinInput` to choose state layout and update handling |
| `stateMetadataList`, `stateTtlFromHint` | Independent left/right retention metadata; `STATE_TTL` hints feed the constructor |
| `table.exec.state.ttl` | Idle-state retention; default `0`, meaning no TTL cleanup; expiry can change regular-join results |
| `table.exec.mini-batch.enabled` | Default `false`; when enabled, the non-SEMI/ANTI path uses the mini-batch operator |
| `table.exec.mini-batch.allow-latency`, `table.exec.mini-batch.size` | Co-trigger settings for that mini-batch implementation, not window boundaries |
| Input properties / output type | Exactly two `RowData` inputs and the joined output schema |

## Purpose, join types, and RowKind

- A regular join incrementally maintains the complete result as either input changes. It has no event-time window or interval requirement and `StreamPhysicalJoin#requireWatermark` is false.
- INNER, LEFT, RIGHT, FULL, SEMI, and ANTI have native implementations. Equi keys drive partitioning; the remaining condition is evaluated against opposite-side records.
- The runtime accepts accumulation (`+I`, `+U`) and retraction (`-U`, `-D`). For INNER joins, matched output normally carries the input kind; outer joins deliberately simplify result changes to `+I`/`-D`, including null-padding transitions.
- SEMI/ANTI emits left-side records and uses association counts to react to right-side changes. The exact changelog still depends on the planner's inferred update traits, not only on SQL syntax.

## Flink implementation

1. `StreamPhysicalJoinRule#matches` requires `satisfyRegularJoin`, rejects misplaced snapshots, and checks that regular-join output/remaining conditions do not retain time-indicator access. `StreamPhysicalJoin#translateToExecNode` supplies join specs, upsert keys, and TTL hints.
2. `StreamExecJoin#translateToPlanInternal` validates `JoinSpec`, analyzes both input sides, generates the join condition, chooses the runtime, creates a two-input transformation, and sets both state key selectors and the key type.
3. `StreamingJoinOperator#open` creates independent `left-records` and `right-records` views. `JoinRecordStateViews#create` selects `ValueState<RowData>`, `MapState<UK,RowData>`, or `MapState<RowData,Integer>` according to unique-key information; outer views additionally store association counts.
4. `StreamingJoinOperator#processElement` probes the opposite state, updates the input side, and emits incremental matches or null-padding retractions immediately. SEMI/ANTI uses the same dual-state base with different emission rules.
5. There is no event-time timer or watermark-driven join boundary. Left/right TTL is attached to state descriptors through `StateConfigUtil#createTtlConfig`; it is processing/retention cleanup, not a semantic event-time window.
6. Both sides use Flink managed keyed state, so checkpoint and restore include the selected value/map state through the keyed backend. Mini-batch changes buffering and state access, not the join's window semantics.

## Nexmark evidence and classification

The Nexmark SQL in the target workspace is under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. `NexmarkTest#executeQuery` runs blackhole sinks and stores no `EXPLAIN` or join-result comparison, so execution alone is not semantic verification.

| Query | Role here | What must be checked |
|---|---|---|
| q3 | Primary direct study: `auction.seller = person.id`, category/state filters | Confirm `Join`/`StreamExecJoin`, then compare both arrival orders and changelog with native Flink |
| q4 | Primary join-plus-aggregation study: auction/bid equality plus `B.dateTime BETWEEN A.dateTime AND A.expires` | Inspect the join node itself; never infer `IntervalJoin` merely from this predicate |
| q9 | Primary join-plus-rank study: the same time-range shape followed by `ROW_NUMBER` | Separate the join node from `Rank`; confirm the join implementation by `EXPLAIN` |
| q20 | Primary throughput study: `bid.auction = auction.id`, category filter, wide projection | Confirm regular join and exercise retained state and wide-row output |
| q5 | Discriminator only: HOP aggregates joined on window fields and `num >= maxn` | Requires `EXPLAIN`; do not call it WindowJoin from window names or equality predicates |
| q7 | Discriminator only: TUMBLE max price joined back to `bid`, with a time range in `WHERE` | Requires `EXPLAIN`; do not call it IntervalJoin or WindowJoin from the time predicate |
| q23 | Discriminator only for multi-join decomposition | No local `q23.sql` exists; supply SQL and inspect every join node before classification |

## GFV mapping and boundaries

| Layer | Observed mapping | Boundary in this snapshot |
|---|---|---|
| Shadow planner | Non-mini-batch, non-SEMI/ANTI `StreamExecJoin#translateToPlanInternal` builds hash partition specs, a `NestedLoopJoinNode`, and `StreamJoinNode` with `numPartitions = 1024` | SEMI/ANTI and mini-batch remain native; shadow construction is not proof of runtime parity |
| velox4j / Velox plan | `StreamJoinNode` mirrors two sources, two partition specs, probe, output type, and partition count; `StatefulPlanner#transformStreamJoinOperator` constructs `StreamJoin` | Only the no-unique-key C++ state view is instantiated; unique-key and outer-state layouts are not equivalent to Flink |
| State / TTL | `StreamJoin#initializeState` creates two map-backed views with fixed namespace `0` and retention `0` | TTL enabling is commented out, and the C++ view exposes add/read/close rather than Flink's retraction contract |
| Processing | `StreamJoin#advance` partitions and stores both inputs; the left-input path wires the nested-loop probe | `addInput` is `VELOX_NYI`, the right-input probe is TODO, and outer/retract correctness is therefore unverified |
| Checkpoint / parallelism | Generic `StatefulOperator#snapshotState` can snapshot the state handler; the shadow also sets Flink key selectors while Velox has its own partition specs | There is no demonstrated join-specific restore, TTL, key-group, or rescaled-checkpoint parity |
| Tests | `GlutenStreamJoinOperatorTest#testInnerJoin` describes intended behavior | The whole test class is disabled; local Nexmark SQL and disabled unit tests are not support claims |

## Common confusions

- Regular join, `StreamExecIntervalJoin`, and `StreamExecWindowJoin` are different physical nodes; a `BETWEEN`, timestamp column, `TUMBLE`, or `HOP` elsewhere in SQL is insufficient evidence.
- A regular join without TTL can grow state indefinitely; TTL bounds idle state but can produce incomplete results after expiry.
- `NestedLoopJoinNode` in the GFV plan is the probe mechanism, not evidence of a different Flink SQL join type.
- A shadow class and a registered plan node do not establish two-sided processing, changelog, checkpoint, or Nexmark correctness.

## Source key

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalJoinRule.scala` — `StreamPhysicalJoinRule#matches`, `#transform`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalJoin.scala` — `StreamPhysicalJoin#translateToExecNode`, `#requireWatermark`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecJoin.java` — `StreamExecJoin#translateToPlanInternal`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/stream/StreamingJoinOperator.java` — `StreamingJoinOperator#open`, `#processElement`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/stream/state/JoinRecordStateViews.java` — `JoinRecordStateViews#create`
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java` — `ExecutionConfigOptions` state-TTL and mini-batch options
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecJoin.java` — shadow `StreamExecJoin#translateToPlanInternal`
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamJoinNode.java` — `StreamJoinNode#create`
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStreamJoinOperator`
- `repos/velox/velox/experimental/stateful/StatefulOperator.cpp` — `StatefulOperator#snapshotState`
- `repos/velox/velox/experimental/stateful/StreamJoin.cpp` — `StreamJoin#initializeState`, `#advance`, `#join`
- `repos/velox/velox/experimental/stateful/join/JoinRecordStateViews.cpp` — `JoinRecordStateViews#create`, `InputSideHasNoUniqueKey#addRecord`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/streaming/api/operators/GlutenStreamJoinOperatorTest.java` — disabled `GlutenStreamJoinOperatorTest#testInnerJoin`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java` — `NexmarkTest#executeQuery`
