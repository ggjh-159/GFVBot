# Flink 流式算子参考

本目录按 **Flink 物理 ExecNode** 组织流式算子资料：一个 `StreamExec` 类一页，同时说明 SQL 语义、关键参数、官方 runtime 实现、Nexmark 案例和 GFV 当前映射边界。

## 阅读约定

- Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准；本地 GFV `gluten-flink/pom.xml` 当前声明 1.19.2，GFV 小节不是 1.19.3 兼容性证明。
- SQL 能证明查询语义，但不能单独证明优化后的物理节点。凡未附 EXPLAIN 的查询，只能称为对应算子的语义案例或物理候选。
- Flink 标准能力与 GFV 当前能力分开陈述。shadow 类、plan node 或测试类的存在，不等于 changelog、checkpoint 和端到端语义已验证。
- 源码引用使用仓库相对路径与 `Class#method`，不使用容易漂移的固定行号；Flink 官方路径相对 `apache/flink`，GFV 与 Nexmark 路径以目标工作区的 `repos/` 为根。
- 查询本身的验证意图见[Nexmark 查询对照表](../nexmark-queries.md)；本页提供反向的 Operator → Query 索引。

## Source、Sink 与 Calc

| 页面 | 作用 | 主要 Nexmark 案例 |
|---|---|---|
| [StreamExecTableSourceScan](source-sink/stream-exec-table-source-scan.md) | 读取表 source，处理 schema、时间属性和 source abilities | 本地21个编号流式查询；watermark 是否下推需看 source 与计划 |
| [StreamExecSink](source-sink/stream-exec-sink.md) | 写出结果并处理 sink provider、upsert materialize 和提交 | 同一组流式查询；q10 是 filesystem 例外，q10_orc 是 batch 特例、不计入本页流式覆盖 |
| [StreamExecCalc](calc/stream-exec-calc.md) | 流式投影、过滤与表达式求值 | q0/q1/q2/q10/q14/q21/q22，以及其他查询的辅助 Calc |

## 聚合

| 页面 | 作用 | 主要 Nexmark 案例 |
|---|---|---|
| [StreamExecGroupAggregate](aggregate/stream-exec-group-aggregate.md) | 非窗口分组/全局聚合 | q4/q5/q15/q16/q17；q17 为 auction+day、8 个调用 |
| [StreamExecWindowAggregate](aggregate/stream-exec-window-aggregate.md) | TVF 窗口聚合 | q5 HOP、q7/q8 TUMBLE、q12 processing-time TUMBLE |
| [StreamExecGroupWindowAggregate](aggregate/stream-exec-group-window-aggregate.md) | legacy group-window 聚合 | q11 legacy SESSION；不要与 TVF 路径混写 |
| [StreamExecLocalWindowAggregate](aggregate/stream-exec-local-window-aggregate.md) | local 窗口预聚合 | P1 变体；需实际计划或配置证据 |
| [StreamExecGlobalWindowAggregate](aggregate/stream-exec-global-window-aggregate.md) | global 窗口结果合并 | 与 Local 页成对阅读；q12 不是该优化案例 |

COUNT、SUM、AVG、MIN、MAX 及 DISTINCT/FILTER 的函数级参数和实现见[Flink 聚合函数参考](../flink-aggregate-functions/index.md)。

用户 SQL 中的两层聚合与优化器 local/global 改写不是同一概念。TUMBLE/HOP/SESSION 是窗口形状；只有类不同才分别建页。

## Join

| 页面 | 作用 | 主要 Nexmark 案例 |
|---|---|---|
| [StreamExecJoin](join/stream-exec-join.md) | regular 双流 Join，增量维护双侧状态 | q3/q4/q9/q20；q5/q7/q23 只作计划辨识 |
| [StreamExecWindowJoin](join/stream-exec-window-join.md) | 连接具有兼容窗口附着关系的两条流 | q8 为首选语义案例，物理节点仍需 EXPLAIN |
| [StreamExecLookupJoin](join/stream-exec-lookup-join.md) | processing-time 维表查找 | q13；本地缺少 SQL/EXPLAIN，证据有限 |

`BETWEEN`、时间列或窗口函数的出现，不能单独证明 IntervalJoin、TemporalJoin 或 WindowJoin。q5/q7 的窗口聚合后 Join 是重要反例。

## Rank 与去重

| 页面 | 作用 | 主要 Nexmark 案例 |
|---|---|---|
| [StreamExecRank](rank/stream-exec-rank.md) | 流式 ROW_NUMBER/TopN | q9 Top-1 复合排序；q19 Top-10 且输出 rank |
| [StreamExecDeduplicate](rank/stream-exec-deduplicate.md) | 按 key 保留首行或末行 | q18 rowtime keep-last；实际 Rank/Deduplicate 选择由优化计划决定 |

`rank <= 1` 不是 Deduplicate 的充分条件。q9 的多排序键 Top-1 与 q18 的单一 rowtime 最新值应分开理解。

## 运行时支撑节点

| 页面 | 作用 | Nexmark 使用方式 |
|---|---|---|
| [StreamExecWatermarkAssigner](runtime-support/stream-exec-watermark-assigner.md) | 生成并传播 watermark，处理空闲输入 | 事件时间查询的横切支撑；是否下推和节点位置需看 DDL/计划 |
| [StreamExecExchange](runtime-support/stream-exec-exchange.md) | 按分布要求重分区，不改变关系语义 | keyed aggregation/join/rank 等场景；数量和位置取决于计划与并行度 |

## 每页内容结构

1. **名称与层次**：SQL/RelNode/ExecNode/Transformation/runtime 类，避免不同层的同名混淆。
2. **参数与配置**：字段、必填性或默认值、相关 `table.exec.*`/`table.optimizer.*` 配置及源码依据。
3. **作用与 changelog**：输入输出、RowKind、状态语义和适用边界。
4. **Flink 实现**：物理规则、translate 入口、runtime 状态、timer/watermark、checkpoint 和 merge/cleanup。
5. **Nexmark 案例**：SQL 事实、待 EXPLAIN 确认事项和常见误判。
6. **GFV 映射与边界**：shadow planner、velox4j/Velox 映射和当前未验证能力。
7. **易混淆点与源码索引**：相邻算子差异和可继续阅读的 `Class#method` 锚点。

## 首批不展开的算子

- `StreamExecOverAggregate`：仅不可运行的 q6 涉及，暂不作为 Nexmark 首批实证。
- `StreamExecIntervalJoin`、事件时间 `StreamExecTemporalJoin`：现有时间谓词和 q13 摘要不足以证明这些节点。
- `StreamExecExpand`：COUNT DISTINCT/FILTER 不能反推 Expand。
- `StreamExecSort`、`StreamExecLimit`：q9/q18/q19 优先归入 Rank/Deduplicate。
- 独立 MultiWayJoin：q23 没有对应物理节点证据。
- Union、Correlate/Unnest、MatchRecognize/CEP 和 BatchExec：不属于当前 Nexmark SQL 覆盖范围。

新增页面时沿用同一规则：**不同物理类才建新页；变体归入所属类；没有源码或计划证据的能力明确标为未知，而不是补写成已支持。**
