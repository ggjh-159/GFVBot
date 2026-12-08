# StreamExecWindowJoin：事件时间窗口 Join

范围：Apache Flink `release-1.19` 线的 `release-1.19.3` 与本地 GFV 快照。q8 是首选语义案例，但其物理节点仍需 `EXPLAIN` 确认。

## 名称与层次

| 项目 | 内容 |
|---|---|
| ExecNode / transformation | `stream-exec-window-join`（metadata version 1）/ `window-join` |
| 计划链 | `FlinkLogicalJoin` -> `StreamPhysicalWindowJoinRule` -> `StreamPhysicalWindowJoin` -> `StreamExecWindowJoin` |
| Exec 层次 | `ExecNodeBase<RowData>`、`StreamExecNode<RowData>`、`SingleTransformationTranslator<RowData>` |
| Flink 原生运行时 | `WindowJoinOperatorBuilder` 在 `WindowJoinOperator` 下选择 `InnerJoinOperator`、outer 变体或 `SemiAntiJoinOperator` |
| GFV 形态 | shadow `StreamExecWindowJoin` -> `StreamWindowJoinNode` -> `StatefulPlanner` -> `WindowJoin`，由 `GlutenTwoInputOperator` 承载 |

## 参数与配置

| 字段或配置 | 含义 |
|---|---|
| `joinSpec` | join type、提取 window-start/end 等值条件后剩余的等值/非等值键与条件，以及空键过滤 |
| `leftWindowing`、`rightWindowing` | `WindowAttachedWindowingStrategy`；两侧必须都是 row-time，且时间属性与窗口 spec 相容 |
| `leftWindowEndIndex`、`rightWindowEndIndex` | 携带附加 window end 的输入列；translate 从两侧 strategy 提取 |
| `table.local-time-zone` | 被消费的配置，用于为 `TIMESTAMP_LTZ` 推导 `shiftTimeZone`；其他情况窗口偏移使用 UTC |
| 输入属性 / 输出类型 | 恰好两个带窗口属性的 `RowData` 输入以及 join 输出 schema |

## 作用、join type 与 RowKind

- 本算子只连接同一附加事件时间窗口内的记录。window-start 与 window-end 等值是计划规则的要求，不只是用户写出的普通时间戳比较。
- `WindowJoinOperatorBuilder#build` 支持 INNER、LEFT、RIGHT、FULL、SEMI、ANTI。`StreamExecWindowJoin#validate` 拒绝处理时间 window join。
- 在记录层面，`WindowJoinOperator#processElement` 接受累积 kind（`+I`、`+U`），遇到 `DELETE` 或 `UPDATE_BEFORE` 会抛异常；它不是可撤回的 regular join。
- INNER 与 outer 实现以 `+I` 输出匹配行或 null 补位行；SEMI/ANTI 转发符合条件的左行。窗口已触发的迟到记录会被丢弃并计数。

## Flink 实现

1. `StreamPhysicalWindowJoinRule#matches` 委托 `satisfyWindowJoin`；`#onMatch` 提取 window-start/end 等值条件，构造左右 `WindowAttachedWindowingStrategy`，按剩余键分区，并保留剩余 join 条件。
2. `StreamPhysicalWindowJoin#isValid` 要求两侧时间属性类型相同且 window spec 相等。`#translateToExecNode` 把两侧 strategy 与剩余 `JoinSpec` 传给 ExecNode。
3. `StreamExecWindowJoin#translateToPlanInternal` 生成 condition、推导 shift time zone、构造算子并设置两个 key selector。`WindowJoinOperator#open` 创建 keyed `left-records`、`right-records`，类型为以 window end 作 namespace 的 `WindowListState<Long>`。
4. 每条输入经配置列提供 window end。`WindowJoinOperator#processElement` 丢弃已触发窗口的记录，否则把累积记录追加到本侧 list，并注册事件时间窗口 timer。
5. `WindowJoinOperator#onEventTime` 读取两侧 list，执行选定的 join 实现一次，然后清理两个窗口 namespace。处理时间 timer 会抛异常；没有 early-fire 或 late-arrival 输出路径。清理由窗口 timer 驱动，不是 `table.exec.state.ttl` 清理。
6. 记录 list 与事件时间 timer 属于 Flink managed keyed state/timer service，checkpoint/restore 经这些服务覆盖待触发窗口。timer 是正确性的一部分，不只是延迟优化。

## Nexmark 证据与归类

目标工作区源码中的 SQL 目录为 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`；其中没有保存的物理计划。

| 查询 | 本文角色 | 证据与限制 |
|---|---|---|
| q8 | 首选语义案例 | `q8.sql` 对 `person`、`auction` 做 10 秒 `TUMBLE`，按窗口边界分组，再以 `P.id = A.seller` 及 start/end 相等连接。它符合 window join 语义，但称为算子测试前仍须用 `EXPLAIN` 确认 `WindowJoin` |
| q5 | 反驳按名称归类的反例 | `q5.sql` 用窗口边界和 `num >= maxn` 连接 HOP 聚合结果；它只作 `EXPLAIN` 辨识，不是 WindowJoin 证据或主要验证案例 |
| q7 | 反驳按时间谓词归类的反例 | `q7.sql` 将 `bid` 按 price 回联 TUMBLE 最高价结果，并在 `WHERE` 使用 `BETWEEN`；文本上没有 window-start/end 等值，仍必须 `EXPLAIN` |

验证 q8 时，应在 watermark 推进后比较原生与 GFV 输出；若改编查询测试 outer join，还应加入仅单侧存在的 key，并检查触发后状态是否删除。q5/q7 不能替代这些检查。

## GFV 映射与边界

| 层 | 已观察到的映射 | 当前快照边界 |
|---|---|---|
| shadow planner | `StreamExecWindowJoin#translateToPlanInternal` 构造 hash partition spec、仅含等值条件的 `NestedLoopJoinNode`，以及带两个 window-end 下标的 `StreamWindowJoinNode` | 与 regular shadow join 不同，它不追加 `joinSpec` 非等值条件；`Utils#toVLJoinType` 也没有 SEMI 分支 |
| velox4j / Velox 计划 | `StreamWindowJoinNode#create` 镜像 source、partition spec、probe、输出类型、分区数与 end 下标；`StatefulPlanner#transformStreamWindowJoinOperator` 构造 `WindowJoin` | 完整原生窗口 strategy、时区处理和全部 builder 变体并非由这层映射自动获得 |
| 状态 / timer | `WindowJoin#initializeState` 获取两个 `ListState` 和事件时间 timer service；`#processData` 按 key 与 window end 分区 | `#addInput` 是 `VELOX_NYI`；`#filterWindowFiredRows` 原样返回输入，`#partitionWindowData` 只读取第一行的 window end |
| 触发 / 清理 | `WindowJoin#onEventTime` 调用 `#join`；`#join` probe 后删除两个 key/window 条目 | 任一侧为空时提前返回，导致该情况不清理，也不满足 outer join 的 null 补位要求 |
| checkpoint | 存在通用 `StatefulOperator#snapshotState` 与 state/timer 钩子 | 未找到启用的 WindowJoin 正确性、迟到数据、timer restore 或 checkpoint 测试；不能据此继承原生 Flink 行为 |

## 易混淆点

- WindowJoin 不是 IntervalJoin：前者要求附加 window-start/end 等值；后者由 `StreamPhysicalIntervalJoinRule#matches` 通过 interval 边界分析选择。
- 窗口聚合后接 join 不自动等于 WindowJoin。q5、q7 是刻意的反例，不是在断言 planner 必须选择哪个替代节点。
- SQL 文本中 window-end 相等仍不够：要确认物理节点、输入 changelog、watermark 和实际运行时路径。
- 原生 Flink 触发后清理两个 namespace；不能把 GFV 当前提前返回行为写成语义规范。

## 源码索引

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWindowJoinRule.scala` — `StreamPhysicalWindowJoinRule#matches`、`#onMatch`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWindowJoin.scala` — `StreamPhysicalWindowJoin#isValid`、`#translateToExecNode`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowJoin.java` — `StreamExecWindowJoin#validate`、`#translateToPlanInternal`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/window/WindowJoinOperatorBuilder.java` — `WindowJoinOperatorBuilder#build`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/window/WindowJoinOperator.java` — `WindowJoinOperator#open`、`#processElement`、`#onEventTime`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalIntervalJoinRule.scala` — `StreamPhysicalIntervalJoinRule#matches`
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowJoin.java` — shadow `StreamExecWindowJoin#translateToPlanInternal`
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/Utils.java` — `Utils#toVLJoinType`
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamWindowJoinNode.java` — `StreamWindowJoinNode#create`
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStreamWindowJoinOperator`
- `repos/velox/velox/experimental/stateful/WindowJoin.cpp` — `WindowJoin#initializeState`、`#processData`、`#partitionWindowData`、`#join`
- `repos/velox/velox/experimental/stateful/StatefulOperator.cpp` — `StatefulOperator#snapshotState`
- `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/q8.sql`、`q5.sql`、`q7.sql` — 目标工作区源码中的 SQL 证据，不含已存计划
