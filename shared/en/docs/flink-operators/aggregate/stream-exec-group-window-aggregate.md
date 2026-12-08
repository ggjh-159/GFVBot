# StreamExecGroupWindowAggregate

Scope: Apache Flink `release-1.19.3` for the 1.19.3 line. This page covers the legacy `GROUP BY TUMBLE/HOP/SESSION(...)` path, not `FROM TABLE(TUMBLE/HOP/SESSION(...))`; metadata `version = 1`, minimum plan/state version 1.15.

## Name and hierarchy

| Layer | Name |
| --- | --- |
| SQL/logical | Legacy group-window function represented by `FlinkLogicalWindowAggregate` and `LogicalWindow` |
| Physical RelNode | `StreamPhysicalGroupWindowAggregate` |
| ExecNode | `StreamExecGroupWindowAggregate`, serialized as `stream-exec-group-window-aggregate` |
| Transformation | `group-window-aggregate` |
| Runtime | Legacy group-window `WindowOperator`, normally an `AggregateWindowOperator` built by `WindowOperatorBuilder` |
| Non-goal | TVF LocalWindowAggregate/GlobalWindowAggregate two-stage optimization |

## Purpose and changelog

- Aggregates rows by ordinary keys plus a legacy tumbling, sliding or session window and returns named window properties.
- Default end-of-window firing produces one result per key/window. With early/late firing, `produceUpdates` enables retracting update output rather than append-only final output.
- `needRetraction` is derived from whether the input is insert-only. It is separate from the emit strategy.
- `WindowEmitStrategy#checkValidation` rejects early/late EMIT strategies for SESSION; session allowed lateness is forced to zero because retraction is unsupported.

## Parameters and configuration

| Field or option | Meaning |
| --- | --- |
| `grouping` | Ordinary group keys; the window is represented separately |
| `aggCalls` | Aggregate calls, or table-aggregate calls in the broader physical family |
| `window` | `TumblingGroupWindow`, `SlidingGroupWindow` or `SessionGroupWindow` |
| `namedWindowProperties` | Legacy `start`, `end`, `rowtime`/`proctime` properties |
| `needRetraction` | Whether input updates require retraction-capable handlers |
| `table.local-time-zone` | Time-zone shift for applicable timestamp types |
| `table.exec.mini-batch.enabled`, `table.exec.mini-batch.size` | Persisted as consumed options; runtime emit behavior still depends on the selected window/emit strategy |
| `table.exec.emit.early-fire.*`, `table.exec.emit.late-fire.*` | Legacy early/late trigger configuration; unsupported for SESSION |
| `table.exec.emit.allow-lateness`, `table.exec.state.ttl` | Late-data and cleanup inputs for non-session late firing |

## Flink implementation

### Rules and translation

1. `StreamPhysicalGroupWindowAggregateRule#matches` requires simple grouping and no Python aggregate. `convert` requests grouping-key distribution and computes `WindowEmitStrategy`.
2. `StreamPhysicalGroupWindowAggregate#translateToExecNode` derives `needRetraction` from `ChangelogPlanUtils#inputInsertOnly` and constructs the ExecNode.
3. `StreamExecGroupWindowAggregate#translateToPlanInternal` detects count windows, resolves the rowtime field index, derives accumulator/result types and creates a result equaliser.
4. `createAggsHandler` enables merge for time-sliding and SESSION windows, selects `TimeWindow` or `CountWindow`, and generates scalar or table namespace handlers.
5. `createWindowOperator` configures `WindowOperatorBuilder` for event-time, processing-time or count windows and applies trigger, update and allowed-lateness settings.

### State, timers, checkpoint, and merge

- The legacy `WindowOperator` maintains keyed, window-namespaced accumulator `ValueState` and per-window state data views; panes share the same key/window namespace.
- Event-time rows require a rowtime attribute and watermarks. Processing-time windows use processing-time timers; count windows do not require watermarks.
- Event-time cleanup uses `window.maxTimestamp() + allowedLateness`; processing-time cleanup uses `window.maxTimestamp()` and ignores allowedLateness. Firing emits through the trigger and cleanup removes window state.
- Sliding time windows merge accumulators across panes. SESSION uses a `MergingWindowAssigner`/`MergingWindowProcessFunction`, merges state and timers when windows overlap, and combines trigger state.
- Keyed state and timer-service state are included by the runtime state/checkpoint framework. The ExecNode itself only creates and keys the transformation; it does not implement a separate checkpoint format.

## Nexmark q11: SQL fact versus physical proof

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q11.sql` proves all of the following SQL-level facts:

```sql
SELECT B.bidder, COUNT(*) AS bid_count,
       SESSION_START(B.`dateTime`, INTERVAL '10' SECOND),
       SESSION_END(B.`dateTime`, INTERVAL '10' SECOND)
FROM bid B
GROUP BY B.bidder, SESSION(B.`dateTime`, INTERVAL '10' SECOND);
```

- This is the legacy SESSION syntax with one `COUNT(*)`, grouped by bidder and an event-time 10 s gap.
- `ddl_gen.sql` and `ddl_kafka.sql` declare `WATERMARK FOR dateTime AS dateTime - INTERVAL '4' SECOND`; the views project that rowtime column.
- It is a GroupWindowAggregate candidate, but the file contains no EXPLAIN evidence. Confirm `GroupWindowAggregate(window=[SessionGroupWindow...])` with the actual planner and options.
- Do not rewrite it conceptually as TVF `SESSION` in this page, and do not assign Local/GlobalWindowAggregate nodes: the TVF two-stage rule explicitly rejects SESSION.

## GFV mapping and local limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupWindowAggregate.java`, `StreamExecGroupWindowAggregate#translateToPlanInternal`, constructs `GroupWindowAggsHandlerNode`, `GroupWindowAggregationNode` and `GlutenOneInputOperator` instead of upstream `WindowOperatorBuilder` output.
- The shadow node supplies zero size/slide/offset and TODO-valued window attributes. It therefore does not carry the upstream method's complete TUMBLE/HOP/SESSION parameter derivation.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`, `StatefulPlanner#transformGroupWindowAggregationOperator`, creates native `GroupWindowAggregator` but hard-codes `SessionWindowAssigner(10, ...)` instead of reading the logical gap.
- `repos/velox/velox/experimental/stateful/GroupWindowAggregator.cpp`, `GroupWindowAggregator#initializeState/#advance/#registerCleanupTimer`, provides native group-window state, assignment, merging hooks and timers.
- In `GroupWindowAggregator#emitWindowResult`, the `produceUpdates` branch is still TODO. Do not claim early/late-fire changelog parity, general legacy-window support, or q11 correctness solely from successful plan construction.
- No local EXPLAIN or q11-specific result evidence is included here; the SQL and mapping establish a candidate path, not verified execution.

## Easy to confuse

- `GroupWindowAggregate` is the legacy syntax family; `WindowAggregate` is the TVF family even when both implement the same window shape.
- SESSION window merging is runtime state/timer merging, not local/global shuffle reduction.
- q11's 10 s gap is not a tumbling 10 s window, and its output includes SESSION_START/SESSION_END.
- Mini-batch options in metadata do not turn this node into the TVF local/global pair.

## Source map

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupWindowAggregateRule.scala`, `StreamPhysicalGroupWindowAggregateRule#matches/#convert`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupWindowAggregate.scala`, `StreamPhysicalGroupWindowAggregate#translateToExecNode`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupWindowAggregate.java`, `StreamExecGroupWindowAggregate#translateToPlanInternal/#createAggsHandler/#createWindowOperator`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/groupwindow/operator/WindowOperator.java`, `WindowOperator#processElement/#registerCleanupTimer/#onEventTime`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/WindowEmitStrategy.scala`, `WindowEmitStrategy#checkValidation/#produceUpdates/#parseAllowLateness`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`, `TwoStageOptimizedWindowAggregateRule#matches`.
