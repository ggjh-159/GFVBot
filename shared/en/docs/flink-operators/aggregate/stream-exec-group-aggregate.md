# StreamExecGroupAggregate

Scope: Apache Flink `release-1.19.3` for the 1.19.3 line. The serialized node has `version = 1` and minimum plan/state version 1.15.

## Name and hierarchy

| Layer | Name |
| --- | --- |
| SQL/logical | Non-window `GROUP BY`, represented by `FlinkLogicalAggregate` when it is not a valid TVF window aggregate |
| Physical RelNode | `StreamPhysicalGroupAggregate`; local/global group aggregates are separate classes |
| ExecNode | `StreamExecGroupAggregate`, serialized as `stream-exec-group-aggregate` |
| Transformation | `group-aggregate` |
| Runtime | `KeyedProcessOperator<GroupAggFunction>`, or `KeyedMapBundleOperator<MiniBatchGroupAggFunction>` with mini-batch |

## Purpose and changelog

- Maintains one changing result per grouping key on an unbounded stream; an empty grouping produces one global result.
- A new key emits `INSERT`. A changed existing key emits `UPDATE_AFTER`, preceded by `UPDATE_BEFORE` only when downstream planning requires it.
- Equal old/new values can be suppressed when state TTL is disabled. When retraction empties a key, the runtime emits `DELETE` and clears state.
- Input retractions and per-call retraction requirements are planner-derived; they are not inferred from the SQL text alone.

## Parameters and configuration

| Field or option | Meaning |
| --- | --- |
| `grouping` | Input field indexes used as the key and state selector |
| `aggCalls` | Calcite aggregate calls, including arguments, DISTINCT and FILTER metadata |
| `aggCallNeedRetractions` | Per-call retract-code generation flags |
| `generateUpdateBefore` | Whether the output must contain `UPDATE_BEFORE` |
| `needRetraction` | Whether this node consumes a retracting input |
| `state` / `stateMetadataList` | Persisted state metadata; the ExecNode metadata name is `groupAggregateState` |
| `table.exec.mini-batch.enabled` | Selects the bundle runtime instead of row-at-a-time processing |
| `table.exec.mini-batch.size`, `table.exec.mini-batch.allow-latency` | Bound mini-batch size and trigger latency |
| `table.exec.state.ttl` | Idle-state retention; zero disables cleanup |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` forbids the separate local/global group optimization; `AUTO` and `TWO_PHASE` permit it |

## Flink implementation

### Generation and translation

1. `StreamPhysicalGroupAggregateRule#matches` accepts simple, non-Python, non-window aggregates; `convert` requests hash distribution by grouping keys, or singleton distribution for global aggregation.
2. `StreamPhysicalGroupAggregate#translateToExecNode` derives `aggCallNeedRetractions`, `generateUpdateBefore`, `needRetraction`, and an optional state-TTL hint before creating the ExecNode.
3. `StreamExecGroupAggregate#translateToPlanInternal` builds a generated `AggsHandleFunction` and result equaliser, sets the `RowDataKeySelector`, and creates a one-input transformation.
4. Without mini-batch it constructs `GroupAggFunction`; with mini-batch it constructs `MiniBatchGroupAggFunction` and `MinibatchUtil#createMiniBatchTrigger`.

### State, time, checkpoint, and merge

- `GroupAggFunction#open` creates keyed `ValueState<RowData>` named `accState`, optionally with TTL, plus per-key state data views. `processElement` accumulates or retracts and emits changelog rows.
- `MiniBatchGroupAggFunction#addInput` deep-copies rows into an in-memory per-key bundle; `finishBundle` updates the same kind of keyed accumulator state once per key and bundle.
- This node does not require a watermark and has no event-time window timer. State TTL uses the state backend rather than a window-end timer.
- Accumulator `ValueState` and registered data views are snapshotted by the owning keyed operator/state backend. Mini-batch buffering changes latency, not the durable aggregate-state contract.
- `TwoStageOptimizedAggregateRule#matches` additionally requires mini-batch, a non-`ONE_PHASE` strategy, partial-merge support, and an unsatisfied input distribution. `onMatch` creates separate local/global group nodes; that rewrite is not performed by this ExecNode.

## Nexmark cases: SQL facts versus physical proof

The following are SQL-level candidates under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. They are not stored EXPLAIN results.

| Query | What the SQL proves |
| --- | --- |
| `q4.sql` | Two nested aggregations: inner `MAX(price)` by auction id/category, then outer `AVG(final)` by category |
| `q5.sql` | The outer `MAX(num)` by window start/end is non-window aggregation; the two HOP branches belong to WindowAggregate |
| `q15.sql` | Exactly 12 calls by day: four bid counts, four bidder `COUNT(DISTINCT)` calls, and four auction `COUNT(DISTINCT)` calls; nine calls have FILTER |
| `q16.sql` | Exactly 13 calls by channel/day: the same 12 as q15 plus `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`; `minute` is not a grouping key |
| `q17.sql` | Exactly 8 calls by auction/day: four COUNT calls, three with FILTER, plus MIN, MAX, AVG and SUM |

Use `EXPLAIN` with the intended catalog, DDL, hints and configuration to verify `GroupAggregate`, `LocalGroupAggregate`, `GlobalGroupAggregate`, distinct rewrites and exchange placement. In particular, q4's two user-written levels do not prove local/global optimization.

## GFV mapping and local limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java`, `StreamExecGroupAggregate#translateToPlanInternal`, replaces the generated Java runtime with `GroupAggsHandlerNode -> GroupAggregationNode -> GlutenOneInputOperator` and sets a grouping-key selector. The computed aggregate list is not passed into `GroupAggsHandlerNode` by this shadow code.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`, `StatefulPlanner#transformGroupAggregationOperator`, wraps the aggregation in `StreamKeyedOperator`.
- The same file's `StatefulPlanner#transformOperator` constructs `GroupAggregator` with an explicitly incomplete `AggsHandleFunction` and no state-retention handling. The native header's accumulator/value methods are stubs, so mapping existence is not semantic coverage.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`, `AggregateCallConverter#toAggregate`, carries the DISTINCT flag but does not translate `filterArg` into the Velox aggregate mask. Do not claim filtered-count parity without a validated rewrite and result test.
- The shadow translation computes a state TTL for warning purposes but does not instantiate upstream `GroupAggFunction`; upstream TTL, mini-batch and changelog behavior must not be attributed to GFV automatically.
- No local EXPLAIN artifact binds q4/q5/q15/q16/q17 to this shadow node, and nested SQL aggregation is not evidence of GFV local/global execution.

## Easy to confuse

- Mini-batch is row buffering; local/global is a planner rewrite requiring extra predicates.
- `StreamExecGroupAggregate` is not a TVF window aggregate and is not `StreamExecGroupWindowAggregate`.
- `DATE_FORMAT(..., 'yyyy-MM-dd')` creates an ordinary grouping expression, not a window.
- q16 has 13 aggregate calls, not 12; q15 has 12, and q17 has eight including its three filtered COUNT calls.

## Source map

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupAggregateRule.scala`, `StreamPhysicalGroupAggregateRule#matches/#convert`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupAggregate.scala`, `StreamPhysicalGroupAggregate#translateToExecNode`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java`, `StreamExecGroupAggregate#translateToPlanInternal`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`, `GroupAggFunction#open/#processElement`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/MiniBatchGroupAggFunction.java`, `MiniBatchGroupAggFunction#addInput/#finishBundle`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedAggregateRule.scala`, `TwoStageOptimizedAggregateRule#matches/#onMatch`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/OptimizerConfigOptions.java`, `OptimizerConfigOptions#TABLE_OPTIMIZER_AGG_PHASE_STRATEGY`.
- `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h`, `AggsHandleFunction#createAccumulators/#getValue`.
