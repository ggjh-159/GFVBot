# StreamExecLookupJoin: processing-time dimension lookup

Scope: Apache Flink `release-1.19.3` on the `release-1.19` line and the local GFV snapshot. This page does not describe the event-time `StreamExecTemporalJoin` path and does not claim verified GFV LookupJoin support.

## Name and hierarchy

| Item | Value |
|---|---|
| ExecNode / transformations | `stream-exec-lookup-join` (metadata version 1) / `lookup-join`; optional `lookup-join-materialize` plus a partitioner |
| Planning chain | `FlinkLogicalJoin` over `FlinkLogicalSnapshot` -> `StreamPhysicalLookupJoinRule` -> `StreamPhysicalLookupJoin` -> `StreamExecLookupJoin` |
| Exec hierarchy | `CommonExecLookupJoin`, `StreamExecNode<RowData>`, `MultipleTransformationTranslator<RowData>` |
| Native runtime | `ProcessOperator` + `LookupJoinRunner`, or `AsyncWaitOperator` + `AsyncLookupJoinRunner`; optional `KeyedProcessOperator` + `KeyedLookupJoinWrapper` |
| Logical inputs | One streaming left input plus a lookup-capable right table, not a two-stream regular join |
| GFV shape | No `StreamExecLookupJoin` shadow or stateful LookupJoin mapping was found in this snapshot |

## Parameters and configuration

| Field or option | Meaning |
|---|---|
| `joinType` | Only INNER and LEFT are accepted by `CommonExecLookupJoin#validate` |
| `temporalTableSourceSpec`, `lookupKeys` | Right table and a map from dimension-field indexes to constant or left-field lookup keys |
| `preFilterCondition` | Left-side filter evaluated before lookup |
| `projectionOnTemporalTable`, `filterOnTemporalTable` | Projection/filter applied to fetched dimension rows |
| `remainingJoinCondition` | Residual condition applied after lookup and optional dimension calc |
| `inputChangelogMode`, `lookupKeyContainsPrimaryKey`, `upsertMaterialize` | Changelog contract and whether/how a keyed materialization must retain fetched rows for retraction |
| `asyncLookupOptions` | `asyncBufferCapacity`, `asyncTimeout`, `asyncOutputMode`; populated only for the async path |
| `table.exec.async-lookup.buffer-capacity` | Default `100` outstanding async operations |
| `table.exec.async-lookup.timeout` | Default `3 min` per asynchronous operation |
| `table.exec.async-lookup.output-mode` | Default `ORDERED`; `ALLOW_UNORDERED` is used only when result correctness permits it |
| `retryOptions` | Optional hint-derived `retryPredicate`, `retryStrategy`, `retryFixedDelay`, `retryMaxAttempts`; distinct from cache settings |
| `table.exec.state.ttl` | Used by optional upsert materialization state, not by an ordinary stateless `LookupJoinRunner` |

## Purpose, join types, and RowKind

- For each left record, Flink extracts lookup keys, queries the dimension source at processing time, applies optional calc and residual predicates, and joins the returned rows. It does not reconstruct an event-time historical version.
- INNER drops a left row when no result matches; LEFT emits the left row padded with null dimension fields. Right/full/semi/anti types are rejected.
- Ordinary sync and async runners construct output with the left input's `RowKind`; LEFT null-padding uses the same kind. Append-only input therefore produces `+I` output.
- With `upsertMaterialize`, accumulation performs lookup and records fetched rows; retracting input uses the saved rows and emits `DELETE`. `lookupKeyContainsPrimaryKey` selects one saved row versus a list.

## Flink implementation

1. `StreamPhysicalLookupJoinRule` converts snapshot-on-table-scan and snapshot-on-calc-table-scan forms when the right source supports lookup and the snapshot period is the left processing-time attribute. `StreamPhysicalLookupJoin#translateToExecNode` splits conditions and supplies lookup, async, retry, changelog, and materialization fields.
2. `StreamExecLookupJoin#translateToPlanInternal` delegates to `CommonExecLookupJoin#createJoinTransformation`. That method validates the source and join type, resolves a sync/async lookup function and any cache/retry wrapper, generates fetch/calc/condition code, and translates the single streaming input.
3. The ordinary sync path creates `LookupJoinRunner#processElement` under `ProcessOperator`; the async path creates `AsyncLookupJoinRunner#asyncInvoke` under `AsyncWaitOperatorFactory`. There is no pair of regular-join record states. Connector caches and reloads are provider-specific, not event-time join state.
4. If `upsertMaterialize` is required, only sync lookup is allowed. `StreamExecLookupJoin#createSyncLookupJoinWithState` adds key partitioning and `KeyedLookupJoinWrapper`; `#open` creates `ValueState<RowData>` or `ValueState<List<RowData>>` with optional TTL, and `#processElement` handles lookup accumulation and state-backed deletes.
5. `StreamPhysicalLookupJoin#requireWatermark` is false and the runners register no event-time timer. Processing-time lookup, cache expiration/reload, async timeout, and materialization-state TTL are separate mechanisms and must not be conflated.
6. An ordinary runner has no dual-side keyed join state to checkpoint. Materialization state is managed keyed state and is checkpointed/restored by Flink; connector cache checkpoint behavior remains connector-specific. Async output ordering does not itself provide a changelog guarantee.

## Nexmark q13: limited local evidence

Nexmark q13 corresponds to the processing-time dimension-lookup scenario: `bid` enriches records from `side_input` through `FOR SYSTEM_TIME AS OF` on a processing-time attribute. It is the relevant scenario for this page, not evidence of an event-time `StreamExecTemporalJoin`.

The resource directory in the target workspace, `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`, contains **no `q13.sql`, no `side_input` DDL, and no saved `EXPLAIN`**. `NexmarkTest#executeQuery` merely mentions q13 in a comment about multi-statement queries; that comment is not a query definition or a passed test.

Before using q13 as verification, restore its exact SQL and dimension connector, run `EXPLAIN`, and confirm `LookupJoin` with processing-time semantics, lookup keys, sync/async choice, and any `upsertMaterialize`. Then compare output with native Flink, including lookup misses and LEFT padding if applicable. None of those facts is established locally here.

## GFV mapping and boundaries

- The local shadow stream directory has `StreamExecJoin` and `StreamExecWindowJoin`, but no `StreamExecLookupJoin`. An unshadowed official LookupJoin therefore follows Flink's native translation; it is not Velox offload evidence.
- The local velox4j plan directory has no LookupJoin plan mirror, and `StatefulPlanner#transformStatefulOperators` dispatches stream/window joins but no Flink lookup-join node. No end-to-end GFV q13 support can be claimed.
- Velox's generic `IndexLookupJoinNode` requires an indexed right `TableScanNode` and supports INNER/LEFT. It is not, by itself, an implementation of Flink `TemporalTableSourceSpec`, sync/async connector lookup, caches/retry, processing-time semantics, or upsert materialization.
- A real GFV mapping would need explicit contracts for lookup-key extraction, source provider invocation, residual calc, left RowKind, async ordering/timeouts, cache lifecycle, optional keyed retraction state, and checkpoint behavior. These are design gaps, not verified capabilities.

## Common confusions

- `stream-exec-lookup-join` is not `stream-exec-temporal-join`. The latter is a different ExecNode; its row-time path creates `TemporalRowTimeJoinOperator`. `FOR SYSTEM_TIME AS OF` alone does not prove which physical implementation was selected.
- LookupJoin is not a regular two-stream join with right-side streaming state, and `upsertMaterialize` does not turn it into event-time WindowJoin or IntervalJoin.
- `ALLOW_UNORDERED` concerns asynchronous result order; it does not authorize unordered changelog semantics.
- Local q13 absence and the presence of Velox `IndexLookupJoinNode` must not be rewritten as “q13 planned and GFV verified.”

## Source key

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalLookupJoinRule.scala` — `StreamPhysicalLookupJoinRule#doTransform`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalLookupJoin.scala` — `StreamPhysicalLookupJoin#translateToExecNode`, `#requireWatermark`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLookupJoin.java` — `StreamExecLookupJoin#translateToPlanInternal`, `#createSyncLookupJoinWithState`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecLookupJoin.java` — `CommonExecLookupJoin#createJoinTransformation`, `#createSyncLookupJoinFunction`, `#validate`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/utils/LookupJoinUtil.java` — `AsyncLookupOptions#AsyncLookupOptions`, `RetryLookupOptions#fromJoinHint`, `LookupJoinUtil#getMergedAsyncOptions`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/LookupJoinCodeGenerator.scala` — `LookupJoinCodeGenerator#generateSyncLookupFunction` and left-`RowKind` retention
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/LookupJoinRunner.java` — `LookupJoinRunner#processElement`, `#padNullForLeftJoin`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/AsyncLookupJoinRunner.java` — `AsyncLookupJoinRunner#asyncInvoke`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/KeyedLookupJoinWrapper.java` — `KeyedLookupJoinWrapper#open`, `#processElement`
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java` — `ExecutionConfigOptions` async-lookup and state-TTL options
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecTemporalJoin.java` — `StreamExecTemporalJoin#createJoinOperator` for the distinct row-time path
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStatefulOperators`
- `repos/velox/velox/core/PlanNode.h` — `IndexLookupJoinNode#IndexLookupJoinNode`, `#isSupported`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java` — `NexmarkTest#executeQuery` and its limited q13 comment
