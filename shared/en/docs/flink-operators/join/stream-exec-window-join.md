# StreamExecWindowJoin: event-time window join

Scope: Apache Flink `release-1.19.3` on the `release-1.19` line and the local GFV snapshot. q8 is the preferred semantic example, but its physical node still requires `EXPLAIN` confirmation.

## Name and hierarchy

| Item | Value |
|---|---|
| ExecNode / transformation | `stream-exec-window-join` (metadata version 1) / `window-join` |
| Planning chain | `FlinkLogicalJoin` -> `StreamPhysicalWindowJoinRule` -> `StreamPhysicalWindowJoin` -> `StreamExecWindowJoin` |
| Exec hierarchy | `ExecNodeBase<RowData>`, `StreamExecNode<RowData>`, `SingleTransformationTranslator<RowData>` |
| Native runtime | `WindowJoinOperatorBuilder` selects an `InnerJoinOperator`, outer variant, or `SemiAntiJoinOperator` under `WindowJoinOperator` |
| GFV shape | shadow `StreamExecWindowJoin` -> `StreamWindowJoinNode` -> `StatefulPlanner` -> `WindowJoin`, hosted by `GlutenTwoInputOperator` |

## Parameters and configuration

| Field or option | Meaning |
|---|---|
| `joinSpec` | Join type, remaining equi/non-equi keys and condition after window-start/end equalities are extracted, plus null filters |
| `leftWindowing`, `rightWindowing` | `WindowAttachedWindowingStrategy`; both must be row-time and use compatible time attributes and window specs |
| `leftWindowEndIndex`, `rightWindowEndIndex` | Input columns carrying the attached window end; translate extracts them from the two strategies |
| `table.local-time-zone` | Consumed option used to derive `shiftTimeZone` for `TIMESTAMP_LTZ`; otherwise window shifting uses UTC |
| Input properties / output type | Exactly two window-attached `RowData` inputs and the joined output schema |

## Purpose, join types, and RowKind

- This operator joins records only within the same attached event-time window. Window-start and window-end equality is a planning requirement, not merely a timestamp comparison written by a user.
- `WindowJoinOperatorBuilder#build` supports INNER, LEFT, RIGHT, FULL, SEMI, and ANTI. Processing-time window join is rejected by `StreamExecWindowJoin#validate`.
- At record level, `WindowJoinOperator#processElement` accepts accumulation kinds (`+I`, `+U`) and throws for `DELETE` or `UPDATE_BEFORE`. It is not a retracting regular join.
- INNER and outer implementations emit matched or null-padded rows as `+I`; SEMI/ANTI forwards qualifying left records. Late rows whose windows have already fired are dropped and counted.

## Flink implementation

1. `StreamPhysicalWindowJoinRule#matches` delegates to `satisfyWindowJoin`; `#onMatch` extracts window-start/end equalities, constructs left/right `WindowAttachedWindowingStrategy`, partitions on the remaining keys, and retains the remaining join condition.
2. `StreamPhysicalWindowJoin#isValid` requires the same time-attribute type and equal window specs on both sides. `#translateToExecNode` passes both strategies and the remaining `JoinSpec` to the ExecNode.
3. `StreamExecWindowJoin#translateToPlanInternal` generates the condition, derives the shift time zone, builds the operator, and sets both key selectors. `WindowJoinOperator#open` creates keyed `left-records` and `right-records` as `WindowListState<Long>`, namespaced by window end.
4. Each input record supplies its window end through the configured column. `WindowJoinOperator#processElement` drops an already-fired window, otherwise appends the accumulated record to that side's list and registers an event-time window timer.
5. `WindowJoinOperator#onEventTime` reads both lists, runs the selected join implementation once, and clears both window namespaces. Processing-time timers throw. There is no early-fire or late-arrival output path; cleanup is window-timer driven, not `table.exec.state.ttl` cleanup.
6. The record lists and event-time timers belong to Flink's managed keyed state/timer services, so checkpoint and restore cover pending windows through those services. The timer is part of correctness, not just a latency optimization.

## Nexmark evidence and classification

The SQL directory in the target workspace is `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`; no saved physical plans are present.

| Query | Role here | Evidence and limit |
|---|---|---|
| q8 | Preferred semantic case | `q8.sql` applies 10-second `TUMBLE` to `person` and `auction`, groups with window bounds, then joins `P.id = A.seller` plus equal start/end. This matches window-join semantics, but confirm `WindowJoin` in `EXPLAIN` before calling it an operator test |
| q5 | Counterexample to name-based classification | `q5.sql` joins HOP aggregate results using window bounds and `num >= maxn`; it is only an `EXPLAIN` discriminator, not proof of WindowJoin or a primary verification case |
| q7 | Counterexample to time-predicate classification | `q7.sql` joins `bid` to a TUMBLE max-price result on price and applies `BETWEEN` in `WHERE`; it has no textual window-start/end equality and still requires `EXPLAIN` |

For q8 verification, compare native and GFV output only after watermark advancement, include a key present on one side for outer-join tests if the query is adapted, and check that state is removed after firing. q5/q7 must not be substituted as evidence for those checks.

## GFV mapping and boundaries

| Layer | Observed mapping | Boundary in this snapshot |
|---|---|---|
| Shadow planner | `StreamExecWindowJoin#translateToPlanInternal` builds hash partition specs, equality-only `NestedLoopJoinNode`, and `StreamWindowJoinNode` with both window-end indexes | Unlike the regular shadow join, it does not append `joinSpec` non-equi conditions; `Utils#toVLJoinType` also has no SEMI branch |
| velox4j / Velox plan | `StreamWindowJoinNode#create` mirrors sources, partition specs, probe, output type, partition count, and end indexes; `StatefulPlanner#transformStreamWindowJoinOperator` constructs `WindowJoin` | Full native window strategy, timezone handling, and all builder variants are not represented by this mapping alone |
| State / timer | `WindowJoin#initializeState` obtains two `ListState` handles and an event-time timer service; `#processData` partitions by key and window end | `#addInput` is `VELOX_NYI`; `#filterWindowFiredRows` returns input unchanged, and `#partitionWindowData` reads only the first row's window end |
| Firing / cleanup | `WindowJoin#onEventTime` calls `#join`; `#join` probes and removes both key/window entries | It returns early when either side is empty, preventing cleanup in that case and contradicting outer-join/null-padding requirements |
| Checkpoint | Generic `StatefulOperator#snapshotState` and state/timer hooks exist | No enabled WindowJoin correctness, late-data, timer-restore, or checkpoint test was found; native Flink behavior cannot be inherited by assertion |

## Common confusions

- WindowJoin is not IntervalJoin: the former requires attached window-start/end equality; the latter is selected by `StreamPhysicalIntervalJoinRule#matches` through interval-bound analysis.
- A window aggregate followed by a join is not automatically a WindowJoin. q5 and q7 are deliberately counterexamples, not claims about which alternative physical node the planner must choose.
- Window-end equality in SQL text is still not enough: confirm the physical node, input changelog, watermark, and actual runtime path.
- Native Flink clears both namespaces after firing; do not copy GFV's current early-return behavior into a semantic specification.

## Source key

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWindowJoinRule.scala` — `StreamPhysicalWindowJoinRule#matches`, `#onMatch`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWindowJoin.scala` — `StreamPhysicalWindowJoin#isValid`, `#translateToExecNode`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowJoin.java` — `StreamExecWindowJoin#validate`, `#translateToPlanInternal`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/window/WindowJoinOperatorBuilder.java` — `WindowJoinOperatorBuilder#build`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/window/WindowJoinOperator.java` — `WindowJoinOperator#open`, `#processElement`, `#onEventTime`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalIntervalJoinRule.scala` — `StreamPhysicalIntervalJoinRule#matches`
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowJoin.java` — shadow `StreamExecWindowJoin#translateToPlanInternal`
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/Utils.java` — `Utils#toVLJoinType`
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamWindowJoinNode.java` — `StreamWindowJoinNode#create`
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStreamWindowJoinOperator`
- `repos/velox/velox/experimental/stateful/WindowJoin.cpp` — `WindowJoin#initializeState`, `#processData`, `#partitionWindowData`, `#join`
- `repos/velox/velox/experimental/stateful/StatefulOperator.cpp` — `StatefulOperator#snapshotState`
- `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q8.sql`, `q5.sql`, `q7.sql` — SQL evidence from the target workspace, without stored plans
