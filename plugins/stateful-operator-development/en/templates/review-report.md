# Review report — <task-name>

> The verdict is only **pass** or **fail**, nothing in between. Copy this template for the SPEC review (SPEC_REVIEW), design review (DESIGN_REVIEW), code review (CODE_REVIEW), and final acceptance (REVIEW_GATE), deleting the irrelevant sections each time.
> A fail must carry directly executable revision opinions, each tagged with its attribution (design/implementation/test/docs) — the orchestrator routes rework by attribution. Constructive findings attached to a pass go into the issue list at advisory level, non-blocking.

## Review info

| Item | Content |
|---|---|
| Review type | <SPEC review/design review/code review/final acceptance> |
| Review target | `<path of the file under review>` |
| Round | <1 on first review, incrementing on re-audit; the report refreshes in place to the latest round> |
| Date | <YYYY-MM-DD> |
| Reference | `<SPEC/DESIGN/IMPLEMENTATION/VERIFY path>` |

## Verdict

**Review verdict: pass / fail**

(Any single required-level issue means fail.)

---

## A. SPEC review (fill in for the SPEC review)

| Audit item | Ruling | Basis |
|---|---|---|
| Specification complete (every template section present) | | |
| Scope holds one operator variant; sibling variants are out of scope and marked as follow-up tasks | | |
| Feasibility conclusion evidenced (checked item by item against the implementation-contract doc) | | |
| Acceptance criteria verifiable | | |
| Verification plan covers the acceptance criteria | | |

## B. Design review (fill in for the design review)

| Audit item | Ruling | Basis |
|---|---|---|
| Within SPEC scope; out-of-scope items written back to SPEC | | |
| Contract matching complete (typed handle selection / five initializeStateBackend steps / seven addInput-advance steps / iron rules, DESIGN §3) | | |
| State selection consistent with native Flink (handle type and keyed/operator attribute backed by Flink source evidence, DESIGN §3.1) | | |
| Modification boundary respected: no framework-core files in the impacted-files table unless the SPEC explicitly authorizes them (DESIGN §4) | | |
| Impacted layers complete (velox node/operator/tests, velox4j mirror, gluten override) | | |
| Cites concrete paths/class names/commands, no generic description | | |
| Typography discipline met (bullets, one fact per bullet + anchors, no prose) | | |
| Basis discipline met (a one-line basis per conclusion; "already exists / zero-change" claims verified) | | |
| Current-state survey honestly graded (half-done/missing items evidenced with file:line, DESIGN §2) | | |
| Reuse dispositions complete (including "not adopted + reason", DESIGN §2) | | |
| Alignment list covers every behavior point; alignment-grade wording holds up (trimming carries a ruling basis, DESIGN §5) | | |
| Risks checked against the contract pitfall table row by row, matching row count (DESIGN §8) | | |
| Limitations numbered with TODOs; every limitation is an open problem, not final semantics (DESIGN §9) | | |
| Pending decisions well-formed: self-contained background + comparison table + recommendation + a one-line basis (DESIGN §10) | | |
| Test strategy holds (new state layouts require real-task restore plus multi-stream and disjoint/overlap coverage; undelivered complete rescale must not be claimed as accepted; pure reuse may cite existing suites; e2e has a baseline) | | |

## C. Code review (fill in for the code review)

### C1. Scope compliance (mandatory)

| Audit item | Ruling | Basis |
|---|---|---|
| flink-velox-format skill check passed (one row per touched repo, log path cited; any violation is a fail) | | |
| Diff entirely inside the SPEC and design impact lists (out of scope = required level) | | |
| Diff touches no framework-core files (operator base classes / state backend and handle implementations / RowContainer / serde infrastructure / shared utilities) — touching one is required level unless the SPEC explicitly authorizes it | | |

### C2. Contract conformance

| Audit item | Ruling | Basis |
|---|---|---|
| transformation stays non-keyed | | |
| StateBackend public creation entry plus KeyedStateBackend typed API (no Heap physical access or legacy-plane calls) | | |
| State goes only through the designed keyed typed API; no operator state substituted (substitution = required level) | | |
| Lifecycle discipline (descriptor wiring and function lifetime / StateKeyHandle validity scopes and bytes-or-columns-only cross-scope retention / idempotent close and destruction / commit+reclaim / restore phases / fail loud) | | |

### C3. Unit-test coverage (mandatory; missing = required level)

| Audit item | Ruling | Basis |
|---|---|---|
| Every new or modified production file has unit tests, normal path + boundary conditions | | |
| Matches the design §7.1 matrix | | |

### C4. Documentation sync (mandatory)

| Audit item | Ruling | Basis |
|---|---|---|
| IMPLEMENTATION.md's changes/deviations/test results match the code item by item (a snapshot frozen before rework = required level) | | |

## D. Final acceptance (fill in for final acceptance)

| Audit item | Ruling | Basis |
|---|---|---|
| Each SPEC acceptance criterion met per VERIFY.md | | |
| The PR.md description says why (problem, approach rationale, alternatives weighed), not just what changed | | |
| Coverage claims match what actually ran | | |
| No regressions | | |
| Residual risks listed and acceptable | | |

## Prior-round disposition (fill in on re-audit; delete on first review)

A re-audit first checks the prior round's disposition, then re-audits in full:

| Prior ID | Disposition | Notes |
|---|---|---|
| <ID> | <resolved/carried over> | <deferral reason / evidence checked> |

## Issue list

| ID | Severity | Attribution | Location | Description | Revision opinion (required on fail, directly executable) |
|---|---|---|---|---|---|
| 1 | <required/advisory> | <design/implementation/test/docs> | | | |

Severity: required = logic error / contract iron-rule violation / missing coverage / doc-code contradiction, an immediate fail; advisory = improvement, non-blocking. Attribution = rework routing: design returns to the architect (SPEC/DESIGN), implementation to the developer, tests to the verifier's artifacts, docs to the owning agent.
