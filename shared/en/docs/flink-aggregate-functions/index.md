# Flink aggregate function reference

This directory covers the Flink SQL aggregate functions and call modifiers used directly by Nexmark. Aggregate functions are inputs to an `AggregateCall`, not standalone `StreamExec` operators; nodes such as GroupAggregate and WindowAggregate generate their code and manage their state.

## Reading conventions

- Official Flink behavior is pinned to the `apache/flink` `release-1.19.3` tag.
- GFV/Nexmark source paths are rooted at the target workspace's `repos/` directory. GFV sections describe source-level status, not verified runtime results.
- SQL determines calls, arguments, DISTINCT/FILTER, and grouping semantics, but actual retraction, local/global layout, and code-generation paths still require planner inference and EXPLAIN.
- For operator-level grouping, state, changelog, and window mechanics, see [StreamExecGroupAggregate](../flink-operators/aggregate/stream-exec-group-aggregate.md) and [StreamExecWindowAggregate](../flink-operators/aggregate/stream-exec-window-aggregate.md).

## Function pages

| Page | Core topics | Main Nexmark examples |
|---|---|---|
| [COUNT](count.md) | `COUNT(*)`, `COUNT(expr)`, nulls, exact counting, and retraction | q15/q16/q17; 3 of q17's 4 COUNT calls have FILTER |
| [SUM](sum.md) | Sum, type inference, empty sets, overflow, and retraction | q17 `SUM(price)` |
| [AVG](avg.md) | Average, sum/count composition, result types, and empty sets | q4 outer AVG and q17 `AVG(price)` |
| [MIN](min.md) | Minimum, comparison/null semantics, and optional retraction count state | q17 `MIN(price)` |
| [MAX](max.md) | Maximum and its role at different aggregation/window stages | q4/q5/q7/q16/q17 |
| [DISTINCT and FILTER](distinct-and-filter.md) | `AggregateCall` modifiers, deduplication state, predicates, and code generation | q15/q16/q17; 9 FILTER calls in q15 |

## Layers not to confuse

1. **Function versus operator**: COUNT/SUM/AVG/MIN/MAX are aggregate calls; `StreamExecGroupAggregate` executes them, and there is no corresponding `StreamExecSum` family.
2. **Function versus modifier**: DISTINCT and FILTER modify one `AggregateCall`; they are neither standalone functions nor automatic evidence of separate Distinct/Filter ExecNodes.
3. **User nesting versus optimization**: q4's two user-written aggregation levels are not the planner's local/global optimization.
4. **Windows versus date expressions**: `DATE_FORMAT(..., 'yyyy-MM-dd')` is a normal grouping expression; q16's `MAX(HH:mm)` is a MAX result, not a per-minute window.
5. **Flink versus GFV**: a shared function name does not prove matching result types, FILTER, DISTINCT, retraction, merge, or changelog behavior in GFV.

## Nexmark counts at a glance

- **q15**: 12 COUNT calls — 4 bid COUNT, 4 bidder DISTINCT COUNT, and 4 auction DISTINCT COUNT, with 9 FILTER calls.
- **q16**: those 12 calls plus `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`, for 13 calls in total.
- **q17**: grouped by auction and day, with 8 calls — 4 COUNT calls (3 with FILTER) plus MIN/MAX/AVG/SUM.

See the [Nexmark query matrix](../nexmark-queries.md) for query-level verification intent. Each page details function parameters, the official implementation, Nexmark SQL, and current GFV boundaries.
