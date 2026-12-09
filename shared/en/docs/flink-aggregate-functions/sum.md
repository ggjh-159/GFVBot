# SUM

Scope: Apache Flink `release-1.19.3`. `SUM` is an aggregate call inside a group, window, or over aggregation; it is not an independent `StreamExec` operator, and there is no `StreamExecSum`.

## SQL name, parameters, and result type

Signature: `SUM([ALL | DISTINCT] numeric)`, optionally followed by `FILTER (WHERE predicate)`. `ALL` is the default; there is exactly one numeric argument.

| Input | SQL result | Sum field in the accumulator |
| --- | --- | --- |
| `TINYINT` | `TINYINT` | `TINYINT` |
| `SMALLINT` | `SMALLINT` | `SMALLINT` |
| `INTEGER` | `INTEGER` | `INTEGER` |
| `BIGINT` | `BIGINT` | `BIGINT` |
| `FLOAT` | `FLOAT` | `FLOAT` |
| `DOUBLE` | `DOUBLE` | `DOUBLE` |
| `DECIMAL(p, s)` | `DECIMAL(38, s)` | `DECIMAL(38, s)` |

- Calcite's `SqlSumAggFunction` uses `ReturnTypes.AGG_SUM`; Flink's `FlinkTypeSystem#deriveSumType` delegates to `LogicalTypeMerging#findSumAggType`.
- Non-decimal results keep the input type rather than widening every integer to `BIGINT`. SQL inference makes an ungrouped or filtered call nullable; otherwise the derived type retains the input nullability. Runtime `NULL` behavior still applies.
- The planner's `AggregateCall` carries the `SqlAggFunction`, argument indexes, `distinct`, `filterArg`, and result type. `AggregateUtil` converts these calls to `AggregateInfoList`/`AggregateInfo` entries.

## NULL and empty-input semantics

- `NULL` arguments do not change the sum. A group containing only `NULL`s, or one whose `FILTER` accepts no rows, produces `NULL`.
- Global aggregation over an empty input emits one row whose sum is `NULL`. Grouped aggregation over an empty input emits no group rows.
- An input containing zero is different from an empty input. `SUM0`/`SqlSumEmptyIsZeroAggFunction` is a separate zero-on-empty function, not the semantics of SQL `SUM`.
- With retraction, the sum variant keeps a non-`NULL` input count. When that count is zero, its value expression returns `NULL`; the surrounding group operator separately uses its input-record counter to delete an emptied key and clear state.

## Planner selection and generated runtime

1. `StreamPhysicalGroupAggregate#translateToExecNode` derives `aggCallNeedRetractions`, `generateUpdateBefore`, and `needRetraction`; the same calls can instead be hosted by local/global or window aggregation nodes.
2. `AggFunctionFactory#createAggFunction` recognizes Calcite `SqlSumAggFunction`. It selects a type-specific `SumAggFunction` subclass when the per-call retraction flag is false, or the corresponding `SumWithRetractAggFunction` subclass when it is true.
3. These are real declarative definitions, not standalone runtime operators. `DeclarativeAggCodeGen` resolves their expressions, and `AggsHandlerCodeGenerator#generateAggsHandler` generates one query-specific Java `AggsHandleFunction` containing all aggregate calls.
4. `createAccumulators`, `setAccumulators`, `getAccumulators`, `accumulate`, `retract`, `merge`, and final `getValue` are generated on that handler. `SumAggFunction.java` and `SumWithRetractAggFunction.java` supply the actual expressions; do not replace them with a hypothetical imperative implementation.

| Phase | `SumAggFunction` without retraction | `SumWithRetractAggFunction` |
| --- | --- | --- |
| Initial state | One nullable `sum` field initialized to `NULL` | Nullable `sum = NULL`, plus non-null `BIGINT count = 0` |
| Accumulate | Ignore a `NULL` argument; initialize `sum` from the first value or add the argument | Same sum update, and increment `count` only for a non-`NULL` argument |
| Retract | `retractExpressions` throws `TableException`; this variant does not support retraction | Ignore a `NULL` argument; otherwise subtract it and decrement `count` |
| Merge | Null-aware addition of the other partial `sum` | Null-aware sum addition and addition of both counts |
| Finalize | Generated `getValue` returns `sum` | Generated `getValue` returns `NULL` when `count = 0`, otherwise `sum` |

`FILTER` is generated around accumulate and retract updates by `DeclarativeAggCodeGen`. `DISTINCT` is handled through `DistinctAggCodeGen` and distinct state before the sum update; it is not implemented by merely adding a boolean to the arithmetic.

## Overflow, precision, changelog, and state

- Integral accumulation generates Java primitive `+`/`-` through `ScalarOperatorGens`; it does not widen to an arbitrary-precision value. In particular, a `BIGINT` sum can overflow `BIGINT` before output.
- Decimal accumulation uses aggregate-specific `aggDecimalPlus`/`aggDecimalMinus` so normal scalar precision rules do not replace `DECIMAL(38, s)`. The fixed precision can overflow; no unbounded fallback is provided.
- `FLOAT`/`DOUBLE` accumulation is approximate and merge/order dependent; do not require bit-identical results across arbitrary partial-aggregation orders.
- In unbounded group aggregation, the accumulator row is stored per key in `GroupAggFunction`'s `ValueState<RowData>` and included in state-backend checkpoints. Mini-batch changes buffering, not the aggregate expressions.
- A new key emits `INSERT`; a changed result emits `UPDATE_AFTER`, with optional `UPDATE_BEFORE`. Retraction of the last input record emits `DELETE` and clears state. These are operator behaviors, not rows emitted by `SumAggFunction` itself.
- Local/global aggregation calls generated `merge`; using merge does not make SQL `SUM` a separate ExecNode.

## Nexmark q17

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q17.sql` groups bids by `auction` and `DATE_FORMAT(dateTime, 'yyyy-MM-dd')`. It contains exactly eight calls: `COUNT(*)`, three filtered `COUNT(*)` calls, `MIN(price)`, `MAX(price)`, `AVG(price)`, and `SUM(price)`.

`ddl_gen.sql` and `ddl_kafka.sql` define `bid.price BIGINT`; the `bid` view preserves that type. Therefore native Flink infers `SUM(price)` as `BIGINT`, matching q17's `sum_price BIGINT` sink field. The day expression is an ordinary grouping key, not a window. The SQL is not a saved physical plan, so it does not by itself prove local/global placement or a retraction variant.

## GFV mapping and local-source limits

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java` lowercases `SUM` to `sum` and uses the Calcite result type for the `CallTypedExpr`; q17 therefore maps to `BIGINT` at this conversion point.
- `repos/velox4j/src/main/cpp/main/velox4j/init/Init.cc` makes `initForFlink` call `initForSpark`, then `functions::flinksql::registerFunctions`. Spark aggregate registration overwrites the Presto baseline. Local `repos/velox/velox/functions/flinksql/Register.cpp` registers only `regexp_extract`; it contains no Flink-specific `sum` override.
- The locally registered Spark `sum` signature maps all integer inputs to `BIGINT` state/result. That matches q17's `BIGINT` case, but differs from Flink for `TINYINT`, `SMALLINT`, and `INTEGER`; a matching q17 type is not general semantic parity.
- In GFV's shadow `StreamExecGroupAggregate`, the converted `aggregates` list is not passed to `GroupAggsHandlerNode`. Native `StatefulPlanner` instead constructs `GroupAggregator` with an incomplete `AggsHandleFunction`, whose accumulator and value methods are stubs. This proves a mapping path, not successful q17 execution.
- `AggregateCallConverter` sets the Velox aggregate mask to `null` and does not translate `filterArg`; consequently the three filtered counts mean that full-q17 parity cannot be claimed. No local run evidence is asserted here.

## Easy to confuse

- SQL `SUM` returns `NULL` on empty input; internal `SUM0` returns zero. The non-retract `SUM` definition does not support retract, while the planner-selected `SUM_RETRACT` definition does.
- `AggregateCall`, `AggregateInfo`, `DeclarativeAggregateFunction`, generated `AggsHandleFunction`, and `GroupAggFunction` are different layers.
- A same-named Velox/Spark aggregate registration is not proof of Flink type, retraction, overflow, or changelog equivalence.

## Source index

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`, `createAggFunction` and `createSumAggFunction`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/SumAggFunction.java`, all expression methods.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/SumWithRetractAggFunction.java`, all expression methods.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-common/src/main/java/org/apache/flink/table/types/logical/utils/LogicalTypeMerging.java`, `findSumAggType`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` and `AggsHandlerCodeGenerator.scala`, expression-to-handler generation.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`, `open` and `processElement`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/test/resources/org/apache/flink/table/planner/plan/stream/sql/agg/AggregateTest.xml`, `testSum` and `testSumWithRetract`.
- GFV evidence: q17 and its DDLs above; `repos/velox/velox/functions/sparksql/aggregates/SumAggregate.cpp`, `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h`, and `repos/velox/velox/experimental/stateful/agg/GroupAggregator.cpp`.
