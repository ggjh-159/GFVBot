# StreamExecGlobalWindowAggregate

Scope: Apache Flink `release-1.19.3` for the 1.19.3 line. This is the second stage of a planner-generated P1 physical-plan variant of TVF WindowAggregate, not a standalone SQL operator; metadata `version = 1`, minimum plan/state version 1.15.

## Name and hierarchy

| Layer | Name |
| --- | --- |
| Origin | `TwoStageOptimizedWindowAggregateRule` applied to WindowAggregate over Exchange |
| Physical RelNode | `StreamPhysicalGlobalWindowAggregate`, after local aggregation and global distribution |
| ExecNode | `StreamExecGlobalWindowAggregate`, serialized as `stream-exec-global-window-aggregate` |
| Transformation | `global-window-aggregate` |
| Runtime | TVF `WindowAggOperator` built with `WindowAggOperatorBuilder#globalAggregate` |
| Required input | Local window partial accumulators with slice/window end, not the original raw rows |

## Purpose and changelog

- Merges local partial accumulators into keyed global window state and produces the original WindowAggregate result schema and properties.
- Global grouping refers to the leading key fields of local output; `localAggInputRowType` preserves the original raw input schema needed to regenerate aggregate handlers.
- For HOP/CUMULATE, the global stage also merges shared slices into final windows. For TUMBLE, a slice can directly represent the window.
- The normal final output is an `INSERT` on window firing. Local accumulator rows are internal and must not be exposed as an updating user result.

## Parameters and configuration

| Field or option | Meaning |
| --- | --- |
| `grouping` | Local-output key indexes, normally the contiguous prefix produced by the rule |
| `aggCalls` | Original aggregate calls used to construct merge handlers |
| `windowing` | `SliceAttachedWindowingStrategy` or `WindowAttachedWindowingStrategy` pointing at local slice/window end |
| `namedWindowProperties` | Final output window properties |
| `localAggInputRowType` | Original input row type of the local aggregate, required for handler generation |
| `needRetraction` | Retraction requirement carried into generated aggregate metadata |
| `table.local-time-zone` | Window/slice boundary and firing-time handling |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` prevents creation of this pair; other values do not guarantee it |

## Flink implementation

### Generation and translation

1. `TwoStageOptimizedWindowAggregateRule#matches` enforces event time, non-SESSION, partial-merge support, non-`ONE_PHASE`, and an unsatisfied distribution before creating the pair.
2. `onMatch` places local aggregation before the required exchange, chooses `SliceAttachedWindowingStrategy` for time-attribute input or `WindowAttachedWindowingStrategy` for attached windows, and creates the global node.
3. `StreamPhysicalGlobalWindowAggregate#translateToExecNode` passes both final output type and `inputRowTypeOfLocalAgg`. Its validity rules reject unrelated windowing strategies.
4. `StreamExecGlobalWindowAggregate#translateToPlanInternal` requires `SliceAssigner`, derives separate local/global accumulator metadata, and builds a keyed one-input transformation.

### State, timers, checkpoint, and merge

- The translation creates three generated handlers: `LocalWindowAggsHandler` merges local in-memory accumulators, `GlobalWindowAggsHandler` merges a local accumulator into state, and `StateWindowAggsHandler` merges state slices into a final window.
- `WindowAggOperatorBuilder#globalAggregate` installs `GlobalAggCombiner`; its slicing build still selects shared or unshared processors from the assigner.
- `WindowAggOperator#processWatermark` advances event-time buffered work, while timers call `onTimer` to fire and clear the final window. Processing-time does not reach this two-stage plan through the rule.
- `prepareSnapshotPreBarrier` flushes processor buffers; keyed accumulator state and timers are checkpointed, while `snapshotState` stores and `initializeState` restores the operator's watermark union-list state.
- Global aggregation is not just another SQL `GROUP BY` over local output. Its accumulator-aware handlers and namespace semantics are required for functions such as AVG and for shared-slice HOP.

## Nexmark evidence and non-binding

There is no local EXPLAIN artifact proving that any query produces `GlobalWindowAggregate`. SQL is necessary but insufficient evidence.

| SQL file | Safe conclusion |
| --- | --- |
| `q5.sql` | Two event-time HOP COUNT branches have a possible window shape, but actual global nodes, shared-slice merging and exchange placement require EXPLAIN |
| `q7.sql` | Event-time TUMBLE MAX is only a possible input shape; no two-stage binding is claimed |
| `q8.sql` | Two event-time TUMBLE grouping branches have no explicit aggregate calls; do not infer global aggregate creation |
| `q12.sql` | Processing-time TUMBLE over `PROCTIME()` is excluded by `TwoStageOptimizedWindowAggregateRule#matches`; it is not a global optimization example |
| `q11.sql` | Legacy SESSION uses GroupWindowAggregate and SESSION is explicitly excluded from this TVF rewrite |

The files reside under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. Bind a case only when EXPLAIN contains the local/global pair and its configuration satisfies the rule; never claim that every Nexmark query creates these nodes.

## GFV mapping and local limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGlobalWindowAggregate.java`, `StreamExecGlobalWindowAggregate#translateToPlanInternal`, creates a `StreamWindowAggregationNode` with an internal `localAgg` and GFV `WindowAggOperator`.
- Both nested aggregation objects use `AggregateStep.SINGLE`; the shadow translation does not instantiate the upstream three generated merge handlers. Structural correspondence is not proof of equivalent partial/global merge behavior.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`, `StatefulPlanner#transformStreamWindowAggregationOperator`, creates native `WindowAggregator` with a local operator for event-time input.
- `repos/velox/velox/experimental/stateful/WindowAggregator.cpp`, `WindowAggregator#processWatermarkInternal/#onTimer`, combines flushed local output with window state and emits/clears results.
- In that class, `sliceStateMergeTarget` is still TODO and returns its argument unchanged. Consequently, shared-slice HOP correctness, including any q5 binding, requires specific evidence rather than inference.
- GFV `WindowAggOperator#initializeState` registers `window-aggs` and native RocksDB parameters, but this differs from upstream watermark-state restoration. `GlutenOneInputOperator#snapshotState` invokes native snapshot support; semantic checkpoint equivalence remains to be tested.
- No local plan/configuration evidence links q5/q7/q8/q12 to this shadow node, and q12 is excluded even before GFV-specific limitations.

## Easy to confuse

- GlobalWindowAggregate merges window accumulators; GlobalGroupAggregate merges non-window group accumulators.
- Global does not reread raw input and cannot be understood without its local output schema.
- Slicing merge inside WindowAggregate and local/global merge across an exchange solve different problems.
- q12 is processing-time, and q11 is legacy SESSION; neither demonstrates this optimization.

## Source map

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`, `TwoStageOptimizedWindowAggregateRule#matches/#onMatch`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGlobalWindowAggregate.scala`, `StreamPhysicalGlobalWindowAggregate#isValid/#translateToExecNode`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGlobalWindowAggregate.java`, `StreamExecGlobalWindowAggregate#translateToPlanInternal/#createAggsHandler`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/WindowAggOperatorBuilder.java`, `WindowAggOperatorBuilder#globalAggregate/#buildSlicingWindowProcessor`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/common/WindowAggOperator.java`, `WindowAggOperator#processWatermark/#onTimer/#prepareSnapshotPreBarrier/#snapshotState/#initializeState`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/WindowAggOperator.java`, `WindowAggOperator#initializeState`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`, `GlutenOneInputOperator#snapshotState`.
