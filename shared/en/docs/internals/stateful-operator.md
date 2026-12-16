# Stateful operators: the streaming runtime inside Velox

The streaming runtime under `velox/experimental/stateful/`: how it reshapes Velox's batch-born execution for unbounded streams, and the API surface a new stateful operator implements. Read [runtime execution](runtime-execution.md) first for how Java drives this side; this page is the C++ interior, with the detailed typed keyed-state contract in the [implementation guide](../stateful-operator-implementation.md).

Three design decisions carry everything:

1. **Pull-based single thread**: `StatefulTask` extends `exec::Task` pinned to `ExecutionMode::kSerial` — no driver threads; Java advances it one round per record or timer callback.
2. **Composition over rewrites**: `StatefulOperator` is a shell holding a native `exec::Operator` (stateless FilterProject/TableScan reused as-is); operators with stateful semantics subclass the shell instead.
3. **One event model**: data records, watermarks, and idle markers are all `StreamElement`s on the same channel.

```text
+---------------- StatefulTask (exec::Task, kSerial) ----------------+
|  operatorChain_ = StatefulOperator chain                            |
|                                                                     |
|   +------------------ StatefulOperator (shell) ----------------+    |
|   | operator_      embedded native exec::Operator              |    |
|   |                (FilterProject / TableScan / HashProbe ...) |    |
|   | targets_       downstream shells                           |    |
|   | keyedBackend_  optional operator-owned KeyedStateBackend   |    |
|   +-------------------------------------------------------------+    |
|                                                                     |
|  advance: chain head advanceWithFuture                              |
|    -> operator_->getOutput() pulls the native operator             |
|       -> pushOutput: result -> targets[i]->addInput + advance      |
|          (recursive cascade; no intermediate queues; the chain     |
|           tail feeds the task's pendings_, awaiting Java's get)    |
|                                                                     |
|  events: StreamRecord / Watermark / WatermarkStatus, same channel  |
+---------------------------------------------------------------------+
  side paths: watermarks travel processWatermark along the chain
  (multi-input merges to the minimum before emitting); timers fire
  Triggerable#onEventTime/onProcessingTime (processing-time callbacks
  go back through the Java mailbox); snapshotState/restoreState walk
  the wrapped operator, owned backend, and targets.
```

| Stage | Entry point | Question answered |
|---|---|---|
| 1 Event model | `StreamElement` hierarchy (`experimental/stateful/StreamElement.h`) | what flows on the chain |
| 2 The task | `StatefulTask::create` / `#init` / `#initStateBackend` | how the pull-based task is built and the backend injected |
| 3 The shell | `StatefulOperator` (`StatefulOperator.h/.cpp`) | how native operators are wrapped and the chain cascades |
| 4 Planning | `StatefulPlanner::plan` / `#transformStatefulOperators` | where a new operator plugs into assembly |
| 5 State and timers | `KeyedStateBackend` typed API and its fixed-type legacy factories | which state surface new and old operators use |
| 6 Checkpoint | `StatefulOperator#snapshotState` / `#restoreState` | how an operator-owned backend joins task checkpoints |
| 7 Exemplar | `GroupAggregator` (`agg/GroupAggregator.h/.cpp`) | how a typed keyed operator processes one batch |

## Stage 1: one event model

`StreamRecord` (payload: a `RowVectorPtr` — the chain stays vectorized end to end), `Watermark` (event time advanced to t), `WatermarkStatus` (this input is idle; downstream should not wait for its watermark). One element type means one addInput/output path and one cascade implementation; data and control messages do not compete for dedicated channels.

## Stage 2: the task

`StatefulTask::create` registers in the task pool; the constructor's whole body is the `kSerial` argument. `init` builds and initializes the chain. `initStateBackend` takes parameters from the Java side, builds the task-level `StateBackend`, and injects it into every operator. A keyed operator creates its own operator-owned backend through `StateBackend::createKeyedStateBackend` in `initializeStateBackend`; only HEAP currently implements this typed creation path, while declaring ROCKSDB fails loud rather than implying an available engine.

## Stage 3: the shell and the cascade

`StatefulOperator` holds the embedded native operator, downstream targets, and an optional operator-owned `keyedBackend_`. The base-class virtuals form the streaming lifecycle API — `initialize`, `initializeStateBackend`, `initializeState`, `isFinished`, `addInput`, `advance`, `advanceWithFuture`, `close`, `finish`, `processWatermark`, `processWatermarkStatus`, and `checkWatermarkStatus` — and the default implementations delegate to the embedded operator and recurse into targets, so a purely stateless transform plugs in with zero code.

The load-bearing method is `pushOutput`: a non-tail operator's output goes directly to `targets_[i]->addInput` + `advance` (recursion); the tail hands elements to the task's pendings_. One advance rolls data to the tail or parks it inside an operator (a window accumulating) — no queues in between. `finish` drains: noMoreInput, then loop getOutput until dry — window operators flush their last outputs here. Multi-input watermark handling merges per-input watermarks (combined minimum) and emits status transitions on idle changes, mirroring Flink's combined watermark semantics.

## Stage 4: assembly dispatch

`StatefulPlanner#transformStatefulOperators` unwraps each `StatefulPlanNode` and dispatches on the inner node type: stateful-specific nodes get custom transforms that construct the corresponding `StatefulOperator` subclass; everything else goes through the generic wrapper ([plan serialization](plan-serde.md)). The planner no longer builds the KeySelector or typed State for the operator; they are bound and registered in `initializeStateBackend`. **A new operator's assembly hook is a branch in this ladder.**

## Stage 5: state and timers

New keyed operators use the non-template `KeyedStateBackend` typed API, name no Heap physical type directly, and do not use the fixed-type legacy factories:

| API | Shape | Typical use |
|---|---|---|
| `StateBackend::createKeyedStateBackend` | `StateKeySpec` plus task parameters -> `unique_ptr<KeyedStateBackend>` | create the backend and check global-key placement centrally |
| `KeySelector::probe` | input columns -> `StateKeyHandle`, distinctKeys/distinctOf | batch key resolution without creating state entries |
| `getOrCreateAggregatingState<N>` | descriptor -> `TypedAggregatingState<N>` | aggregate accumulator rows |
| `getOrCreateValue/List/MapState<N,...>` | descriptor -> the corresponding TypedState | single values, sequences, and map sub-indexes |
| `commit()` / `reclaim()` | called in order at each batch boundary | commit changes and release resources no entry references |
| `createTimerService(triggerable)` | fixed-type legacy entry -> `InternalTimerService` | legacy timers; fails loud until migrated |

The typed path has no current-key discipline: every state call receives a `StateKeyHandle` and Namespace explicitly. The handle owns nothing. A byte-backed view is guaranteed only until that client's next probe; Heap StateMap entries pin their rows through HeapStateKeySpace refcounts within the owning backend's lifetime while the entry contract holds. Operators read values through `extractKeyColumn`; data retained across batches or scopes is serialized key bytes or extracted key columns, never a handle.

Legacy `ValueState<K,N,V>`/`ListState`/`MapState` interfaces and the unmigrated window/join/rank operators remain, but their fixed-type backend entries fail loud until migrated. Any current-key setup stays inside those legacy implementations; it is not part of the typed API, whose optional and nullable-pointer semantics must not be mixed with legacy behavior.

`InternalTimerService` offers `registerEventTimeTimer` / `registerProcessingTimeTimer` / `delete...` / `advanceWatermark` — event-time timers fire on watermark advance; processing-time callbacks route back through Java's mailbox ([runtime execution](runtime-execution.md)).

## Stage 6: checkpoint

`StatefulOperator#snapshotState` recursively handles three sources: the wrapped operator snapshot, the operator-owned keyed backend, and targets. A typed backend emits its keyed stream through `snapshot(CheckpointSink&)`; the walk wraps it in an envelope carrying `VSKR` magic/version, planNodeId, and payload length before returning it to Java. Snapshot automatically runs `commit()/reclaim()` first.

Restore runs construct -> `initializeStateBackend` to register states -> `beginRestore` -> direct `restore(CheckpointSource&)` for each matching record -> `completeRestore` -> running. The walk pairs begin/complete once for all matching streams; `restoreBytes` is only a standalone single-stream convenience. The backend validates the complete schema table before writing entries, skips non-overlapping key-group streams after validation, and restores only its assigned range from overlapping streams.

Current synchronous Heap snapshots use StateMap COW and RAII resource guards. RocksDB classes and extension interfaces do not imply an available engine: the typed public creation entry remains `VELOX_UNSUPPORTED` for ROCKSDB, and the old claim that new typed operators directly read and write Flink's live RocksDB instance is not a current capability. Record retention, Java Union State, complete rescale, cross-backend migration, and asynchronous deep copy are all outside the current delivery boundary.

## Stage 7: the exemplar

`GroupAggregator` is the exemplar for a typed keyed operator:

1. `initialize` creates aggregate functions and checks plan capabilities; a retracting plan probes `RetractableAggregate` here.
2. `initializeStateBackend` builds through the StateBackend public creation entry, binds a non-template KeySelector, and registers `TypedAggregatingState<VoidNamespace>` through its descriptor.
3. `addInput` only stashes the record; `advance` performs probe, `rows(...,created)`, before-images, accumulate/retract, after-images, changelog, and output.
4. After removing retired keys it calls `commit()/reclaim()` in order; key columns return through `extractKeyColumn`, and the operator touches neither HeapStateKeySpace nor the value RowContainer.
5. `close` and destruction share an idempotent release path ordered State, selector, backend close/reset, while Aggregate callback targets are still alive.

`WindowAggregator` remains a historical reference for legacy state and timers, but a new keyed operator must not copy its fixed-type state acquisition or old backend-construction pattern; current-key handling in other legacy operators is likewise outside the typed API.

## Adding a new stateful operator

1. **Plan node** (Velox): node class in `StatefulPlanNode.h` modeled on `GroupAggregationNode`, carrying all static parameters and `StateKeySpec`; `serialize()` plus `static create`; register in `StatefulPlanNode::registerSerDe()`.
2. **Java mirror** (Velox4j): same-named same-field PlanNode under `plan/` plus the StateKeySpec mirror required by the target branch, registered in `ISerializableRegistry` — names must match C++ serde exactly ([plan serialization](plan-serde.md)). The C++ plan field/accessor remains `keyedStateSpec`.
3. **Operator** (Velox): inherit `StatefulOperator` (plus `Triggerable` for timers); model a keyed operator on `GroupAggregator`, building the backend and registering states in `initializeStateBackend`, and processing batches in `advance`.
4. **Factory** (Velox): the `transformStatefulOperators` branch constructing the operator (stage 4).
5. **Planner side** (Gluten): the ExecNode override building the node ([plan rewrite](plan-rewrite.md)); keep the Flink transformation non-keyed.
6. **Runtime side** (Gluten): usually plain `GlutenOneInputOperator` already suffices; subclass only for special lifecycles.

Must-implement API summary: the node's serialize/create/registerSerDe trio; the operator's `initialize`/`addInput`/`advance` (plus `initializeStateBackend` for keyed state); the factory branch; Java-side serde registration; idempotent close/destruction for resource-owning operators. Optional by semantics: `processWatermark`, `checkWatermarkStatus`, `numInputs`, `needsFinishDrain`.

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Legacy and typed state semantics are mixed | fixed-type legacy calls or current-key setup leak into a typed operator | typed calls pass `StateKeyHandle` explicitly and retain only serialized key bytes or extracted columns beyond a scoped view |
| A new operator accidentally depends on Heap | direct Heap construction, HeapStateKeySpace/RowContainer access, or manual accumulator wiring | use the StateBackend public creation entry and typed API; read keys through extractKeyColumn |
| Downstream never initializes | an overridden `initializeState`/`initializeStateBackend` forgot recursion | recurse into targets like the default does |
| Output never reaches Java | produced outside `pushOutput` | everything exits through pushOutput; the tail feeds pendings |
| Event-time timers never fire | they advance with watermarks only | check the watermark actually reaches the operator, including idle inputs |
| State disappears after restore or emits a spurious first insert | the backend missed the task checkpoint walk, or created semantics are wrong | use the operator-owned backend and a real StatefulTask recovery test; restored entries must have created=false |
| RocksDB initialization reports unsupported | an extension interface was mistaken for an available engine | only HEAP is currently available on the typed path; ROCKSDB stays fail-loud |
| Last window output is lost | flush happens in `finish` | respect `needsFinishDrain` and the drain loop |
