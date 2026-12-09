# MAX

Scope: Apache Flink `release-1.19.3`, local Nexmark SQL, and the checked-out GFV sources. GFV statements below are static source observations, not validated results.

## SQL contract

| Item | Contract |
| --- | --- |
| SQL name and signature | `MAX(value)`; exactly one value argument; it is an aggregate call, not a scalar `GREATEST` function |
| Argument | An ordered comparable value; the 1.19.3 factory covers TINYINT, SMALLINT, INTEGER, BIGINT, FLOAT, DOUBLE, DECIMAL, BOOLEAN, CHAR/VARCHAR, DATE, TIME, TIMESTAMP and TIMESTAMP_LTZ |
| Return | Calcite uses `ARG0_NULLABLE_IF_EMPTY`: the value type is ARG0; global aggregation (`groupCount == 0`) or FILTER forces nullable, otherwise ARG0 nullability is preserved; decimal and timestamp implementations retain their type parameters |
| Nexmark types | `price` and the count alias `num` are BIGINT; `DATE_FORMAT(..., 'HH:mm')` is VARCHAR |
| Qualifiers | `AggregateCall` can also carry DISTINCT and FILTER metadata; neither changes the fact that MAX returns one extreme value per group |

`MAX(DISTINCT value)` cannot change the extreme value, but it can still affect planning and state. Do not infer the executed plan from that equivalence.

## NULL and comparison semantics

- NULL inputs are ignored. A group containing only NULL values produces NULL; a global aggregate over no rows produces NULL. GROUP BY does not invent groups for an empty input.
- Without retraction, `MaxAggFunction#accumulateExpressions` keeps the old accumulator for a NULL input, adopts the first non-NULL value, and otherwise uses `greaterThan(input, max)`.
- With retraction, `MaxWithRetractAggFunction` uses the internal value's `Comparable#compareTo`; equal values share a count entry.
- MAX returns a value, not its source row or other columns. Ties remain indistinguishable to the aggregate; q7's later equality join can return every tied bid.
- q16 compares zero-padded `HH:mm` strings. Within one day this lexicographic order matches minute-of-day order; it is not MAX over TIMESTAMP.

## Planner: AggregateCall to implementation

1. SQL validation represents MAX through Calcite `SqlStdOperatorTable.MAX`, a `SqlMinMaxAggFunction` whose kind is `SqlKind.MAX`. `AggregateCall` stores its argument indexes, type, name, DISTINCT flag and FILTER index.
2. `AggregateUtil#transformToAggregateInfoList` turns the call into `AggregateInfo`; `AggFunctionFactory#createAggFunction` dispatches `SqlMinMaxAggFunction` to `createMaxAggFunction`.
3. `AggregateUtil#deriveAggCallNeedRetractions` starts from whether the input contains updates/deletes, then can clear MAX's per-call flag when metadata proves the input is `INCREASING`.
4. If that flag is false, the factory chooses a typed subclass of planner `MaxAggFunction`, a `DeclarativeAggregateFunction`; if true, it chooses runtime `MaxWithRetractAggFunction<T>`.
5. There is no `MinMaxAggFunction` source implementation in this tag. Calcite `SqlMinMaxAggFunction` is the shared SQL operator class, not a combined Flink runtime accumulator.

## Official runtime behavior

| Mode | Lifecycle operation | Actual implementation |
| --- | --- | --- |
| No retraction | create/reset | One buffer field `max`, initialized to NULL by `initialValuesExpressions`; the buffer has the result type |
| No retraction | accumulate | `NULL -> max`, first value `-> input`, otherwise `input > max ? input : max` |
| No retraction | retract | `retractExpressions` is empty; this mode ignores retractions and is valid only when the planner says they are unnecessary |
| No retraction | merge | Apply the same NULL rules and `mergeOperand(max) > max` comparison to partial accumulators |
| No retraction | finalize | `getValueExpression` returns `max`; there is no method literally named `finalize` |
| Retraction | accumulator | `MaxWithRetractAccumulator` holds nullable `max`, `mapSize`, and `MapView<T, Long>` counts |
| Retraction | accumulate | Skip NULL; update `max` on empty state or a larger value; increment the value count and increment `mapSize` on a zero-to-positive transition |
| Retraction | retract | Skip NULL; decrement the count; remove a zero-count entry and decrement `mapSize`; clear `max` when empty, or rescan the map when the current maximum disappears |
| Retraction | merge | Combine extrema and per-value counts, handle positive/negative/zero transitions, and rescan when a merged-away current maximum requires it |
| Retraction | reset/finalize | `resetAccumulator` clears all fields; `getValue` returns `max` only when `mapSize > 0`, otherwise NULL |

For the declarative mode, `DeclarativeAggCodeGen` inlines these expressions into a generated `AggsHandleFunction`; it is not an imperative Java `accumulate` method on `MaxAggFunction`. The retracting mode is a `BuiltInAggregateFunction` invoked through imperative aggregate code generation.

## Changelog and state

- In a non-window streaming group aggregate, a new key emits INSERT; a changed result emits UPDATE_AFTER and optionally UPDATE_BEFORE. Equal old/new results may be suppressed when state TTL is disabled.
- `GroupAggFunction#processElement` calls the generated handler's `accumulate` or `retract`, then `getValue`. When the record count reaches zero it emits DELETE and clears state.
- An input being retracting does not force every call to use the map-based implementation: per-call monotonicity can make MAX retract-free. Append-only input likewise needs no such map; implementation selection is planner-driven, not chosen by the SQL spelling.
- The MAX no-retraction buffer is one value per key/window namespace. Retraction state additionally retains counts for distinct non-NULL values, so its size is not bounded by one value.
- MAX supports merge in both modes, but mergeability alone does not create local/global operators. The group two-stage rule separately requires mini-batch, a non-ONE_PHASE strategy, and unsatisfied distribution.

## Nexmark SQL coverage

All files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`. These are SQL facts, not stored EXPLAIN output or proof of a selected runtime mode.

| Query | MAX role and boundary |
| --- | --- |
| `q4.sql` | Inner `MAX(B.price)` is grouped by auction id/category and feeds alias `final`; outer `AVG(Q.final)` is grouped by category. These user-written levels are not a local/global optimization |
| `q5.sql` | `MAX(CountBids.num)` groups the second HOP/COUNT branch by window start/end, then joins the first branch with `num >= maxn`; MAX itself is a non-window group aggregate candidate |
| `q7.sql` | `MAX(price)` belongs to a 10-second event-time TUMBLE grouped by window bounds; the outer equality join, not MAX, selects bids with that price |
| `q16.sql` | `MAX(DATE_FORMAT(dateTime, 'HH:mm')) AS minute` is grouped by channel/day; `minute` is VARCHAR and is not a grouping key |
| `q17.sql` | `MAX(price) AS max_price` is grouped by auction/day alongside MIN, AVG, SUM and COUNT calls; the sink declares `max_price BIGINT` |

Use EXPLAIN with the real DDL and configuration to distinguish group, TVF window, and actual local/global nodes.

## GFV mapping and boundaries

- `AggregateCallConverter#toCall` converts the aggregation name with `toLowerCase()`, maps argument field accesses, and uses `AggregateCall#getType` for the result. MAX therefore becomes a generic `CallTypedExpr` named `max`, with no Flink retraction-mode choice.
- `toAggregate` creates a Velox `Aggregate` with raw input types, `mask = null`, empty sorting lists, and the original DISTINCT flag. It does not translate `filterArg`; that limitation matters to q16/q17's filtered COUNT siblings, not because their MAX call has FILTER.
- The shadow `StreamExecGroupAggregate` computes this aggregate list but does not pass it into `GroupAggsHandlerNode`. Native `GroupAggregator` receives an explicitly incomplete `AggsHandleFunction` whose accumulator/value methods are stubs; group-aggregate result correctness is therefore not established.
- The shadow TVF `StreamExecWindowAggregate` does put the calls into `AggregationNode(AggregateStep.SINGLE)`. Its optional internal event-time `localAgg` also uses SINGLE; this object is not proof of separate planner local/global ExecNodes.
- Local Velox `MinMaxAggregateBase` implements ordinary raw/intermediate min/max processing. Its existence is neither the missing Flink `MinMaxAggFunction` nor arbitrary retract/count-map support in GFV.
- Mapping MAX does not validate q4's AVG, q5's joins and HOP branches, q7's window/join behavior, q16's DATE_FORMAT and distinct counts, or q17's sibling aggregates. No GFV result parity is claimed here.

## Easy to confuse

- MAX is an entry in an aggregate ExecNode's `aggCalls`; there is no independent `StreamExecMax` operator.
- q4's nested MAX/AVG and q5's nested COUNT/MAX express user query stages, not automatic local/global splitting.
- `MaxAggFunction` and `MaxWithRetractAggFunction` have different state and retract behavior; never substitute one when describing the other.
- q5's outer MAX is non-window even though its input comes from HOP; q7's MAX is inside the TVF window aggregation.
- MAX(value) differs from `MAX_BY(row, value)`, scalar `GREATEST`, and collection `ARRAY_MAX`.

## Source index

- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggFunctionFactory.scala`, `#createAggFunction/#createMaxAggFunction`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/AggregateUtil.scala`, `#transformToAggregateInfoList/#deriveAggCallNeedRetractions/#doAllSupportPartialMerge`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/functions/aggfunctions/MaxAggFunction.java`, declarative lifecycle expressions and typed subclasses.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/functions/aggregate/MaxWithRetractAggFunction.java`, `#createAccumulator/#accumulate/#retract/#merge/#resetAccumulator/#getValue`.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/agg/DeclarativeAggCodeGen.scala` and `AggsHandlerCodeGenerator.scala`, expression inlining and generated lifecycle methods.
- `apache/flink@release-1.19.3`: `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`, `#processElement`; `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedAggregateRule.scala`, `#matches/#onMatch`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java`, `#toAggregate/#toCall/#convertAggregation`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java` and `StreamExecWindowAggregate.java`, shadow translation.
- `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h` and `repos/velox/velox/experimental/stateful/agg/GroupAggregator.cpp`; `repos/velox/velox/functions/lib/aggregates/MinMaxAggregateBase.cpp` for the distinct native layer.
- `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`: `q4.sql`, `q5.sql`, `q7.sql`, `q16.sql`, `q17.sql`; `ddl_gen.sql` and `ddl_views.sql` define the referenced field types.
