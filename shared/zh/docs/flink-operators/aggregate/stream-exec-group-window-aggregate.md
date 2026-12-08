# StreamExecGroupWindowAggregate

范围：Apache Flink `release-1.19.3`，对应 1.19.3 版本线。本页覆盖 legacy `GROUP BY TUMBLE/HOP/SESSION(...)` 路径，不覆盖 `FROM TABLE(TUMBLE/HOP/SESSION(...))`；元数据 `version = 1`，最低 plan/state 版本均为 1.15。

## 名称与层次

| 层次 | 名称 |
| --- | --- |
| SQL/逻辑层 | 由 `FlinkLogicalWindowAggregate` 和 `LogicalWindow` 表示的 legacy group-window function |
| 物理 RelNode | `StreamPhysicalGroupWindowAggregate` |
| ExecNode | `StreamExecGroupWindowAggregate`，序列化名 `stream-exec-group-window-aggregate` |
| Transformation | `group-window-aggregate` |
| Runtime | Legacy group-window `WindowOperator`，通常是由 `WindowOperatorBuilder` 构造的 `AggregateWindowOperator` |
| 非目标 | TVF LocalWindowAggregate/GlobalWindowAggregate 两阶段优化 |

## 作用与 changelog

- 按普通 key 加 legacy tumbling、sliding 或 session window 聚合，并返回指定的 window property。
- 默认在窗口结束时触发，每个 key/window 输出一个结果。启用 early/late firing 后，`produceUpdates` 使其输出带 retraction 的更新，而非仅 append 最终结果。
- `needRetraction` 由输入是否 insert-only 推导，与 emit strategy 是两件事。
- `WindowEmitStrategy#checkValidation` 拒绝 SESSION 的 early/late EMIT 策略；因为不支持 retraction，session 的 allowed lateness 被强制为 0。

## 参数与配置

| 字段或配置 | 含义 |
| --- | --- |
| `grouping` | 普通 group key；窗口单独表示 |
| `aggCalls` | 聚合调用；更广泛的物理家族也包含 table-aggregate 调用 |
| `window` | `TumblingGroupWindow`、`SlidingGroupWindow` 或 `SessionGroupWindow` |
| `namedWindowProperties` | Legacy `start`、`end`、`rowtime`/`proctime` 属性 |
| `needRetraction` | 输入更新是否需要支持 retraction 的 handler |
| `table.local-time-zone` | 对适用 timestamp 类型做时区偏移 |
| `table.exec.mini-batch.enabled`、`table.exec.mini-batch.size` | 作为 consumed options 持久化；实际 emit 行为仍取决于窗口和 emit strategy |
| `table.exec.emit.early-fire.*`、`table.exec.emit.late-fire.*` | Legacy early/late trigger 配置；SESSION 不支持 |
| `table.exec.emit.allow-lateness`、`table.exec.state.ttl` | 非 session late firing 的迟到数据与清理依据 |

## Flink 实现

### 规则与 translate

1. `StreamPhysicalGroupWindowAggregateRule#matches` 要求 simple grouping 且无 Python 聚合。`convert` 请求 grouping-key 分布并计算 `WindowEmitStrategy`。
2. `StreamPhysicalGroupWindowAggregate#translateToExecNode` 通过 `ChangelogPlanUtils#inputInsertOnly` 推导 `needRetraction`，再构造 ExecNode。
3. `StreamExecGroupWindowAggregate#translateToPlanInternal` 检测 count window，解析 rowtime 字段下标，推导 accumulator/result 类型并创建结果 equaliser。
4. `createAggsHandler` 对 time-sliding 和 SESSION 启用 merge，选择 `TimeWindow` 或 `CountWindow`，并生成 scalar 或 table namespace handler。
5. `createWindowOperator` 配置 `WindowOperatorBuilder` 以支持 event-time、processing-time 或 count window，并应用 trigger、update 和 allowed-lateness 设置。

### 状态、timer、checkpoint 与 merge

- Legacy `WindowOperator` 维护 keyed、window-namespaced accumulator `ValueState` 和 per-window state data view；pane 共享相同的 key/window namespace。
- Event-time 行要求 rowtime attribute 和 watermark。Processing-time 窗口使用 processing-time timer；count window 不要求 watermark。
- Event-time cleanup 使用 `window.maxTimestamp() + allowedLateness`；processing-time cleanup 使用 `window.maxTimestamp()` 并忽略 allowedLateness。trigger 触发输出，cleanup 清除窗口状态。
- Sliding time window 跨 pane 合并 accumulator。SESSION 使用 `MergingWindowAssigner`/`MergingWindowProcessFunction`，窗口重叠时合并状态与 timer，并合并 trigger 状态。
- Keyed state 和 timer-service state 由 runtime state/checkpoint 框架纳入 checkpoint。ExecNode 只负责创建并 key 化 transformation，本身不实现单独的 checkpoint 格式。

## Nexmark q11：SQL 事实与物理证明

`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q11.sql` 能证明以下全部 SQL 层事实：

```sql
SELECT B.bidder, COUNT(*) AS bid_count,
       SESSION_START(B.`dateTime`, INTERVAL '10' SECOND),
       SESSION_END(B.`dateTime`, INTERVAL '10' SECOND)
FROM bid B
GROUP BY B.bidder, SESSION(B.`dateTime`, INTERVAL '10' SECOND);
```

- 这是 legacy SESSION 语法，包含一个 `COUNT(*)`，按 bidder 和 event-time 10 s gap 分组。
- `ddl_gen.sql` 与 `ddl_kafka.sql` 声明 `WATERMARK FOR dateTime AS dateTime - INTERVAL '4' SECOND`；view 会投影该 rowtime 列。
- 它是 GroupWindowAggregate 候选，但文件不含 EXPLAIN 证据。应使用实际 planner 和配置确认 `GroupWindowAggregate(window=[SessionGroupWindow...])`。
- 本页不得把它与 TVF `SESSION` 混写，也不得分配 Local/GlobalWindowAggregate 节点：TVF 两阶段规则明确拒绝 SESSION。

## GFV 映射与本地边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupWindowAggregate.java` 的 `StreamExecGroupWindowAggregate#translateToPlanInternal` 构造 `GroupWindowAggsHandlerNode`、`GroupWindowAggregationNode` 和 `GlutenOneInputOperator`，而非上游 `WindowOperatorBuilder` 的输出。
- Shadow 节点传入的 size/slide/offset 为 0，window attribute 也是 TODO 值，因此不具备上游方法完整的 TUMBLE/HOP/SESSION 参数推导。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` 的 `StatefulPlanner#transformGroupWindowAggregationOperator` 创建 native `GroupWindowAggregator`，但硬编码 `SessionWindowAssigner(10, ...)`，而不是读取 logical gap。
- `repos/velox/velox/experimental/stateful/GroupWindowAggregator.cpp` 的 `GroupWindowAggregator#initializeState/#advance/#registerCleanupTimer` 提供 native group-window 状态、分配、merge hook 和 timer。
- `GroupWindowAggregator#emitWindowResult` 的 `produceUpdates` 分支仍为 TODO。仅凭计划可构造，不能声称 early/late-fire changelog 等价、通用 legacy-window 支持或 q11 正确性。
- 本文没有本地 EXPLAIN 或 q11 专项结果证据；SQL 与映射只说明候选路径，不表示执行已验证。

## 易混淆点

- `GroupWindowAggregate` 是 legacy 语法家族；即使窗口形状相同，`WindowAggregate` 仍属于 TVF 家族。
- SESSION 窗口 merge 是 runtime 状态/timer 合并，不是 local/global shuffle 削减。
- q11 的 10 s gap 不是 10 s tumbling window，输出还包含 SESSION_START/SESSION_END。
- 元数据中的 mini-batch 配置不会把该节点变成 TVF local/global 对。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupWindowAggregateRule.scala`，`StreamPhysicalGroupWindowAggregateRule#matches/#convert`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupWindowAggregate.scala`，`StreamPhysicalGroupWindowAggregate#translateToExecNode`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupWindowAggregate.java`，`StreamExecGroupWindowAggregate#translateToPlanInternal/#createAggsHandler/#createWindowOperator`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/groupwindow/operator/WindowOperator.java`，`WindowOperator#processElement/#registerCleanupTimer/#onEventTime`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/utils/WindowEmitStrategy.scala`，`WindowEmitStrategy#checkValidation/#produceUpdates/#parseAllowLateness`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`，`TwoStageOptimizedWindowAggregateRule#matches`。
