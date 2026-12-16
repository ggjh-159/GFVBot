# DESIGN — <task-name>

> Fill in section by section; keep the heading of any section marked "none". This design enters implementation only after design review (pass/fail) approval and user gate 1 confirmation.
> Typography discipline (a review item; failing it returns the doc for re-layout): bullets first — one fact per bullet with a source anchor (`Class#method` plus the repo-relative path), each bullet at most two lines; no running prose paragraphs; conclusions carrying multiple rulings split into ruling lists; table cells hold facts and anchors only, never reasoning.
> Content discipline (a review item): core directions and key points only; the agent's searching, comparing, and thinking process is not design content.
> Basis discipline (a review item): every conclusion carries a one-line basis (source location, ruling date, or precedent); "already exists / zero-change" claims about the current state must be verified in source.
> Implementation-contract baseline: `docs/gfvbot/shared/stateful-operator-implementation.md` — walk its contract-matching section item by item; that document's pitfall table is the mandatory checklist for §8 risks; cite its section names verbatim (Backend contract / Choosing a state handle / Step-by-step implementation / Pitfalls).
> Not-applicable convention: write "not applicable + a one-line reason", never delete the row, never leave it blank — reuse-oriented tasks hit this heavily.

## 1. Task and inputs

| Item | Content |
|---|---|
| Target operator | `<operator-name>` (Flink semantics map to `<StreamExecXxx>`) |
| Formula | <new operator> = the `GroupAggregator` skeleton + <one line on the delta> |
| SPEC | `tasks/<task-name>/architect/SPEC.md` |
| Implementation contract | `docs/gfvbot/shared/stateful-operator-implementation.md` |
| Reference operator | `GroupAggregator` (implementation excerpts in `docs/gfvbot/shared/stateful-operator-implementation.md`) |

## 2. Current-state survey

Grade each of the three translation-chain stages honestly — half-done items (dead code / hard-coding / NYI) each evidenced with file:line; "already exists / zero-change" claims must be verified in source before writing:

| Stage | Grade (complete / half-done / missing) | Evidence (path:line) |
|---|---|---|
| Gluten shadow translation (`StatefulPlanner#transformStatefulOperators` dispatch chain and ExecNode shadow-override status) | | `gluten-flink/planner/.../stream/`, `velox/experimental/stateful/StatefulPlanner.cpp` |
| velox4j beans + C++ serde (existing node classes in `StatefulPlanNode.h`) | | `velox/experimental/stateful/` |
| C++ operators (status of `experimental/stateful`) | | |

Reuse disposition enumeration — a disposition for every facility; facilities not adopted are listed too, with reasons, so later readers do not re-survey them:

| Facility | Disposition (reuse directly / reuse with modification / build new / not adopted) | Notes (modification points or rejection reason) |
|---|---|---|
| <operator shell / KeySelector / StateKeyHandle / StateKeySpace / typed State / serializers / ...> | | |

Semantic gap: <one sentence on the gap between Flink semantics and the velox status quo>

## 3. Contract matching (walk the implementation-contract doc item by item)

### 3.1 State handle selection

| Item | Value | Basis (contract doc, state-handle selection) |
|---|---|---|
| Handle | <TypedAggregating/TypedValue/TypedList/TypedMap>State | |
| Namespace | <VoidNamespace / custom Namespace> | |
| Value shape | <opaque accumulator row / optional single value / list / map> | |
| Native Flink baseline | `<Flink operator class> uses <handle> (keyed/operator), source path:line` | selection follows native Flink; a deviation goes to §10 pending decisions |

The selection baseline is the native Flink operator's state design: an operator that uses keyed state in Flink must use keyed state here (typed API on `KeyedStateBackend`); operator state only where Flink itself uses operator state — never substituted for implementation convenience.

### 3.2 Lifecycle pattern placement

- Stateless facilities built in `initialize()`: <e.g. aggregate functions via makeAggregateInfos>
- `initializeStateBackend()` five steps placement: <each step mapped to this operator's concrete objects; step one always goes through the public `StateBackend::createKeyedStateBackend` wrapper, which dispatches to `doCreateKeyedStateBackend`>
- `addInput()`/`advance()` seven-step placement: <each step mapped to concrete actions; state the +I/-U/+U/-D triggers and the source of created>
- Iron-rule check: the Flink-side transformation stays **non-keyed**; create state through the public `StateBackend::createKeyedStateBackend` wrapper and use only the `KeyedStateBackend` typed API (no direct Heap construction, physical-key access, or fixed-type legacy factories).

### 3.3 Planning and dispatch

- Plan node: velox node class `<XxxNode>` (`StatefulPlanNode.h`) plus the velox4j mirror class plus serde registration name `<the exact same name>`
- `StateKeySpec`: key channels `<channels>` and key types `<types>`; the JSON field and C++ accessor remain `keyedStateSpec`
- Planner dispatch: essentials of the `transformXxxOperator` branch
- Gluten wiring: shadow override of `<StreamExecXxx>`, operator via `GlutenOneInputOperator`

## 4. Impacted modules and files

| Repo | File | Change |
|---|---|---|
| velox | `velox/experimental/stateful/StatefulPlanNode.h` | new node class plus the serde triple |
| velox | `velox/experimental/stateful/StatefulPlanner.cpp` | dispatch branch |
| velox | `velox/experimental/stateful/<dir>/<Operator>.h/.cpp` | new operator |
| velox | `velox/experimental/stateful/tests/<Test>.cpp` | unit tests |
| velox4j | `plan/<Node>.java` plus `stateful/StateKeySpec` | mirror class and target-branch serde-name check |
| gluten | `planner/.../StreamExec<Xxx>.java` | shadow override |

Modification boundary: this table lists only files the Scope section allows — plan translation, the new node class with serde registration, the planner dispatch branch, operator implementation files, unit tests, velox4j mirror classes, gluten shadow override. Framework code and velox native code are not modified: operator base classes, state backend and handle implementations, RowContainer, serde infrastructure, shared utilities, and velox native code outside `experimental/stateful` never appear here. The existing framework interfaces correspond one-to-one with the Flink operator API and are never deleted or reshaped — when an interface seems unusable, write "why the original interface cannot serve" into §10 and have the user rule; a missing capability likewise goes to §10 and requires explicit user authorization with a separate verification boundary.

## 5. Execution and data flow

- Placement of input -> addInput stash -> advance -> probe -> state resolution -> business logic -> changelog -> output: <per the seven-step pattern, item by item, with anchors>
- Alignment list: behavior points checked one by one — Flink behavior (file:line) + this design's handling + alignment grade (exact / equivalent / consistent / phased / trimmed); equivalence needs an equivalence argument, trimming must carry a ruling basis
- Watermark handling: <default cascade / the reason to override `processWatermark`>
- Key-handle validity and retention: <map every use to the producing StateKeySpace contract; StateKeyHandle owns nothing; a byte view is guaranteed only until that client's next probe; Heap entries pin rows by refcount within the backend-lifetime contract while probe-only rows remain reclaimable; retain serialized key bytes or extracted key columns across batches/scopes, never handles>
- Accumulator row-handle invalidation: <the same state's next rows()/row(), remove(), and backend commit/reclaim>
- Batch-boundary action: <when commit()/reclaim() run after removing retired entries>

## 6. Checkpoint semantics

- State entries and schema: <value schema per handle; Aggregating includes spillTypes and the operator-dependent layout>
- Registration and recovery constraints: <construct -> register -> beginRestore -> per-stream restore(source) -> completeRestore -> running; validate the complete schema before entry writes>
- Walk records and multi-stream handling: <VSKR magic/version, planNodeId, payload length; disjoint skip and overlapping apply>
- Scope boundary: <never describe record retention, Java Union State, complete rescale, the RocksDB engine, or cross-backend migration as delivered>

## 7. Test strategy

### 7.1 Unit-test matrix (model on `GroupAggregatorTest` and `docs/gfvbot/shared/stateful-operator-implementation.md` §6)

| Case | Input | Expected | Coverage intent |
|---|---|---|---|
| appendOnly | | | no rowKind column |
| explicit INSERT | | | rowKind validation |
| mixed kinds | | | <supported combinations; retract-function capability and validation boundary> |
| changelog assertions | | | +I/-U/+U/-D firing and suppression; no repeated +I for restored entries |
| snapshot/restore round-trip | | | equivalent continued input after recovery through a real StatefulTask |
| Multi-stream and key-group ranges | | | disjoint skip, overlapping apply, last-write-wins; do not present this as complete rescale |
| Key/schema/lifecycle negatives | | | hash collisions, cross-batch views, same-name type conflicts, unknown states, bad envelopes, close idempotence |

### 7.2 End-to-end

| Case | SQL / query | Input construction | Comparison baseline |
|---|---|---|---|
| | <nexmark qNN or hand-built SQL> | | <native Flink output / changelog-replay diff> |

## 8. Risks (checked against the contract pitfall table, one row per table entry)

| Pitfall (contract doc, pitfalls) | Applies? | Mitigation placement |
|---|---|---|
| Flink side declared keyed | | transformation non-keyed |
| Operator accesses backend-specific physical keys | | StateKeyHandle plus extractKeyColumn |
| Key handle escapes its producing scope | | retain serialized key bytes or extracted key columns across batches/scopes; never cache the handle |
| Aggregate wiring/instance/lifetime error | | descriptor wiring; distinct instances; state/backend released first |
| Legacy and typed state planes mixed | | StateBackend public creation entry plus KeyedStateBackend typed API |
| Unimplemented RocksDB path used | | HEAP only today; ROCKSDB fails loud |
| Global-key placement or maxParallelism drifts | | key-group-0 check; maxParallelism pinned |
| Schema drift / missing registration / wrong restore phase | | validate the complete schema first; strict lifecycle |
| Walk nests restoreBytes | | one outer begin/complete pair, restore(source) per stream |
| Key columns with complex types | | supported scalar columns or reduce first |
| Dead keys cross checkpoints or views cross batch boundaries | | commit/reclaim each batch and before snapshot; never retain views |

## 9. Limitations

| ID | Limitation | TODO (which capability owns the resolution) |
|---|---|---|
| L1 | <a fail-loud exclusion — an open problem, not final semantics> | <capability owner> |

Every fail-loud site in the implementation carries a TODO comment keyed to this table.

## 10. Pending decisions

<none — or per item: background (self-contained, with anchors into the Flink mechanism and this stack's status quo) + an option-comparison table (dimensions × options, the recommended column marked "recommended") + recommendation + a one-line basis>

Collect only choices that deviate from Flink's structure at the mechanism level or affect the contract's scope or acceptance wording; a mechanism choice that violates the SPEC contract is never made silently. Rulings happen item by item at user gate 1; a ruled item is annotated with date and conclusion and synced into the basis column of the §3 contract tables, and contract-level changes are written back to the SPEC with the date, recording the deviation in §11.

## 11. Deviations from the SPEC

<none / per item: what deviates + why + whether the SPEC needs updating>
