# StreamExecJoin：常规流式 Join

范围：Apache Flink `release-1.19` 线的 `release-1.19.3`，对照本地 GFV 源码快照。SQL 文本只能识别候选负载，不能识别物理算子；归类必须以 `EXPLAIN` 为准。

## 名称与层次

| 项目 | 内容 |
|---|---|
| ExecNode / transformation | `stream-exec-join`（metadata version 1）/ `join` |
| 计划链 | `FlinkLogicalJoin` -> `StreamPhysicalJoinRule` -> `StreamPhysicalJoin` -> `StreamExecJoin` |
| Exec 层次 | `ExecNodeBase<RowData>`、`StreamExecNode<RowData>`、`SingleTransformationTranslator<RowData>` |
| Flink 原生运行时 | INNER/LEFT/RIGHT/FULL 用 `StreamingJoinOperator`；另有 `StreamingSemiAntiJoinOperator` 与可选 `MiniBatchStreamingJoinOperator` |
| GFV 形态 | shadow `StreamExecJoin` -> `StreamJoinNode` -> `StatefulPlanner` -> `StreamJoin`，由 `GlutenTwoInputOperator` 承载 |

## 参数与配置

| 字段或配置 | 含义 |
|---|---|
| `joinSpec` | `FlinkJoinType`、左右等值键下标、可选非等值条件、空键过滤标记 |
| `leftUpsertKeys`、`rightUpsertKeys` | 唯一键元数据，供 `JoinUtil#analyzeJoinInput` 选择状态布局和更新处理方式 |
| `stateMetadataList`、`stateTtlFromHint` | 左右独立的保留时间元数据；`STATE_TTL` hint 经构造器传入 |
| `table.exec.state.ttl` | 空闲状态保留时间；默认 `0` 表示不做 TTL 清理；状态过期可能改变 regular join 结果 |
| `table.exec.mini-batch.enabled` | 默认 `false`；启用后，非 SEMI/ANTI 路径使用 mini-batch 算子 |
| `table.exec.mini-batch.allow-latency`、`table.exec.mini-batch.size` | mini-batch co-trigger 配置，不是窗口边界 |
| 输入属性 / 输出类型 | 恰好两个 `RowData` 输入以及 join 输出 schema |

## 作用、join type 与 RowKind

- regular join 随任一输入变化增量维护完整结果；不要求事件时间窗口或 interval，`StreamPhysicalJoin#requireWatermark` 为 false。
- 原生实现覆盖 INNER、LEFT、RIGHT、FULL、SEMI、ANTI。等值键用于分区，剩余条件对另一侧记录求值。
- 运行时接受累积消息（`+I`、`+U`）和撤回消息（`-U`、`-D`）。INNER 匹配输出通常继承输入 kind；outer join 有意把结果变化简化为 `+I`/`-D`，包括 null 补位的转换。
- SEMI/ANTI 输出左侧记录，用关联计数响应右侧变化。精确 changelog 仍取决于 planner 推导的 update trait，不能只看 SQL 外形。

## Flink 实现

1. `StreamPhysicalJoinRule#matches` 要求 `satisfyRegularJoin`，拒绝位置错误的 snapshot，并检查 regular join 的输出/剩余条件不保留 time-indicator 访问。`StreamPhysicalJoin#translateToExecNode` 提供 join spec、upsert key 与 TTL hint。
2. `StreamExecJoin#translateToPlanInternal` 校验 `JoinSpec`，分析两侧输入，生成 join condition，选择运行时，创建双输入 transformation，并设置两个状态 key selector 与 key 类型。
3. `StreamingJoinOperator#open` 建独立的 `left-records`、`right-records` 视图。`JoinRecordStateViews#create` 按唯一键信息选择 `ValueState<RowData>`、`MapState<UK,RowData>` 或 `MapState<RowData,Integer>`；outer 视图还保存关联计数。
4. `StreamingJoinOperator#processElement` 探测另一侧状态、更新本侧状态，立即输出增量匹配或 null 补位撤回。SEMI/ANTI 复用双侧状态基类，但发射规则不同。
5. 没有事件时间 timer，也没有由 watermark 决定的 join 边界。左右 TTL 经 `StateConfigUtil#createTtlConfig` 绑定到状态 descriptor；这是保留期清理，不是事件时间窗口语义。
6. 两侧都使用 Flink managed keyed state，checkpoint/restore 由 keyed backend 覆盖选中的 value/map state。mini-batch 改变缓冲与状态访问方式，不引入窗口语义。

## Nexmark 证据与归类

目标工作区源码中的 Nexmark SQL 位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。`NexmarkTest#executeQuery` 使用 blackhole sink，不保存 `EXPLAIN`，也不比较 join 结果，因此“执行过”不等于语义验证。

| 查询 | 本文角色 | 必须检查的内容 |
|---|---|---|
| q3 | 主要直接案例：`auction.seller = person.id`，带 category/state 过滤 | 确认 `Join`/`StreamExecJoin`，再与原生 Flink 比较两种到达顺序及 changelog |
| q4 | 主要 join+聚合案例：auction/bid 等值连接，另有 `B.dateTime BETWEEN A.dateTime AND A.expires` | 检查 join 节点本身；不得仅凭该谓词推断为 `IntervalJoin` |
| q9 | 主要 join+排名案例：相似时间范围 join 后接 `ROW_NUMBER` | 区分 join 节点与 `Rank`；由 `EXPLAIN` 确认 join 实现 |
| q20 | 主要吞吐案例：`bid.auction = auction.id`、category 过滤、宽投影 | 确认 regular join，并验证保留状态与宽行输出 |
| q5 | 仅作辨识：HOP 聚合结果按窗口字段及 `num >= maxn` 相连 | 必须 `EXPLAIN`；不得从窗口名称或等值谓词直接称为 WindowJoin |
| q7 | 仅作辨识：TUMBLE 最高价结果回联 `bid`，`WHERE` 含时间范围 | 必须 `EXPLAIN`；不得从时间谓词直接称为 IntervalJoin 或 WindowJoin |
| q23 | 仅作多 join 拆分辨识 | 本地没有 `q23.sql`；需先补 SQL，再逐节点检查后归类 |

## GFV 映射与边界

| 层 | 已观察到的映射 | 当前快照边界 |
|---|---|---|
| shadow planner | 非 mini-batch、非 SEMI/ANTI 的 `StreamExecJoin#translateToPlanInternal` 构造 hash partition spec、`NestedLoopJoinNode` 和 `StreamJoinNode`，`numPartitions = 1024` | SEMI/ANTI 与 mini-batch 仍走原生；shadow 构造成功不证明运行时等价 |
| velox4j / Velox 计划 | `StreamJoinNode` 镜像双 source、双 partition spec、probe、输出类型和分区数；`StatefulPlanner#transformStreamJoinOperator` 构造 `StreamJoin` | C++ 只实例化 no-unique-key 状态视图，唯一键与 outer 状态布局不等同于 Flink |
| 状态 / TTL | `StreamJoin#initializeState` 创建两个 map 视图，固定 namespace `0`、retention `0` | TTL 启用代码被注释；C++ 视图只有 add/read/close，没有 Flink 的撤回契约 |
| 处理 | `StreamJoin#advance` 分区并保存两侧输入，左输入路径接入 nested-loop probe | `addInput` 是 `VELOX_NYI`，右输入 probe 仍是 TODO，outer/retract 正确性未验证 |
| checkpoint / 并行度 | 通用 `StatefulOperator#snapshotState` 可快照 state handler；shadow 同时设置 Flink key selector，而 Velox 另有 partition spec | 未证明 join 专属 restore、TTL、key-group 或 rescale checkpoint 等价性 |
| 测试 | `GlutenStreamJoinOperatorTest#testInnerJoin` 描述预期行为 | 整个测试类被禁用；本地 Nexmark SQL 与禁用单测都不是支持声明 |

## 易混淆点

- regular join、`StreamExecIntervalJoin`、`StreamExecWindowJoin` 是不同物理节点；SQL 中有 `BETWEEN`、时间戳列、`TUMBLE` 或 `HOP` 都不足以归类。
- 无 TTL 的 regular join 状态可无限增长；TTL 限制空闲状态寿命，但过期后可能产生不完整结果。
- GFV 计划里的 `NestedLoopJoinNode` 是 probe 机制，不表示另一种 Flink SQL join type。
- shadow 类和已注册 plan node 不能证明双侧处理、changelog、checkpoint 或 Nexmark 正确性。

## 源码索引

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalJoinRule.scala` — `StreamPhysicalJoinRule#matches`、`#transform`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalJoin.scala` — `StreamPhysicalJoin#translateToExecNode`、`#requireWatermark`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecJoin.java` — `StreamExecJoin#translateToPlanInternal`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/stream/StreamingJoinOperator.java` — `StreamingJoinOperator#open`、`#processElement`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/stream/state/JoinRecordStateViews.java` — `JoinRecordStateViews#create`
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java` — `ExecutionConfigOptions` 的 state TTL 与 mini-batch 配置
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecJoin.java` — shadow `StreamExecJoin#translateToPlanInternal`
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamJoinNode.java` — `StreamJoinNode#create`
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStreamJoinOperator`
- `repos/velox/velox/experimental/stateful/StatefulOperator.cpp` — `StatefulOperator#snapshotState`
- `repos/velox/velox/experimental/stateful/StreamJoin.cpp` — `StreamJoin#initializeState`、`#advance`、`#join`
- `repos/velox/velox/experimental/stateful/join/JoinRecordStateViews.cpp` — `JoinRecordStateViews#create`、`InputSideHasNoUniqueKey#addRecord`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/streaming/api/operators/GlutenStreamJoinOperatorTest.java` — 已禁用的 `GlutenStreamJoinOperatorTest#testInnerJoin`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java` — `NexmarkTest#executeQuery`
