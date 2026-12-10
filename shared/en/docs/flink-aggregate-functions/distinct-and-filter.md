# DISTINCT and FILTER

Scope: Apache Flink `release-1.19.3` and Calcite 1.32.0. For COUNT-specific buffers and null behavior, see [COUNT](count.md).

## SQL status, placement, and parameters

`DISTINCT` and `FILTER` are modifiers of an aggregate call, not independent SQL functions. There is no standalone `DISTINCT(expr)` aggregate invocation or scalar `FILTER(predicate)` equivalent to this syntax.

```sql
aggregate(expr)
aggregate(DISTINCT expr)
aggregate(expr) FILTER (WHERE predicate)
aggregate(DISTINCT expr) FILTER (WHERE predicate)
```

| Element | Position and role |
| --- | --- |
| `aggregate` | The host aggregate, such as COUNT, SUM, MIN, MAX, or AVG; its own support rules still apply. |
| `DISTINCT` | Inside the call, before its argument list; requests one update per distinct argument key per host call. |
| `expr` | Host argument expression; its indexes become `AggregateCall.argList`. |
| `FILTER` | After the closing parenthesis; its WHERE predicate selects input for this call only. |
| `predicate` | BOOLEAN expression, usually projected to an input field; TRUE passes, while FALSE and UNKNOWN are excluded. |

Neither modifier changes the host result type. Empty-input/null output remains host-specific: COUNT produces BIGINT zero, while an aggregate such as SUM can produce NULL. DISTINCT does not define a new null policy for the host; COUNT's inner implementation still ignores NULL arguments.

```sql
SELECT COUNT(*) FILTER (WHERE price < 10000),
       COUNT(DISTINCT bidder) FILTER (WHERE price < 10000),
       SUM(price) FILTER (WHERE price < 10000)
FROM bid;
```

FILTER is per call: all three calls can coexist without filtering the input seen by unmodified sibling calls. With both modifiers, FILTER selects qualifying rows before DISTINCT visibility is updated for that call.

## AggregateCall and planner path

Calcite `AggregateCall` represents one modified call; these are fields/properties of that object, not extra function calls.

| Property | Meaning |
| --- | --- |
| `getAggregation()` | The `SqlAggFunction`, such as `SqlCountAggFunction`. |
| `getArgList()` | Input ordinals of host arguments; empty for COUNT(*). |
| `isDistinct()` | The DISTINCT marker; exact DISTINCT also requires `!isApproximate()`. |
| `filterArg` / `hasFilter()` | Input ordinal of the projected BOOLEAN predicate, or `-1`/false when absent. It is not the predicate expression itself. |
| `getType()` | The host result type, unchanged merely by adding either modifier. |

For a non-window stream, `FlinkLogicalAggregate` retains these calls. `StreamPhysicalGroupAggregateRule` creates `StreamPhysicalGroupAggregate`; it derives input/per-call retraction and changelog requirements, then creates `StreamExecGroupAggregate`. The SQL modifiers alone do not prove whether the input is retracting.

`AggregateUtil#transformToStreamAggregateInfoList` creates the implementation metadata. `AggFunctionFactory` still chooses the host function; exact DISTINCT is not implemented by inventing a separate SQL function for every host.

## Codegen, state, and runtime phases

### FILTER without DISTINCT

`AggsHandlerCodeGenerator#createFilterExpression` resolves the filter input field and checks that it is BOOLEAN; in this tag, its creation guard is `filterArg > 0`. `DeclarativeAggCodeGen` wraps only that call's generated accumulate and retract bodies in the filter condition. Other calls continue to receive the row. Merge combines already-filtered partial accumulators and does not evaluate the original row predicate again; finalization remains the host's `getValueExpression` path.

### Exact DISTINCT, with or without FILTER

1. `AggregateUtil#extractDistinctInformation` groups calls by argument ordinals into `DistinctInfo`, recording `filterArgs` and `aggIndexes`. It recreates each inner call with `distinct = false` and `filterArg = -1`; the wrapper owns filtering.
2. `DistinctAggCodeGen` creates a `MapView` keyed by the argument value or row. Calls with the same arguments can share this map while retaining separate host buffers and per-call filter state.
3. On append-only input, the map payload uses presence bits: a `long` covers at most 64 associated calls, otherwise a `long[]` is used. On retracting input, it stores occurrence counts: one `long` for one call or a `long[]` for multiple calls.
4. Accumulate updates only calls whose predicate passes. A 0-to-1/presence transition invokes that inner call's accumulate; repeated occurrences do not. Retraction uses the same predicate and invokes inner retract only on the last occurrence. Empty payloads are removed.
5. Merge combines map entries and payloads, invoking inner accumulate/retract when merged counts cross zero; append-only merging unions presence. Finalize is not map cardinality by magic: the generated value comes from each inner host, for example `CountAggFunction#getValueExpression`.

If every call sharing a distinct key has FILTER, generated code can use the OR of their predicates to avoid touching map state for a row that matches none. FILTER therefore affects branches, input width, and potentially state size; DISTINCT adds the map and transition logic. Neither modifier supplies a general-purpose retraction implementation for an otherwise incapable host.

## Changelog and state boundaries

`GroupAggFunction` keeps host accumulators in keyed `ValueState<RowData>` and distinct maps in state data views. Result changes produce `INSERT`, `UPDATE_AFTER`, optional `UPDATE_BEFORE`, and finally `DELETE` when the key has no remaining input records. FILTER changes which rows contribute, but does not itself emit a changelog row.

For group deletion, Flink uses an unfiltered, non-distinct, non-approximate COUNT(*) through `RecordCounter`, inserting a hidden counter if required. A filtered COUNT(*) reaching zero does not prove that the group is empty. State TTL, mini-batch, and local/global planning can change storage and merge timing, not the per-call modifier semantics.

## Nexmark coverage candidates

Paths below are relative to `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`.

| File | Exact SQL call facts |
| --- | --- |
| `q15.sql` | Twelve calls by day: four bid COUNT(*), four bidder COUNT(DISTINCT), and four auction COUNT(DISTINCT). Nine calls have FILTER: three in each of those three families. |
| `q16.sql` | Thirteen calls by channel/day: q15's 12 plus `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`; nine FILTER calls and eight exact-DISTINCT calls remain. |
| `q17.sql` | Eight calls by auction/day: four COUNT(*) calls, three with FILTER, plus MIN, MAX, AVG, and SUM; no DISTINCT. |

The queries use blackhole sinks. The local harness checks bounded completion or Kafka RUNNING, not modifier results or retract correctness. These SQL files are test candidates only; no EXPLAIN or GFV result verification is claimed.

## GFV mapping and current boundaries

- `AggregateCallConverter#toAggregate` copies `AggregateCall.isDistinct()` into Velox4j `Aggregate.distinct`, but always passes `mask = null` and never reads `filterArg`.
- Velox's mask is a `FieldAccessTypedExpr` for a projected BOOLEAN column; `AggregationMasks` admits only non-NULL TRUE values. Implementing FILTER therefore needs predicate projection, field-index remapping, mask construction, and accumulate/retract tests, not merely forwarding an integer.
- Forwarded `distinct` does not reproduce Flink's `DistinctInfo`, shared `MapView`, per-filter payloads, or retract transitions by itself. No equivalence is established by the presence of ordinary Velox distinct support.
- The shadow `StreamExecGroupAggregate` computes an aggregate list without attaching it to `GroupAggsHandlerNode`/`GroupAggregationNode`; `aggCallNeedRetractions` is not consumed. `needRetraction` is forwarded, but native `GroupAggregator` always calls `accumulate` and native `AggsHandleFunction` methods are stubs.
- Consequently, q15/q16 FILTER+DISTINCT and q17 FILTER are source-level coverage targets, not verified GFV capabilities. Retracting-input correctness is likewise unestablished.

## Easy to confuse

- `SELECT DISTINCT` deduplicates result rows; `aggregate(DISTINCT expr)` modifies one aggregate input.
- Query-level WHERE removes rows before the whole aggregate operator; FILTER excludes rows from one call only.
- DISTINCT and FILTER compose within one call; neither is an independent function, and FILTER does not belong inside the argument parentheses.
- FILTER is not reapplied during merge, because partial state already contains only admitted contributions.
- Exact COUNT(DISTINCT) uses `CountAggFunction` plus `DistinctAggCodeGen`; `APPROX_COUNT_DISTINCT` follows another implementation path.

## Source index

- `apache/calcite@calcite-1.32.0`: [`AggregateCall.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/rel/core/AggregateCall.java).
- `apache/flink@release-1.19.3`: [`AggregateUtil.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala), [`aggregation.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/aggregation.scala), [`AggFunctionFactory.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala).
- `apache/flink@release-1.19.3`: [`AggsHandlerCodeGenerator.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/AggsHandlerCodeGenerator.scala), [`DeclarativeAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala), [`DistinctAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DistinctAggCodeGen.scala).
- `apache/flink@release-1.19.3`: [`StreamPhysicalGroupAggregate.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupAggregate.scala), [`StreamPhysicalGroupAggregateRule.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupAggregateRule.scala), [`StreamExecGroupAggregate.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java).
- `apache/flink@release-1.19.3`: [`GroupAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java), [`RecordCounter.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/RecordCounter.java).
- GFV: `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`; `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/aggregate/Aggregate.java`; `repos/velox/velox/exec/{AggregationMasks.cpp,DistinctAggregations.cpp}`; `repos/velox/velox/experimental/stateful/agg/{AggsHandleFunction.h,GroupAggregator.cpp}`.
