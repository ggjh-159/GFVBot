# IMPLEMENTATION — <task-name>

> Implementation record. Refreshed in place after every rework round; before handoff all unit tests pass and code review is approved.
> Checklist items that do not apply are written as "not applicable + a one-line reason", never deleted.

## 1. Change list

File by file, matching `DESIGN.md` §4 one to one:

| Repo | File | Change | Design entry |
|---|---|---|---|
| velox | `velox/experimental/stateful/StatefulPlanNode.h` | node class plus the serde triple | §3.3 |
| velox | `velox/experimental/stateful/StatefulPlanner.cpp` | dispatch branch | §3.3 |
| velox | `velox/experimental/stateful/<dir>/<Operator>.h/.cpp` | new operator | §3.2 |
| velox | `velox/experimental/stateful/tests/<Test>.cpp` | unit tests | §7.1 |
| velox4j | `plan/<Node>.java` | mirror class | §3.3 |
| gluten | `planner/.../StreamExec<Xxx>.java` | shadow override | §3.3 |

Changes beyond the design impact list: <none / itemized justification (a critical finding for code review)>

## 2. Build and deployment

| Step | Command entry | Result | Log |
|---|---|---|---|
| Compile (never skip the C++ build) | flink-velox-build skill | <success/fail> | `tmp/<task-name>/logs/cmd-outputs/` |
| Deploy and cluster restart | same | <success/fail> | |

## 3. Unit tests

| Case group | Count | Pass | Fail |
|---|---|---|---|
| appendOnly/INSERT/mixed kinds | | | |
| Changelog and created/restored semantics | | | |
| Snapshot/restore through a real StatefulTask | | | |
| Multi-stream, disjoint skip, and overlapping apply | | | |
| Key/schema/lifecycle negatives and close idempotence | | | |

Mapping to the design §7.1 matrix: <matched item by item / missing X, and why>

Failed-case handling: <none / per case: cause, fix or deferral reason>

## 4. Lightweight e2e self-check

| Case | Input | Output | Verification | Result |
|---|---|---|---|---|
| smoke SQL | | | <script/manual check> | |

## 5. Contract self-check (against the implementation-contract doc)

- [ ] Flink-side transformation stays non-keyed
- [ ] Create through the public `StateBackend::createKeyedStateBackend` wrapper (which dispatches to the `doCreateKeyedStateBackend` virtual) and use only the `KeyedStateBackend` typed API (no direct Heap construction or physical-key access)
- [ ] `StateKeyHandle` is treated as non-owning: byte views stay within the client's next-probe guarantee; Heap handles remain only in KeySelector current-batch keys, ProbeResult.distinctKeys, or entry-refcount-pinned StateMap Entries, with the first two bounded by the next probe or reclaim and Entry handles bounded by reclaim after removal and backend lifetime; other cross-batch/scope data uses serialized key bytes or extracted key columns rather than handles
- [ ] Aggregating wiring, distinct Aggregate instances, and operator-column declarations go through the descriptor (write "not applicable + reason" for non-Aggregating states)
- [ ] Unsupported rowKinds/aggregate capabilities fail loud; accumulate/retract paths and record-count semantics match the design
- [ ] After removing retired entries, each batch calls `commit()` then `reclaim()`; no view crosses that boundary
- [ ] close() and destruction each invoke idempotent `releaseKeyedState()`: State -> selector -> backend close/reset while Aggregates remain alive; only close() subsequently calls base close
- [ ] Checkpoint registration precedes beginRestore -> per-stream restore(source) -> completeRestore; the walk never nests restoreBytes
- [ ] Plan constraints pinned as CHECKs (output schema, unsupported semantics)

## 6. General self-check

- [ ] Code matches the design, no out-of-scope changes
- [ ] The diff touches no framework-core files (operator base classes, state backend and handle implementations, RowContainer, serde infrastructure, shared utilities)
- [ ] State goes only through the designed keyed typed API; no operator state substituted for keyed state
- [ ] No security issues (null dereference / out-of-bounds / injected concatenation, etc.)
- [ ] Unit tests complete and all passing, each runnable standalone
- [ ] flink-velox-format skill check passed (log: `tmp/<task-name>/logs/cmd-outputs/<file>`)
- [ ] No obviously simpler or more efficient alternative

## 7. Deviations from the design

<none / per item: what deviates + why + whether DESIGN.md was updated or a SPEC change is needed>
