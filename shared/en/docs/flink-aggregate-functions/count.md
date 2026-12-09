# COUNT

Scope: Apache Flink `release-1.19.3`, with Calcite 1.32.0 planner metadata. See [DISTINCT and FILTER](distinct-and-filter.md) for the shared modifier machinery.

## SQL name, signatures, and parameters

`COUNT` is an aggregate function, not a scalar function or a standalone `DISTINCT`/`FILTER` operator.

```sql
COUNT(*)
COUNT(expr)
COUNT(DISTINCT expr)
COUNT(*) FILTER (WHERE predicate)
COUNT(DISTINCT expr) FILTER (WHERE predicate)
```

| Parameter | Meaning |
| --- | --- |
| `*` | Count every input row; there is no value expression to test for NULL. |
| `expr` | One input expression. `COUNT(expr)` counts only non-NULL values; exact `COUNT(DISTINCT expr)` counts distinct non-NULL values. |
| `predicate` | Optional per-call BOOLEAN condition; only TRUE admits a row. FALSE and UNKNOWN do not. |

The result type is `BIGINT`. A produced COUNT result is never NULL: an empty input, an all-NULL expression, or no FILTER match produces `0`. Flink 1.19.3's `AggFunctionFactory` accepts the empty argument list for `COUNT(*)`, one argument for other COUNT forms, and rejects more than one COUNT argument.

```sql
SELECT COUNT(*), COUNT(bidder), COUNT(DISTINCT bidder),
       COUNT(*) FILTER (WHERE price >= 100)
FROM bid;
```

## DISTINCT and FILTER position and effect

`DISTINCT` belongs immediately before the aggregate argument, inside the parentheses. `FILTER (WHERE ...)` follows the closing parenthesis. They modify one `AggregateCall`, so `COUNT(DISTINCT bidder) FILTER (WHERE price < 10000)` deduplicates only qualifying non-NULL bidder values. FILTER does not remove rows from sibling aggregates as a query-level WHERE would.

## Planner representation

| Stage | Real classes and responsibility |
| --- | --- |
| SQL and type | Calcite `SqlCountAggFunction` defines COUNT and its BIGINT result. |
| Relational call | Calcite `AggregateCall` carries `aggregation`, `argList`, `type`, `distinct`, and `filterArg`; no FILTER means `filterArg = -1`. |
| Flink logical/physical | `FlinkLogicalAggregate` retains calls; `StreamPhysicalGroupAggregateRule` creates `StreamPhysicalGroupAggregate`, which creates `StreamExecGroupAggregate`. |
| Function selection | `AggregateUtil` builds `AggregateInfoList`; `AggFunctionFactory` selects `Count1AggFunction` for empty `argList` and `CountAggFunction` otherwise. |
| Executable handler | `AggsHandlerCodeGenerator`, `DeclarativeAggCodeGen`, and, for exact DISTINCT, `DistinctAggCodeGen` generate an `AggsHandleFunction`. |

There is no separate exact `CountDistinctAggFunction` in this path. `APPROX_COUNT_DISTINCT` is a different approximate path and is outside this page.

## Official accumulate/retract/merge/finalize implementation

Both built-ins extend `DeclarativeAggregateFunction`. Their expressions are compiled into the generated handler; the classes do not implement imperative `accumulate()` methods themselves.

| Phase | `Count1AggFunction`: COUNT(*) | `CountAggFunction`: COUNT(expr), including the inner exact-DISTINCT call |
| --- | --- | --- |
| Buffer | One BIGINT `count1`, initialized to `0L`. | One BIGINT `count`, initialized to `0L`. |
| `accumulateExpressions` | `count1 + 1` for every row. | Keep `count` for NULL; otherwise `count + 1`. |
| `retractExpressions` | `count1 - 1` for every retracted row. | Keep `count` for NULL; otherwise `count - 1`. |
| `mergeExpressions` | Add `mergeOperand(count1)`. | Add `mergeOperand(count)`. |
| Finalize | `getValueExpression()` returns `count1`. | `getValueExpression()` returns `count`; all-NULL input therefore yields zero. |

For exact DISTINCT, `AggregateUtil#extractDistinctInformation` changes the inner call to non-distinct and moves its FILTER metadata into `DistinctInfo`. `DistinctAggCodeGen` maintains a `MapView` from the argument key to per-call presence bits or occurrence counts. The first qualifying occurrence invokes inner accumulation; in a retracting stream, the last retraction invokes inner retraction. Merge combines map payloads and applies zero/nonzero transitions; final output still comes from the inner COUNT buffer.

Thus two insertions of bidder 7 followed by one retraction leave `COUNT(DISTINCT bidder) = 1`; the second retraction makes it zero. A non-distinct COUNT instead follows every non-NULL insertion and retraction individually.

## Changelog and state

- `GroupAggFunction` stores accumulator rows in keyed `ValueState<RowData>` named `accState`; exact DISTINCT adds state-backed map data views.
- On input, the generated handler performs `accumulate` or `retract`, then `getValue`. A new key emits `INSERT`; a changed existing key emits `UPDATE_AFTER`, optionally preceded by `UPDATE_BEFORE`.
- When retraction removes the last input record for a key, the operator emits `DELETE`, clears accumulator state, and cleans up data views. Unchanged results may be suppressed when state TTL is disabled.
- A COUNT value of zero is not itself deletion. `RecordCounter` uses an unfiltered, non-distinct, non-approximate COUNT(*) accumulator; `AggregateUtil` inserts a hidden one when a retracting plan needs it.

## Nexmark coverage candidates

The files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`.

| File | SQL facts relevant to COUNT |
| --- | --- |
| `q15.sql` | By day: exactly 12 calls: four COUNT(*) bid calls, four bidder COUNT(DISTINCT) calls, and four auction COUNT(DISTINCT) calls; nine have FILTER. |
| `q16.sql` | By channel/day: the same 12 calls plus `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`, exactly 13 calls; nine COUNT calls have FILTER. |
| `q17.sql` | By auction/day: exactly eight calls: four COUNT(*) calls, three with FILTER, plus MIN, MAX, AVG, and SUM; no DISTINCT. |

These are SQL coverage candidates, not stored plans or correctness results. The local Nexmark harness checks bounded completion or Kafka RUNNING status for these blackhole-sink queries, not aggregate result equality. No GFV validation is claimed here.

## GFV mapping and current boundaries

- `AggregateCallConverter#toAggregate` lowercases `COUNT` to Velox `count`, maps `argList` to field accesses and raw types, converts the result type, and copies `AggregateCall.isDistinct()` into `Aggregate.distinct`. COUNT(*) consequently has an empty argument vector.
- The same constructor always supplies `mask = null`; it never reads `filterArg`. A FILTER predicate therefore is not mapped to Velox's boolean mask by this code.
- In the shadow `StreamExecGroupAggregate`, the converted aggregate list is computed but is not passed to `GroupAggsHandlerNode` or `GroupAggregationNode`. Mapping code existence is not evidence of a complete group-count pipeline.
- `aggCallNeedRetractions` is validated but not consumed by translation. `needRetraction` reaches `GroupAggsHandlerNode`, while native `GroupAggregator#processElements` always calls `accumulate`; the native `AggsHandleFunction` accumulator/value methods remain stubs.
- Velox also has its own ordinary `CountAggregate`, but neither that implementation nor a forwarded DISTINCT flag establishes Flink-compatible FILTER, DISTINCT-retraction, merge, changelog, or Nexmark behavior in GFV.

## Easy to confuse

- `COUNT(*)` counts rows; `COUNT(expr)` counts non-NULL values; `COUNT(DISTINCT expr)` counts distinct non-NULL values.
- `Count1AggFunction` means count every row, not specifically `COUNT(1)`; planner rewrites can change the visible SQL-to-call correspondence.
- A COUNT(*) with FILTER, or any call with DISTINCT, cannot serve as the hidden input-record counter used for group deletion.
- `COUNT(DISTINCT ...)` is exact here, not `APPROX_COUNT_DISTINCT`, and SQL `SELECT DISTINCT` is a relational deduplication operation rather than this call modifier.

## Source index

- `apache/flink@release-1.19.3`: [`AggregateUtil.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala), [`AggFunctionFactory.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala).
- `apache/flink@release-1.19.3`: [`Count1AggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/Count1AggFunction.java), [`CountAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/CountAggFunction.java).
- `apache/flink@release-1.19.3`: [`AggsHandlerCodeGenerator.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/AggsHandlerCodeGenerator.scala), [`DeclarativeAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala), [`DistinctAggCodeGen.scala`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DistinctAggCodeGen.scala).
- `apache/flink@release-1.19.3`: [`GroupAggFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java), [`RecordCounter.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/RecordCounter.java), [`AggsHandleFunction.java`](https://github.com/apache/flink/blob/release-1.19.3/flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/generated/AggsHandleFunction.java).
- `apache/calcite@calcite-1.32.0`: [`AggregateCall.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/rel/core/AggregateCall.java), [`SqlCountAggFunction.java`](https://github.com/apache/calcite/blob/calcite-1.32.0/core/src/main/java/org/apache/calcite/sql/fun/SqlCountAggFunction.java).
- GFV: `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`; shadow `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java`; `repos/velox/velox/experimental/stateful/agg/{AggsHandleFunction.h,GroupAggregator.cpp}` and `repos/velox/velox/functions/prestosql/aggregates/CountAggregate.cpp`.
