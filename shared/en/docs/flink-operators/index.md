# Flink streaming operator reference

This directory is organized by **Flink physical ExecNode**: one `StreamExec` class per page, covering SQL semantics, key parameters, the official runtime implementation, Nexmark examples, and the current GFV mapping boundary.

## Reading conventions

- Official Flink behavior follows the `apache/flink` `release-1.19.3` tag. The local GFV `gluten-flink/pom.xml` currently declares 1.19.2, so GFV sections are not compatibility proof for 1.19.3.
- SQL proves query semantics, not the optimized physical node. Without an attached EXPLAIN, a query is only a semantic example or physical candidate for an operator.
- Standard Flink capabilities and current GFV capabilities are stated separately. A shadow class, plan node, or test class does not prove changelog, checkpoint, or end-to-end correctness.
- Source references use repository-relative paths and `Class#method`, not fragile fixed line numbers. Official Flink paths are relative to `apache/flink`; GFV and Nexmark paths are rooted at the target workspace's `repos/` directory.
- See the [Nexmark query matrix](../nexmark-queries.md) for query-oriented verification intent; this page provides the reverse Operator -> Query index.

## Source, Sink, and Calc

| Page | Purpose | Main Nexmark examples |
|---|---|---|
| [StreamExecTableSourceScan](source-sink/stream-exec-table-source-scan.md) | Read table sources, schemas, time attributes, and source abilities | The 21 local numbered streaming queries; watermark pushdown depends on the source and plan |
| [StreamExecSink](source-sink/stream-exec-sink.md) | Write results through sink providers, upsert materialization, and commit paths | The same streaming queries; q10 is the filesystem exception, while q10_orc is a batch-only special case outside this page's streaming coverage |
| [StreamExecCalc](calc/stream-exec-calc.md) | Streaming projection, filtering, and expression evaluation | q0/q1/q2/q10/q14/q21/q22 plus auxiliary Calcs elsewhere |

## Aggregation

| Page | Purpose | Main Nexmark examples |
|---|---|---|
| [StreamExecGroupAggregate](aggregate/stream-exec-group-aggregate.md) | Non-window grouped and global aggregation | q4/q5/q15/q16/q17; q17 groups by auction/day with 8 calls |
| [StreamExecWindowAggregate](aggregate/stream-exec-window-aggregate.md) | TVF window aggregation | q5 HOP, q7/q8 TUMBLE, q12 processing-time TUMBLE |
| [StreamExecGroupWindowAggregate](aggregate/stream-exec-group-window-aggregate.md) | Legacy group-window aggregation | q11 legacy SESSION; distinct from the TVF path |
| [StreamExecLocalWindowAggregate](aggregate/stream-exec-local-window-aggregate.md) | Local window pre-aggregation | P1 variant; requires plan or configuration evidence |
| [StreamExecGlobalWindowAggregate](aggregate/stream-exec-global-window-aggregate.md) | Global window-result merging | Read with the Local page; q12 is not this optimization case |

For function-level parameters and implementations of COUNT, SUM, AVG, MIN, MAX, and DISTINCT/FILTER, see the [Flink aggregate function reference](../flink-aggregate-functions/index.md).

Two user-written aggregation levels are not the same as optimizer local/global rewriting. TUMBLE/HOP/SESSION are window shapes; a separate page is justified by a distinct physical class, not by the shape alone.

## Join

| Page | Purpose | Main Nexmark examples |
|---|---|---|
| [StreamExecJoin](join/stream-exec-join.md) | Regular two-stream join with incremental dual-side state | q3/q4/q9/q20; q5/q7/q23 are classification exercises |
| [StreamExecWindowJoin](join/stream-exec-window-join.md) | Join streams with compatible window attachments | q8 is the preferred semantic example; the physical node still needs EXPLAIN |
| [StreamExecLookupJoin](join/stream-exec-lookup-join.md) | Processing-time dimension-table lookup | q13; local SQL and EXPLAIN are absent, so evidence is limited |

`BETWEEN`, timestamp columns, or window functions alone do not prove IntervalJoin, TemporalJoin, or WindowJoin. Joins after window aggregation in q5/q7 are important counterexamples.

## Rank and deduplication

| Page | Purpose | Main Nexmark examples |
|---|---|---|
| [StreamExecRank](rank/stream-exec-rank.md) | Streaming ROW_NUMBER and TopN | q9 Top-1 with compound sort keys; q19 Top-10 with rank output |
| [StreamExecDeduplicate](rank/stream-exec-deduplicate.md) | Keep the first or last row per key | q18 rowtime keep-last; optimization decides Rank versus Deduplicate |

`rank <= 1` alone is insufficient for Deduplicate. q9's compound-sort Top-1 and q18's single-rowtime latest-row semantics must remain distinct.

## Runtime support nodes

| Page | Purpose | Use in Nexmark |
|---|---|---|
| [StreamExecWatermarkAssigner](runtime-support/stream-exec-watermark-assigner.md) | Generate and propagate watermarks and handle idle inputs | Cross-cutting event-time support; pushdown and placement depend on DDL and the plan |
| [StreamExecExchange](runtime-support/stream-exec-exchange.md) | Repartition for distribution requirements without changing relational semantics | Keyed aggregation, join, and rank; count and placement depend on plan and parallelism |

## Structure of every page

1. **Name and hierarchy**: SQL/RelNode/ExecNode/Transformation/runtime classes, distinguishing equal names at different layers.
2. **Parameters and configuration**: fields, required/default values, relevant `table.exec.*`/`table.optimizer.*` options, and source evidence.
3. **Purpose and changelog**: input/output, RowKind, state semantics, and applicability boundaries.
4. **Flink implementation**: physical rules, translate entry, runtime state, timers/watermarks, checkpoints, and merge/cleanup.
5. **Nexmark examples**: SQL facts, items still requiring EXPLAIN, and common misclassifications.
6. **GFV mapping and boundaries**: shadow planner, velox4j/Velox mapping, and currently unverified capabilities.
7. **Confusions and source key**: differences from neighboring operators and `Class#method` anchors for further reading.

## Operators excluded from the first batch

- `StreamExecOverAggregate`: only the non-runnable q6 is relevant, so it is not an initial Nexmark proof case.
- `StreamExecIntervalJoin` and event-time `StreamExecTemporalJoin`: current time predicates and the q13 summary do not prove these nodes.
- `StreamExecExpand`: COUNT DISTINCT/FILTER does not imply Expand.
- `StreamExecSort` and `StreamExecLimit`: q9/q18/q19 belong primarily to Rank/Deduplicate.
- A dedicated MultiWayJoin: q23 provides no evidence for such a physical node.
- Union, Correlate/Unnest, MatchRecognize/CEP, and BatchExec: outside the current Nexmark SQL coverage.

New pages follow the same rule: **create a page for a distinct physical class, keep variants within their owning class, and mark capabilities unknown when source or plan evidence is absent rather than presenting them as supported.**
