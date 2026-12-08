# StreamExecWindowAggregate

Scope: Apache Flink `release-1.19.3` for the 1.19.3 line. This is the window TVF family, not the legacy GROUP WINDOW family; metadata `version = 1`, minimum plan/state version 1.15.

## Name and hierarchy

| Layer | Name |
| --- | --- |
| SQL/logical | `TUMBLE`, `HOP`, `CUMULATE` or TVF `SESSION` followed by grouping, with TVF window metadata |
| Physical RelNode | `StreamPhysicalWindowAggregate`, derived from `FlinkLogicalAggregate` |
| ExecNode | `StreamExecWindowAggregate`, serialized as `stream-exec-window-aggregate` |
| Transformation | `window-aggregate` |
| Runtime | `WindowAggOperator` built by `WindowAggOperatorBuilder`, with slicing or unslicing processor |
| Optimized relatives | Separate LocalWindowAggregate and GlobalWindowAggregate nodes, only after a planner rewrite |

## Purpose and changelog

- Assigns rows to windows, maintains aggregate state per key/window namespace, and appends requested `window_start`, `window_end` or `window_time` properties.
- The normal TVF result is an `INSERT` when a window fires. It is not an unbounded retracting `GROUP BY` result.
- Upstream TVF `WindowAggOperator` does not support early firing or late firing; rows whose last associated window has fired are dropped.
- `needRetraction` controls aggregate-input handling. It does not imply repeated updating output after a TVF window closes.

## Parameters and configuration

| Field or option | Meaning |
| --- | --- |
| `grouping` | Non-window grouping field indexes and the keyed-state selector |
| `aggCalls` | Aggregate calls evaluated in a window namespace |
| `windowing` | Window spec, time-attribute type and time/slice field index |
| `namedWindowProperties` | Output window properties and their field names |
| `needRetraction` | Whether generated aggregate handlers need retraction support |
| `table.local-time-zone` | Used for `TIMESTAMP_LTZ` window-boundary shifting; persisted in ExecNode metadata |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` disables local/global window rewriting; `AUTO`/`TWO_PHASE` leave it eligible |
| Watermark DDL/strategy | Required to advance event-time windows; processing-time windows use processing-time timers instead |

## Flink implementation

### Rules and translation

1. `StreamPhysicalWindowAggregateRule#matches` requires simple grouping, no Python aggregate, and `WindowUtil#isValidWindowAggregate`.
2. `convert` separates window start/end/time columns from ordinary grouping keys. `buildWindowAggregateNode` creates a `WindowAttachedWindowingStrategy`; `buildCalcProjection` restores the original field order.
3. `PullUpWindowTableFunctionIntoWindowAggregateRule#onMatch` can remove an intervening Calc/window-TVF shape and remap grouping, aggregate arguments and FILTER indexes.
4. `StreamPhysicalWindowAggregate#translateToExecNode` checks emit configuration and passes `AggregateUtil#needRetraction` into the ExecNode. `requireWatermark` is true exactly for rowtime windowing.
5. `StreamExecWindowAggregate#translateToPlanInternal` creates the assigner, derives accumulator types, generates a namespace handler, builds the operator, and sets the transformation key selector/type.

### State, timers, checkpoint, and local/global merge

- `createAggsHandler` enables accumulation and retraction as needed. It adds merge support for shared-slice or unaligned windows and uses `Long` slice-end namespaces for aligned windows or `TimeWindow` for unaligned ones.
- `WindowAggOperatorBuilder#buildSlicingWindowProcessor` chooses shared-slice processing for HOP/CUMULATE, unshared slices for TUMBLE, and installs aggregate combiners.
- `WindowAggOperator#processWatermark` advances event-time progress; processing-time windows advance from `onProcessingTime`. `onTimer` fires and clears the keyed window.
- Slicing processors buffer in managed memory and flush into keyed window state; `UnsliceWindowAggProcessor` updates keyed window state directly. `prepareSnapshotPreBarrier` calls processor checkpoint preparation; `snapshotState` stores and `initializeState` restores union-list watermark state.
- `TwoStageOptimizedWindowAggregateRule#matches` requires rowtime, non-SESSION, partial-merge support, a non-`ONE_PHASE` strategy, and an unsatisfied pre-exchange distribution. It does not require the group-aggregate mini-batch predicate.
- That rule replaces one WindowAggregate with local partial slices, a hash exchange, and a global merge. Seeing only `StreamExecWindowAggregate` means this rewrite did not survive in the displayed plan.

## Nexmark cases: SQL facts versus physical proof

SQL files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`; no corresponding EXPLAIN output is stored there.

| Query | SQL-level window facts |
| --- | --- |
| `q5.sql` | Two event-time HOP branches on `bid.dateTime`, size 10 s and slide 2 s, each with `COUNT(*)`; outer `MAX(num)` is a separate non-window aggregate |
| `q7.sql` | One event-time 10 s TUMBLE on `bid.dateTime`, grouped only by window bounds, with `MAX(price)` |
| `q8.sql` | Two event-time 10 s TUMBLE branches: person by id/name/window and auction by seller/window; both have empty aggregate-call lists in SQL |
| `q12.sql` | One 10 s TUMBLE over `PROCTIME()` with `COUNT(*)` by bidder/window; this is processing-time, not event-time |

Only `EXPLAIN` with the actual DDL and options can confirm `WindowAggregate` versus local/global variants, source reuse, Calc placement and distribution. q12 is not a local/global optimization example.

## GFV mapping and local limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowAggregate.java`, `StreamExecWindowAggregate#translateToPlanInternal`, constructs `AggregationNode(AggregateStep.SINGLE)` plus `StreamWindowAggregationNode` and GFV `WindowAggOperator`.
- Its event-time native plan includes a local aggregation object; its processing-time plan sets that object to null. This internal object is not evidence of separate local/global ExecNodes.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`, `StatefulPlanner#transformStreamWindowAggregationOperator`, maps the node to native `WindowAggregator` or `LocalWindowAggregator`.
- `repos/velox/velox/experimental/stateful/WindowAggregator.cpp`, `WindowAggregator#processWatermarkInternal/#onProcessingTime/#onTimer`, implements native buffering, state updates, timers and output; `sliceStateMergeTarget` remains a TODO returning its input.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/WindowUtils.java`, `WindowUtils#extractWindowParameters`, requires HOP size to be an integral multiple of slide and leaves CUMULATE/SESSION with incomplete size/slide extraction.
- GFV `WindowAggOperator#initializeState` registers `window-aggs` and initializes native state, but it is not the upstream builder/runtime. Upstream watermark union-state restoration and exact late-data behavior need separate verification.
- No local plan evidence proves that q5/q7/q8/q12 all produce this shadow node or execute with Flink-equivalent results.

## Easy to confuse

- TVF WindowAggregate and legacy GroupWindowAggregate have different logical inputs, rules and runtimes.
- Slicing HOP state is not the same optimization as splitting the plan into local/global operators.
- An internal GFV local aggregation object is not a serialized `stream-exec-local-window-aggregate` node.
- Event-time `dateTime` and q12's `PROCTIME()` descriptor have different progress and timer semantics.

## Source map

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWindowAggregateRule.scala`, `StreamPhysicalWindowAggregateRule#matches/#convert/#buildCalcProjection`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWindowAggregate.scala`, `StreamPhysicalWindowAggregate#translateToExecNode/#requireWatermark`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowAggregate.java`, `StreamExecWindowAggregate#translateToPlanInternal/#createAggsHandler`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/WindowAggOperatorBuilder.java`, `WindowAggOperatorBuilder#build/#buildSlicingWindowProcessor`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/common/WindowAggOperator.java`, `WindowAggOperator#processWatermark/#onProcessingTime/#onTimer/#snapshotState/#initializeState/#prepareSnapshotPreBarrier`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`, `TwoStageOptimizedWindowAggregateRule#matches/#onMatch`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/WindowAggOperator.java`, `WindowAggOperator#initializeState`.
