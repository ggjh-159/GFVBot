# MIN

Scope: Apache Flink `release-1.19.3`, local Nexmark SQL, and the checked-out GFV sources. GFV statements below are static source observations, not validated results.

## SQL contract

| Item | Contract |
| --- | --- |
| SQL name and signature | `MIN(value)`; exactly one value argument; it is an aggregate call, not a scalar `LEAST` function |
| Argument | An ordered comparable value; the 1.19.3 factory covers TINYINT, SMALLINT, INTEGER, BIGINT, FLOAT, DOUBLE, DECIMAL, BOOLEAN, CHAR/VARCHAR, DATE, TIME, TIMESTAMP and TIMESTAMP_LTZ |
| Return | Calcite uses `ARG0_NULLABLE_IF_EMPTY`: the value type is ARG0; global aggregation (`groupCount == 0`) or FILTER forces nullable, otherwise ARG0 nullability is preserved; decimal and timestamp implementations retain their type parameters |
| Nexmark types | `price` and the count alias `num` are BIGINT; `DATE_FORMAT(..., 'HH:mm')` is VARCHAR; only q17 directly calls MIN among the five requested queries |
| Qualifiers | `AggregateCall` can also carry DISTINCT and FILTER metadata; neither changes the fact that MIN returns one extreme value per group |

`MIN(DISTINCT value)` cannot change the extreme value, but it can still affect planning and state. Do not infer the executed plan from that equivalence.

## NULL and comparison semantics

- NULL inputs are ignored. A group containing only NULL values produces NULL; a global aggregate over no rows produces NULL. GROUP BY does not invent groups for an empty input.
- Without retraction, `MinAggFunction#accumulateExpressions` keeps the old accumulator for a NULL input, adopts the first non-NULL value, and otherwise uses `lessThan(input, min)`.
- With retraction, `MinWithRetractAggFunction` uses the internal value's `Comparable#compareTo`; equal values share a count entry.
- MIN returns a value, not its source row or other columns. Ties remain indistinguishable to the aggregate; selecting other bid columns requires another relational operation.
- The requested q16 MAX case compares zero-padded `HH:mm` strings. Within one day this lexicographic order matches minute-of-day order; it is not MIN/MAX over TIMESTAMP.

## Planner: AggregateCall to implementation

1. SQL validation represents MIN through Calcite `SqlStdOperatorTable.MIN`, a `SqlMinMaxAggFunction` whose kind is `SqlKind.MIN`. `AggregateCall` stores its argument indexes, type, name, DISTINCT flag and FILTER index.
2. `AggregateUtil#transformToAggregateInfoList` turns the call into `AggregateInfo`; `AggFunctionFactory#createAggFunction` dispatches `SqlMinMaxAggFunction` to `createMinAggFunction`.
3. `AggregateUtil#deriveAggCallNeedRetractions` starts from whether the input contains updates/deletes, then can clear MIN's per-call flag when metadata proves the input is `DECREASING`.
4. If that flag is false, the factory chooses a typed subclass of planner `MinAggFunction`, a `DeclarativeAggregateFunction`; if true, it chooses runtime `MinWithRetractAggFunction<T>`.
5. There is no `MinMaxAggFunction` source implementation in this tag. Calcite `SqlMinMaxAggFunction` is the shared SQL operator class, not a combined Flink runtime accumulator.

## Official runtime behavior

| Mode | Lifecycle operation | Actual implementation |
| --- | --- | --- |
| No retraction | create/reset | One buffer field `min`, initialized to NULL by `initialValuesExpressions`; the buffer has the result type |
| No retraction | accumulate | `NULL -> min`, first value `-> input`, otherwise `input < min ? input : min` |
| No retraction | retract | `retractExpressions` is empty; this mode ignores retractions and is valid only when the planner says they are unnecessary |
| No retraction | merge | Apply the same NULL rules and `mergeOperand(min) < min` comparison to partial accumulators |
| No retraction | finalize | `getValueExpression` returns `min`; there is no method literally named `finalize` |
| Retraction | accumulator | `MinWithRetractAccumulator` holds nullable `min`, `mapSize`, and `MapView<T, Long>` counts |
| Retraction | accumulate | Skip NULL; update `min` on empty state or a smaller value; increment the value count and increment `mapSize` on a zero-to-positive transition |
| Retraction | retract | Skip NULL; decrement the count; remove a zero-count entry and decrement `mapSize`; clear `min` when empty, or rescan the map when the current minimum disappears |
| Retraction | merge | Combine extrema and per-value counts, handle positive/negative/zero transitions, and rescan when a merged-away current minimum requires it |
| Retraction | reset/finalize | `resetAccumulator` clears all fields; `getValue` returns `min` only when `mapSize > 0`, otherwise NULL |

For the declarative mode, `DeclarativeAggCodeGen` inlines these expressions into a generated `AggsHandleFunction`; it is not an imperative Java `accumulate` method on `MinAggFunction`. The retracting mode is a `BuiltInAggregateFunction` invoked through imperative aggregate code generation.

## Changelog and state

- In a non-window streaming group aggregate, a new key emits INSERT; a changed result emits UPDATE_AFTER and optionally UPDATE_BEFORE. Equal old/new results may be suppressed when state TTL is disabled.
- `GroupAggFunction#processElement` calls the generated handler's `accumulate` or `retract`, then `getValue`. When the record count reaches zero it emits DELETE and clears state.
- An input being retracting does not force every call to use the map-based implementation: per-call monotonicity can make MIN retract-free. Append-only input likewise needs no such map; implementation selection is planner-driven, not chosen by the SQL spelling.
- The MIN no-retraction buffer is one value per key/window namespace. Retraction state additionally retains counts for distinct non-NULL values, so its size is not bounded by one value.
- MIN supports merge in both modes, but mergeability alone does not create local/global operators. The group two-stage rule separately requires mini-batch, a non-ONE_PHASE strategy, and unsatisfied distribution.

## Nexmark SQL coverage

All files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. These are SQL facts, not stored EXPLAIN output or proof of a selected runtime mode.

| Query | MIN role and related MAX boundary |
| --- | --- |
| `q4.sql` | No MIN call. Inner `MAX(B.price)` is grouped by auction id/category and feeds outer `AVG(Q.final)` by category; these user-written levels are not local/global optimization |
| `q5.sql` | No MIN call. `MAX(CountBids.num)` groups the second HOP/COUNT branch by window bounds and joins with `num >= maxn`; that MAX is a non-window group aggregate candidate |
| `q7.sql` | No MIN call. `MAX(price)` belongs to a 10-second event-time TUMBLE; the outer equality join can select every bid tied at that value |
| `q16.sql` | No MIN call. `MAX(DATE_FORMAT(dateTime, 'HH:mm')) AS minute` is a VARCHAR aggregate grouped by channel/day, not a TIMESTAMP aggregate or grouping key |
| `q17.sql` | `MIN(price) AS min_price` and `MAX(price) AS max_price` are grouped by auction/day alongside AVG, SUM and COUNT; the sink declares both extrema BIGINT |

Use EXPLAIN with the real DDL and configuration to distinguish group, TVF window, and actual local/global nodes.

## GFV mapping and boundaries

- `AggregateCallConverter#toCall` converts the aggregation name with `toLowerCase()`, maps argument field accesses, and uses `AggregateCall#getType` for the result. MIN therefore becomes a generic `CallTypedExpr` named `min`, with no Flink retraction-mode choice.
- `toAggregate` creates a Velox `Aggregate` with raw input types, `mask = null`, empty sorting lists, and the original DISTINCT flag. It does not translate `filterArg`; that limitation matters to q16/q17's filtered COUNT siblings, not because q17's MIN call has FILTER.
- The shadow `StreamExecGroupAggregate` computes this aggregate list but does not pass it into `GroupAggsHandlerNode`. Native `GroupAggregator` receives an explicitly incomplete `AggsHandleFunction` whose accumulator/value methods are stubs; group-aggregate result correctness is therefore not established.
- The shadow TVF `StreamExecWindowAggregate` puts calls into `AggregationNode(AggregateStep.SINGLE)`, which is relevant to the related q5 HOP COUNT and q7 MAX paths but is not a direct MIN example here. An internal event-time `localAgg` also uses SINGLE and is not planner local/global proof.
- Local Velox `MinMaxAggregateBase` implements ordinary raw/intermediate min/max processing. Its existence is neither the missing Flink `MinMaxAggFunction` nor arbitrary retract/count-map support in GFV.
- Mapping MIN does not validate q17's DATE_FORMAT, grouping, sibling aggregates or output, and the MAX-only q4/q5/q7/q16 rows are not MIN coverage. No GFV result parity is claimed here.

## Easy to confuse

- MIN is an entry in an aggregate ExecNode's `aggCalls`; there is no independent `StreamExecMin` operator.
- q4's nested MAX/AVG and q5's nested COUNT/MAX express user query stages, not automatic local/global splitting or additional MIN calls.
- `MinAggFunction` and `MinWithRetractAggFunction` have different state and retract behavior; never substitute one when describing the other.
- q5's outer MAX is non-window even though its input comes from HOP; q7's MAX is inside the TVF window aggregation; neither is a MIN call.
- MIN(value) differs from `MIN_BY(row, value)`, scalar `LEAST`, and collection `ARRAY_MIN`.

## Source index

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`, `#createAggFunction/#createMinAggFunction`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala`, `#transformToAggregateInfoList/#deriveAggCallNeedRetractions/#doAllSupportPartialMerge`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/MinAggFunction.java`, declarative lifecycle expressions and typed subclasses.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/functions/aggregate/MinWithRetractAggFunction.java`, `#createAccumulator/#accumulate/#retract/#merge/#resetAccumulator/#getValue`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` and `AggsHandlerCodeGenerator.scala`, expression inlining and generated lifecycle methods.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`, `#processElement`; `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedAggregateRule.scala`, `#matches/#onMatch`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`, `#toAggregate/#toCall/#convertAggregation`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java` and `StreamExecWindowAggregate.java`, shadow translation.
- `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h` and `repos/velox/velox/experimental/stateful/agg/GroupAggregator.cpp`; `repos/velox/velox/functions/lib/aggregates/MinMaxAggregateBase.cpp` for the distinct native layer.
- `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`: `q4.sql`, `q5.sql`, `q7.sql`, `q16.sql`, `q17.sql`; `ddl_gen.sql` and `ddl_views.sql` define the referenced field types.
