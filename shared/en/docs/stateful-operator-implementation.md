# Stateful operator implementation guide

The implementation contract for new stateful operators: what the backend-neutral keyed-state API guarantees, what the operator implements, and how state management is delegated to the backend. This is the primary technical reference for the spec and design stages; for the operator shell, event model, and task-driven execution see [internals/stateful-operator.md](internals/stateful-operator.md).

Interface baseline (re-verified 2026-12-15 against `bigo-sg/velox#111` as merged: squash commit `b2d7229c09` on `gluten-20260829`, which also carries the final key-space naming and the batch-scoped handle contract). GroupAggregator guidance follows `bigo-sg/velox#86`, which is still open; its public head `7f000efe6a` carries the same GroupAggregator revision this guide describes, and `GroupAggregatorTest` lives there, not on `gluten-20260829` yet. The RocksDB engine (`RocksDBStateBackend` fails loud with `VELOX_UNSUPPORTED`), cross-backend checkpoint migration, and the complete rescale flow are outside that baseline.

## Overview

```text
gluten planner (Java)                velox native (C++)
──────────────────────              ─────────────────────────────────────────
shadow ExecNode                     StatefulTask
  builds operator node               ├─ initializeState (params, records)
  + StateKeySpec                     │    ├─ task-level StateBackend
  wrapped in StatefulPlanNode        │    ├─ register states and run restore lifecycle
  JSON across JNI ───────────►       │    └─ completeRestore before running
GlutenOneInputOperator              StatefulOperator (keyed operator)
(Flink side stays non-keyed)          ├─ initialize()               stateless setup
                                      ├─ initializeStateBackend()   build backend, register states
                                      ├─ addInput()/advance()       stash and process batches
                                      └─ close()/destructor         idempotent release
                                    KeyedStateBackend (non-template)
                                      ├─ StateKeySpace/KeySelector -> StateKeyHandle
                                      ├─ StateRegistry: StateStorage by name
                                      ├─ typed state factories -> erased storage
                                      └─ snapshot/restore: streaming checkpoints
                                    HeapKeyedStateBackend
                                      ├─ HeapStateKeySpace: heap key identity and refcounts
                                      └─ StateTable/StateMap: entries and COW snapshots
```

| Layer | Responsibility |
|---|---|
| Plan (gluten+velox4j) | operator node, `StateKeySpec` (key channels and types as pure plan data), serde mirror |
| Task (`StatefulTask`) | `KeyedStateBackendParameters` (backend type, maxParallelism, key-group sub-range), checkpoint orchestration |
| Operator (`StatefulOperator` subclass) | lifecycle, business logic, changelog, descriptors and aggregate callbacks; no knowledge of physical key layout |
| Keyed backend (`KeyedStateBackend`) | key resolution, typed state creation, same-name state identity checks, batch boundaries, checkpoint/restore, resource release |
| Heap physical implementation | HeapStateKeySpace interning, StateTable/StateMap entries, accumulator RowContainer, key reclamation, COW snapshots |

### Source layout

Paths below are relative to `velox/experimental/stateful/` at the baseline commit:

- Public key, backend, and state interfaces: `state/StateKeyHandle.h` (`StateKeyHandle`, `StateKeyOps`, `StateKeySerializer`), `state/StateKeySpace.h` (`StateKeySpace`, `ProbeResult`), `state/KeyedStateBackend.h`, `state/State.h`, and `state/TypedState.h`.
- Shared registry, descriptors, codecs, and checkpoint lifecycle stay at the `state/` root: `StateRegistry.h`, `StateDescriptor.h`, `KeyColumnCodec.h`, `KeyTypeSupport.h`, `CheckpointStream.h`, and `CheckpointListener.h`.
- Heap implementations live under `state/heap/`: `HeapStateKeySpace.h`, `HeapKeyedStateBackend.h`, `HeapStateStorage.h`, `HeapAggregatingState.h`, `StateTable.h`, `StateMap.h`, `KeyRowLifecycleObserver.h`, and `HashMapStateBackend.h/.cpp`.
- RocksDB stubs and future implementation anchors live under `state/rocksdb/`; their presence does not make the engine available. The independent contract-test byte backend is `tests/ByteKeyedStateBackend.h` (`ByteKeySpace`).

## Backend contract

| Guarantee | Mechanism |
|---|---|
| Backend-neutral key representation | operators, KeySelector, Backend, and State use non-template `StateKeyHandle{ops,handle,hash,keyGroup}`; a heap handle is a HeapStateKeySpace row, while a byte-backed handle is an encoded-bytes view |
| Encapsulated physical operations | `StateKeyOps` owns exact comparison, current-backend serde, batched `extractKeyColumn`, and restore construction; operators never dereference handles or access RowContainer directly |
| Probe creates no state | one probe returns `distinctKeys` in first-occurrence order plus the input-row-to-distinct-key `distinctOf` mapping; heap probing may intern a key row but creates no Value/List/Map/Aggregating entry |
| Unique key identity | heap probing uses `HashTable::groupProbe`; hash only locates candidates and exact comparison follows, so collisions never merge keys; restore enters through the same HeapStateKeySpace |
| Current-backend key serde | `StateKeySerializer` encodes through the key's own `StateKeyOps` and deserializes through the target key space; it does not provide cross-backend reads or migration |
| Scoped, non-owning handles | `StateKeyHandle` owns nothing. Heap StateMap entries pin rows through HeapStateKeySpace refcounts, keeping them stable within the owning backend's lifetime while that entry contract holds; a byte view is guaranteed only until that client's next probe. Cross-batch or cross-scope retention uses serialized key bytes or extracted key columns, never a handle |
| Stable sharding | `keyGroup = hash % maxParallelism`; the backend serves only `[startKeyGroup,start+num)`; an empty key set denotes global state, and the common factory requires a subtask whose range starts at key group 0 |
| Consistent state identity | `StateRegistry + StateMeta` reuses storage by name and checks StateKind, Namespace kind/schema/runtime type, value schema, and ordered runtime types; registration happens only after the factory succeeds |
| Detectable new aggregate entries | `AggregatingState::rows()` returns opaque accumulator rows and `created` flags in batch; first sight or recreation after removal is true, while existing and restored entries are false |
| Explicit batch boundary | `commit()` commits changes still held by the backend and `reclaim()` releases resources no entry references; the operations are separate, and even an in-place heap backend follows the same contract |

Heap row pinning does not make an arbitrary probe handle a cross-batch cache: a probe-only row has no entry reference and is reclaimable at `reclaim()`. Only framework owners with explicit contracts (the selector's current batch, `ProbeResult`, and Heap `StateMap` entries) retain handles; data leaving those scopes must be retained as serialized key bytes or extracted key columns.

Key columns currently support fixed-width scalars and varchar/varbinary; complex types must first be reduced to supported scalar columns. A default-constructed empty `StateKeyHandle` is only a container placeholder and must never enter state storage.

## Choosing a state handle

The selection baseline is the native Flink operator's state design: an operator that uses keyed state in Flink must use keyed state here; operator state only where Flink itself uses operator state — never substituted for keyed state for implementation convenience. A deviation requires Flink source evidence and a user ruling. The authoritative reference for the two state kinds is the Flink documentation: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/state/ .

New operators use the typed factories on `KeyedStateBackend`; every handle below takes `StateKeyHandle` directly and has no K template parameter.

| Handle | Descriptor | Operator-side value shape and semantics | Fits |
|---|---|---|---|
| `TypedAggregatingState<N>` | `AggregatingStateDescriptor` | opaque accumulator row with the same layout as HashAggregation | aggregation functions updating accumulator slots |
| `TypedValueState<N,V>` | `ValueStateDescriptor<V>` | `std::optional<V>` distinguishes a miss from a stored zero; a pointer-like null update removes the entry | per-key single values and markers |
| `TypedListState<N,T>` | `ListStateDescriptor<T>` | list elements; a miss reads as an empty list and null elements are preserved | per-key append sequences |
| `TypedMapState<N,UK,UV>` | `MapStateDescriptor<UK,UV>` | distinguishes a missing UK from a present UK with null UV; put stores owning UK/UV | per-key sub-indexes such as join and rank |

Namespace type `N`: use `VoidNamespace` without a second addressing dimension and a concrete Namespace for windows and similar cases. The concrete type provides static `kKind`, `equals/hash/clone`, and a serializer through `NamespaceSerializerTraits<N>`; it need not be default-constructible. Storage uses runtime `Namespace`, while the typed adapter retains compile-time N checking.

Legacy `ValueState<K,N,V>`, `ListState<K,N,T>`, and `MapState<K,N,UK,UV>` remain only for operators that have not migrated; their fixed-type backend entries fail loud until that migration. Typed handles do not inherit the legacy interfaces; in particular, do not mix typed ValueState optional semantics with legacy nullable-pointer semantics.

Aggregating descriptor and callback contract:

- `aggregates` and `accumulators` correspond one-to-one in the same order; the state wires each Aggregate's allocator and offsets while constructing value storage, so the operator never calls `valueRows()`, `setAllocator()`, or `setOffsets()`.
- `initializeRows(rows,numRows)`: initializes a batch of newly created rows by wrapping `Aggregate::initializeNewGroups`.
- `mergeRow(row,columns)`: on restore, the state first constructs and initializes a fresh row through `initializeRows`, then invokes this callback to merge one row of intermediate columns through `addSingleGroupIntermediateResults`; the callback itself does not initialize the row again.
- `setOperatorColumns({BIGINT()},{0})` declares operator-owned dependent columns; only BIGINT is currently supported. The state explicitly initializes and carries them through snapshot/restore, includes their layout in the value schema, and creates no hidden Aggregate.
- Aggregate pointers and callbacks are non-owning; each descriptor uses distinct Aggregate instances, and the Aggregate objects plus operator captures must outlive the state and backend.

## Step-by-step implementation

### 1 Plan node (mirrored across three repos)

- Velox: add the node class to `StatefulPlanNode.h` (model on `GroupAggregationNode`: handler child plus `StateKeySpec`) with the serialize/create/registerSerDe trio.
- Velox4j: provide the `StateKeySpec` mirror and serde registration expected by the target branch; the C++ class was renamed from `KeyedStateSpec` to `StateKeySpec`, but the plan field and C++ accessor remain `keyedStateSpec`, so do not rename the field as well.
- `StateKeySpec` carries only key channels and types; backend type and key-group range come from task parameters, and the runtime backend is created only in `initializeStateBackend`.

### 2 Planner dispatch

`StatefulPlanner#transformStatefulOperators` dispatches on the inner node type; a new operator adds one branch: recursively build targets, create an `EmptyOperator` placeholder, and construct the streaming operator. Pure streaming operators have no batch body; all processing lives on the streaming path.

### 3 Operator lifecycle

| Hook | Responsibility | Discipline |
|---|---|---|
| Constructor | hold the node pointer | pin plan constraints as CHECKs (output schema and unsupported semantics) |
| `initialize()` | stateless facilities such as aggregate functions through `makeAggregateInfos` | never touch state; probe `RetractableAggregate` support here for retracting plans |
| `initializeStateBackend()` | build the keyed backend, bind the selector, and register every checkpointed state | registration completes before restore |
| `addInput()` | stash the pending StreamElement | GroupAggregator checks that no prior input is pending and performs no aggregation here |
| `advance()` | process the batch, plan changelog, clean up, and run the batch boundary | return for empty input; never reuse batch key/row views afterwards |
| `close()` and destructor | share idempotent `releaseKeyedState()`; only `close()` subsequently calls base close | State, selector, then backend close/reset while Aggregates are still alive |

Five steps of `initializeStateBackend`:

1. Build through `stateBackend->createKeyedStateBackend(spec,memoryPool())`; the common wrapper checks that global state belongs to the subtask starting at key group 0.
2. Bind `KeySelector(backend->keySpace(),spec.keyChannels())` to the backend StateKeySpace; the selector has no template parameter.
3. Build the descriptor; Aggregating needs Aggregate pointers, accumulators, and init/merge callbacks together.
4. Declare operator columns before state creation, then obtain the typed handle through `getOrCreateXxxState<N,...>()`; the state performs wiring.
5. Call the base implementation to forward downstream.

Reference excerpt (`GroupAggregator::initializeStateBackend`):

```cpp
void GroupAggregator::initializeStateBackend(StateBackend* stateBackend) {
  const auto& spec = *node_->keyedStateSpec();
  keyedBackend_ = stateBackend->createKeyedStateBackend(spec, memoryPool());
  keySelector_ = std::make_unique<KeySelector>(
      keyedBackend_->keySpace(), spec.keyChannels());

  std::vector<exec::Aggregate*> functions;
  std::vector<exec::Accumulator> accumulators;
  for (const auto& aggregate : aggregates_) {
    functions.push_back(aggregate.function.get());
    accumulators.emplace_back(
        aggregate.function.get(), aggregate.intermediateType);
  }
  AggregatingStateDescriptor descriptor(
      "group-agg-accumulators",
      std::move(functions),
      std::move(accumulators),
      [this](char** rows, size_t numRows) { initializeRows(rows, numRows); },
      [this](char* row, const std::vector<VectorPtr>& columns) {
        mergeRow(row, columns);
      },
      memoryPool());
  const bool countsInOperatorColumn =
      needRetraction_ && recordCounter_ == nullptr;
  if (countsInOperatorColumn) {
    descriptor.setOperatorColumns({BIGINT()}, {0});
  }
  state_ =
      keyedBackend_->getOrCreateAggregatingState<VoidNamespace>(descriptor);
  if (countsInOperatorColumn) {
    recordCounter_ = std::make_unique<RecordCounter>(state_.get(), 0);
  }

  StatefulOperator::initializeStateBackend(stateBackend);
}
```

The public `createKeyedStateBackend` entry is a non-virtual wrapper, not a free function template: it runs common checks and then dispatches to the protected `doCreateKeyedStateBackend` virtual. `HashMapStateBackend` creates the heap backend; declaring ROCKSDB fails with `VELOX_UNSUPPORTED` until its engine exists and never silently falls back to heap.

Seven-step `addInput`/`advance` pattern (`GroupAggregator` is the reference):

1. `addInput` stashes the `StreamRecord`; `advance` takes the pending record and returns for an empty batch.
2. `keySelector_->probe(input)` produces `distinctKeys/distinctOf`; no `newGroups` flag is read from the probe.
3. `state_->rows(distinctKeys,ns,stateRows,created)` resolves accumulator rows; extract before-image final values and, for a retracting plan, before-image record counts.
4. Split by RowKind: `+I/+U` accumulate through `addRawInput`, while `-U/-D` retract through `RetractableAggregate::retractRawInput`; both directions share constant, input-column, and FILTER-mask handling, and unsupported capabilities fail loud at initialization or input entry.
5. Extract after-images and plan changelog: insert-only processing uses `created` and value changes; retracting processing also uses before/after record counts.
6. Build and `pushOutput`: read key columns through `KeySelector::extractKeyColumn`; `-U/-D` use before-images and `+I/+U` use after-images.
7. Remove retired keys, then call `keyedBackend_->commit()` and `reclaim()`; the operator's batch key and row views end here, while Heap entries keep only their own refcount-pinned handles.

Key changelog and retraction rules:

- Insert-only processing: a newly created entry emits `+I`; a changed existing entry emits `-U/+U` or only `+U` according to the plan; an unchanged entry emits nothing; a restored entry is not new.
- A retracting plan reuses a qualifying plan-visible `count(*)` when present and otherwise uses an operator-owned BIGINT dependent column; that `count(*)` must also support retraction.
- A first-seen key emits `+I` only when its batch nets positive, otherwise it is cleared silently; a live key reaching exactly zero emits `-D` with the before-image and clears state; a negative count remains live.
- Current retractable COUNT/SUM fixtures are test-local and prove operator control flow only; production retraction acceptance still requires a real retractable aggregate.

Watermarks cascade by default; only event-time operators such as windows override `processWatermark`.

### 4 Gluten wiring

- Shadow-override the ExecNode inside the Flink package: `translateToPlanInternal` builds the velox4j node tree wrapped in `StatefulPlanNode`, using `GlutenOneInputOperator` at runtime.
- Iron rule: **the Flink-side transformation stays non-keyed**. Keys belong to Velox (`StateKeySpec` feeds the C++ backend), and routing is decided by C++ StreamPartition; declaring a Flink key selector makes the runtime recompute key groups with the Flink hash and assert against KeyGroupRange, conflicting with Velox routing at parallelism greater than one.

### 5 Checkpoint

- The `StatefulOperator` base owns the operator backend; the checkpoint walk collects and restores it through `ownedKeyedStateBackend()`, so each operator need not rewrite persistence code.
- The public streaming interface is `snapshot(CheckpointSink&)` and `restore(CheckpointSource&)`; `snapshotBytes()/restoreBytes()` are in-memory conveniences. Snapshot runs commit/reclaim first.
- The outer walk record uses a `VSKR` envelope: magic, independent envelope version, planNodeId, and payload length. Foreign records are skipped; a record with the protocol magic but an unknown version, truncation, overflow, or trailing bytes fails loud.
- The inner CheckpointStream stays at v1: header (maxParallelism, key-group range, flags), schema table, entries by key group, then CRC32. StateKind and `type_index` remain process-local and are not added to the wire format.
- Restore lifecycle is fixed: construct, register states, `beginRestore`, call `restore(source)` directly for every matching record, `completeRestore`, then run. The walk must not call `restoreBytes` per record because that convenience pairs its own begin/complete.
- Restore validates the complete schema table before writing entries; an unknown or incompatible state fails before any entry write. Restored keys are constructed through the current backend's `StateKeyOps`; Heap deserialization re-enters `HeapStateKeySpace`, so restored and runtime keys with equal values share identity.
- A non-overlapping key-group stream is counted and skipped after header/CRC validation; an overlapping stream restores only key groups assigned to the backend. Ordered multi-stream restore with last-write-wins does not mean complete rescale is delivered; record retention, Java Union State, and rescale orchestration remain separate work.
- StateMap snapshots use move-only RAII guards, and backend/operator close is idempotent. Snapshots are currently synchronous; asynchronous deep copy, cross-backend migration, backend-level TTL (operators such as join and TopN carry their own `StateTtlConfig`), and schema evolution are outside the current contract.

### 6 Testing

- Public contract: run `KeyedStateBackendContractTest` against both Heap and the independent byte-key backend, covering Value/List/Map/Aggregating, key lifetime and validity scopes, backend lifecycle, multi-stream restore, operator columns, and non-overlap skipping; do not substitute Heap-internal calls for public-surface verification.
- Backend facilities: `StateBackendTest`, `StateKeySerializerTest`, `KeySelectorTest`, `CheckpointFormatTest`, and `StatefulOperatorCheckpointTest` cover collisions, null/composite/global keys, schema/type conflicts, corrupt bytes, envelopes, and close idempotence.
- Operator: `GroupAggregatorTest` (in `bigo-sg/velox#86`, still open) covers SUM, multiple aggregates, AVG's multi-column accumulator, batch deduplication, constants, masks, changelog, unsupported plans, record counting, and destruction without close.
- Persistence must include a real `StatefulTask` path: warm state, snapshot, initialize a second task from checkpoint records, continue input, and assert that accumulators continue and restored entries do not emit another `+I`.
- Keep test-local retraction control-flow checks separate from production-function validation; operator-owned counts need initialization, increment/decrement, zero-count `-D`, removal/recreation, and snapshot/restore coverage.
- Multi-stream tests cover disjoint skip and overlapping apply; do not describe these local contracts as complete rescale acceptance.

## Pitfalls

| Symptom | Cause | Avoidance |
|---|---|---|
| Flink asserts key-group mismatch at parallelism greater than one | the Flink-side transformation was declared keyed | keep the transformation non-keyed |
| Backends cannot be substituted or key reads are wrong | the operator dereferences handles or accesses HeapStateKeySpace/RowContainer directly | pass `StateKeyHandle` only and read columns through `extractKeyColumn` |
| A key handle dangles or points into a reused buffer | a `StateKeyHandle` or byte view was retained beyond its producing key space's contract | retain serialized key bytes or extracted key columns across batches/scopes; never cache the handle |
| Accumulators are corrupted, crossed, or destroyed unsafely | manual wiring, sharing one Aggregate instance across states, or destroying Aggregates too early | wire once through the descriptor, use distinct function instances per descriptor, and release state/backend before Aggregates |
| State semantics are mixed or invalid | a new operator uses fixed-type legacy factories or mixes legacy and typed states | create through the `StateBackend` public creation entry and use the `KeyedStateBackend` typed API |
| Initialization fails with RocksDB unsupported | an extension contract was mistaken for an implemented RocksDB engine | only HEAP is currently available; ROCKSDB remains fail-loud |
| Global keys land on the wrong subtask or sharding drifts | the global subtask lacks key group 0, or maxParallelism changed | enforce the starting group in the common factory and pin maxParallelism for the lifetime |
| Restore fails or writes a partially restored state | states were not registered, schema/type drifted, or restore was attempted while running | register and validate the complete schema before entries; obey restore phases strictly |
| Checkpoint lifecycle nesting is wrong | the walk calls `restoreBytes` for every stream | pair begin/complete once in the outer walk and call `restore(source)` directly per stream |
| Key columns with array/map/row fail | current key codecs support only fixed-width scalars plus varchar/varbinary | use supported scalar key columns or reduce first |
| Unreferenced Heap rows survive or a scoped view expires | commit/reclaim was omitted, or a handle was used outside its producing key space's contract | run commit then reclaim at every batch end; snapshot does this automatically; retain serialized key bytes or extracted columns instead of handles across scopes |
