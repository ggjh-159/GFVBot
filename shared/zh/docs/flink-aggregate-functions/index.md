# Flink 聚合函数参考

本目录描述 Nexmark 直接使用的 Flink SQL 聚合函数与调用修饰语义。聚合函数是 `AggregateCall` 的输入，不是独立的 `StreamExec` 算子；它们由 GroupAggregate、WindowAggregate 等节点生成代码并维护状态。

## 阅读约定

- Flink 官方行为固定到 `apache/flink` 的 `release-1.19.3` 标签。
- GFV/Nexmark 源码路径以目标工作区的 `repos/` 为根；GFV 小节只陈述源码现状，不代表运行结果已经验证。
- SQL 能确定函数调用、参数、DISTINCT/FILTER 和分组语义，但实际 retraction、local/global 与代码生成路径仍需结合 planner 推导和 EXPLAIN。
- 算子层的 grouping、状态、changelog 和窗口机制见[StreamExecGroupAggregate](../flink-operators/aggregate/stream-exec-group-aggregate.md)与[StreamExecWindowAggregate](../flink-operators/aggregate/stream-exec-window-aggregate.md)。

## 函数页面

| 页面 | 核心内容 | 主要 Nexmark 案例 |
|---|---|---|
| [COUNT](count.md) | `COUNT(*)`、`COUNT(expr)`、null、精确计数与 retract | q15/q16/q17；q17 的 4 个 COUNT 中 3 个带 FILTER |
| [SUM](sum.md) | 求和、类型推导、空集、溢出与 retract | q17 `SUM(price)` |
| [AVG](avg.md) | 平均值、sum/count 组合、结果类型与空集 | q4 外层 AVG、q17 `AVG(price)` |
| [MIN](min.md) | 最小值、比较/null 语义及可选 retract 计数状态 | q17 `MIN(price)` |
| [MAX](max.md) | 最大值及其在不同聚合/窗口阶段的作用 | q4/q5/q7/q16/q17 |
| [DISTINCT 与 FILTER](distinct-and-filter.md) | `AggregateCall` 修饰、去重状态、谓词过滤和代码生成 | q15/q16/q17；q15 的 9 个 FILTER |

## 不要混淆的层次

1. **函数与算子**：COUNT/SUM/AVG/MIN/MAX 是聚合调用；`StreamExecGroupAggregate` 是执行这些调用的物理节点，不存在 `StreamExecSum` 等对应类。
2. **函数与修饰**：DISTINCT 和 FILTER 修改某个 `AggregateCall`，不是独立函数，也不自动代表独立的 Distinct/Filter ExecNode。
3. **用户嵌套与优化**：q4 用户手写的两层聚合不等于 planner 的 local/global 优化。
4. **窗口与日期表达式**：`DATE_FORMAT(..., 'yyyy-MM-dd')` 是普通分组表达式；q16 的 `MAX(HH:mm)` 是 MAX 结果，不是按分钟开窗。
5. **Flink 与 GFV**：同名函数不证明结果类型、FILTER、DISTINCT、retract、merge 或 changelog 在 GFV 中已对齐。

## Nexmark 数量速查

- **q15**：12 个 COUNT 调用——4 个 bid COUNT、4 个 bidder DISTINCT COUNT、4 个 auction DISTINCT COUNT，其中 9 个带 FILTER。
- **q16**：上述 12 个调用，加 `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`，共 13 个。
- **q17**：按 auction+day 分组，共 8 个调用——4 个 COUNT（3 个带 FILTER）及 MIN/MAX/AVG/SUM。

查询级验证意图见[Nexmark 查询对照表](../nexmark-queries.md)。每页继续给出函数参数、官方实现、Nexmark SQL 和 GFV 当前边界。
