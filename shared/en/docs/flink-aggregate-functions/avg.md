# AVG

Scope: Apache Flink `release-1.19.3`. `AVG` is an aggregate call hosted by group, window, or over aggregation; it is not an independent `StreamExec` operator, and there is no `StreamExecAvg`.

## SQL name, parameters, result type, and accumulators

Signature: `AVG([ALL | DISTINCT] numeric)`, optionally followed by `FILTER (WHERE predicate)`. `ALL` is the default; exactly one numeric argument is accepted.

| Input | Flink SQL result | `sum` accumulator type | `count` accumulator type |
| --- | --- | --- | --- |
| `TINYINT` | `TINYINT` | `BIGINT` | `BIGINT` |
| `SMALLINT` | `SMALLINT` | `BIGINT` | `BIGINT` |
| `INTEGER` | `INTEGER` | `BIGINT` | `BIGINT` |
| `BIGINT` | `BIGINT` | `BIGINT` | `BIGINT` |
| `FLOAT` | `FLOAT` | `DOUBLE` | `BIGINT` |
| `DOUBLE` | `DOUBLE` | `DOUBLE` | `BIGINT` |
| `DECIMAL(p, s)` | `DECIMAL(38, max(6, s))` | `DECIMAL(38, s)` | `BIGINT` |

- Calcite's `SqlAvgAggFunction` uses `ReturnTypes.AVG_AGG_FUNCTION`; Flink's `FlinkTypeSystem#deriveAvgAggType` delegates to `LogicalTypeMerging#findAvgAggType`.
- Flink does not generally return `DOUBLE`: integral inputs retain their integral result types, and `FLOAT` returns `FLOAT`. Decimal precision/scale comes from decimal division inference, not from the input type unchanged.
- SQL inference makes an ungrouped or filtered call nullable; otherwise the derived type retains input nullability. Independently, runtime finalization returns `NULL` when no non-`NULL` value was counted.
- The planner's `AggregateCall` records the `SqlAggFunction`, argument indexes, `distinct`, `filterArg`, and result type. `AggregateUtil` turns it into an `AggregateInfo`, including the two external accumulator fields and the result type.

## NULL, empty input, and DISTINCT/FILTER

- Accumulate and retract ignore a `NULL` argument for both sum and count. The denominator is the number of non-`NULL` values, not the number of input rows.
- All-`NULL` input, a filter accepting no rows, and empty global input produce `NULL`. Grouped aggregation over completely empty input produces no groups.
- Global empty aggregation still has one result row. A group whose last input is retracted is removed by the surrounding operator with `DELETE`; it is not retained as a permanent `NULL`-valued group.
- `FILTER` gates generated accumulate/retract code. `DISTINCT` is implemented by `DistinctAggCodeGen` and distinct state before the underlying average update, so `AVG(DISTINCT x)` is not equivalent to `AVG(x)`.

## Planner and actual runtime implementation

1. `AggFunctionFactory#createAggFunction` matches Calcite `SqlAvgAggFunction` with kind `AVG` and selects `AvgAggFunction.ByteAvgAggFunction`, `ShortAvgAggFunction`, `IntAvgAggFunction`, `LongAvgAggFunction`, `FloatAvgAggFunction`, `DoubleAvgAggFunction`, or `DecimalAvgAggFunction` from the argument type.
2. Unlike SUM, AVG has one declarative family whose `retractExpressions` are defined for every supported type; no separate `AvgWithRetractAggFunction` is needed.
3. `StreamPhysicalGroupAggregate#translateToExecNode` derives per-call and input retraction requirements. `AggregateUtil` creates the function metadata, and `AggFunctionFactory` supplies the declarative function.
4. `DeclarativeAggCodeGen` resolves the function's expressions against input and accumulator fields. `AggsHandlerCodeGenerator#generateAggsHandler` emits a query-specific Java `AggsHandleFunction`; `getValue`, not a method literally named `finalize`, produces the final value.
5. `GroupAggFunction`, mini-batch, local/global, and window runtimes invoke the generated handler. The real source is therefore `AvgAggFunction` expressions plus this generation path, not a hypothetical hand-written `AvgAggFunction#accumulate` method.

| Phase | Actual `AvgAggFunction` behavior |
| --- | --- |
| Initial state | `sum = 0` in `getSumType()` and `count = 0` as `BIGINT`; floating and decimal subclasses supply matching zero literals |
| Accumulate | For non-`NULL` input, `sum = sum + input` and `count = count + 1`; otherwise retain both fields |
| Retract | For non-`NULL` input, `sum = sum - input` and `count = count - 1`; otherwise retain both fields |
| Merge | Add the other partial `sum` and `count` to the current fields; zero/empty partials contribute zero |
| Finalize | If `count = 0`, return `NULL`; otherwise generate `CAST(sum / count AS getResultType())` |

For integral inputs, the public result is the integral type after that division and cast, so a fractional mathematical mean is not represented as `DOUBLE`. For decimal input, aggregate-specific decimal addition/subtraction preserves the AVG sum type instead of applying ordinary scalar plus/minus inference.

## Overflow, precision, changelog, and state

- Integral sum updates use generated Java primitive arithmetic. The `BIGINT` sum can overflow before division even though each input is a valid `BIGINT`; AVG has no arbitrary-precision sum fallback.
- `FLOAT`/`DOUBLE` sums and divisions are approximate and sensitive to accumulation/merge order. NaN and infinities follow the generated floating-point arithmetic rather than decimal semantics.
- Decimal AVG has a fixed `DECIMAL(38, s)` sum and `DECIMAL(38, max(6, s))` result. Division rounds to the target scale; values exceeding the fixed precision are not silently promoted to unbounded decimal.
- In unbounded group aggregation, `(sum, count)` is part of the per-key accumulator `RowData` in `GroupAggFunction`'s `ValueState`, checkpointed by the state backend. DISTINCT adds separate state; mini-batch does not change these expressions.
- Result changes are emitted by the hosting operator as `INSERT`, `UPDATE_AFTER`, optional `UPDATE_BEFORE`, or `DELETE` when the key empties. The AVG expression itself does not emit a changelog.
- Merge support enables local/global partial aggregation; the aggregate call remains inside those physical nodes.

## Nexmark q17: BIGINT is not DOUBLE

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q17.sql` groups by `auction` and day. Its exactly eight calls are `COUNT(*)`, three `COUNT(*) FILTER (...)`, `MIN(price)`, `MAX(price)`, `AVG(price)`, and `SUM(price)`.

The source DDLs `ddl_gen.sql` and `ddl_kafka.sql` define `bid.price BIGINT`, and `ddl_views.sql` preserves it. Native Flink therefore selects `LongAvgAggFunction`: result and sum are `BIGINT`, count is `BIGINT`, and finalization divides then casts to `BIGINT`. This matches the declared `avg_price BIGINT` sink field; it must not be documented as a double-precision average. No stored q17 EXPLAIN is being assumed here.

## GFV mapping and source-bounded differences

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java` maps `AVG` to lowercase `avg` but hardcodes `new DoubleType()` for the `CallTypedExpr`. That explicitly differs from q17's Flink `BIGINT` call result, even though q17's sink is also `BIGINT`.
- Local `repos/velox/velox/functions/flinksql/Register.cpp` registers only `regexp_extract`; there is no local flinksql AVG implementation to credit. `repos/velox4j/src/main/cpp/main/velox4j/init/Init.cc` calls `initForSpark` first and flinksql scalar registration second.
- The Spark aggregate baseline registered by `initForSpark` declares integer AVG as `DOUBLE` with `row(double,bigint)` intermediate state. `repos/velox/velox/functions/sparksql/aggregates/AverageAggregate.cpp` implements BIGINT input with a double sum and a BIGINT count and returns `NULL` when count is zero. The shared sum/count and empty-NULL ideas are similar; q17's result type and sum precision are not.
- The converted aggregate list in GFV's shadow `StreamExecGroupAggregate` is not passed into `GroupAggsHandlerNode`. Native `StatefulPlanner` constructs `GroupAggregator` with an incomplete `AggsHandleFunction`; its create/get accumulator and value methods are stubs, and `GroupAggregator` only calls accumulate. No q17 runtime parity is demonstrated by this code.
- `AggregateCallConverter` does not turn `filterArg` into the Velox mask, so q17's three filtered counts are an additional full-query limitation. These are static local-source findings, not claims of a completed or executed GFV verification.

## Easy to confuse

- Flink AVG's result depends on input type; `AVG(BIGINT)` is `BIGINT`, while the local Spark/Velox baseline uses `DOUBLE`.
- AVG supports retraction through its declarative expressions, but generated-handler invocation and output row kinds belong to the hosting aggregate operator.
- `SUM / COUNT` outside the aggregate implementation is not automatically type- or precision-equivalent to `AVG`, especially for integral and decimal inputs.
- The abstract `AvgAggFunction` and its nested type-specific classes are real, but their methods return expressions; the executable handler is code generated per query.

## Source index

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/AvgAggFunction.java`, all initial/update/merge/final expressions and type-specific subclasses.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`, `createAggFunction` and `createAvgAggFunction`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-common/src/main/java/org/apache/flink/table/types/logical/utils/LogicalTypeMerging.java`, `findAvgAggType`, `findSumAggType`, and decimal division inference.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/calcite/FlinkTypeSystem.java`, `deriveAvgAggType`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` and `AggsHandlerCodeGenerator.scala`, generated accumulate/retract/merge/getValue path.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`, state and changelog invocation.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/test/resources/org/apache/flink/table/planner/plan/stream/sql/agg/AggregateTest.xml`, `testAvgOnDifferentTypes` and `testAvgWithRetract`.
- GFV evidence: q17 and its DDLs above; `repos/velox/velox/functions/sparksql/aggregates/AverageAggregate.cpp`, `repos/velox/velox/functions/lib/aggregates/AverageAggregateBase.h`, and `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h`.
