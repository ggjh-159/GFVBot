# StreamExecLookupJoin：处理时间维表查询

范围：Apache Flink `release-1.19` 线的 `release-1.19.3` 与本地 GFV 快照。本页不描述事件时间 `StreamExecTemporalJoin` 路径，也不宣称 GFV LookupJoin 支持已验证。

## 名称与层次

| 项目 | 内容 |
|---|---|
| ExecNode / transformations | `stream-exec-lookup-join`（metadata version 1）/ `lookup-join`；可选 `lookup-join-materialize` 与 partitioner |
| 计划链 | `FlinkLogicalJoin` + `FlinkLogicalSnapshot` -> `StreamPhysicalLookupJoinRule` -> `StreamPhysicalLookupJoin` -> `StreamExecLookupJoin` |
| Exec 层次 | `CommonExecLookupJoin`、`StreamExecNode<RowData>`、`MultipleTransformationTranslator<RowData>` |
| Flink 原生运行时 | `ProcessOperator` + `LookupJoinRunner`，或 `AsyncWaitOperator` + `AsyncLookupJoinRunner`；可选 `KeyedProcessOperator` + `KeyedLookupJoinWrapper` |
| 逻辑输入 | 一个左侧数据流加支持 lookup 的右表，不是双流 regular join |
| GFV 形态 | 当前快照未找到 `StreamExecLookupJoin` shadow 或 stateful LookupJoin 映射 |

## 参数与配置

| 字段或配置 | 含义 |
|---|---|
| `joinType` | `CommonExecLookupJoin#validate` 只接受 INNER 与 LEFT |
| `temporalTableSourceSpec`、`lookupKeys` | 右表，以及维表字段下标到常量或左字段 lookup key 的映射 |
| `preFilterCondition` | lookup 前对左输入求值的过滤条件 |
| `projectionOnTemporalTable`、`filterOnTemporalTable` | 对查出的维表行做投影/过滤 |
| `remainingJoinCondition` | lookup 与可选维表 calc 之后应用的剩余条件 |
| `inputChangelogMode`、`lookupKeyContainsPrimaryKey`、`upsertMaterialize` | changelog 契约，以及是否/如何用 keyed materialize 保存查出记录以支持撤回 |
| `asyncLookupOptions` | `asyncBufferCapacity`、`asyncTimeout`、`asyncOutputMode`；仅异步路径填充 |
| `table.exec.async-lookup.buffer-capacity` | 默认允许 `100` 个未完成异步操作 |
| `table.exec.async-lookup.timeout` | 每个异步操作默认 `3 min` |
| `table.exec.async-lookup.output-mode` | 默认 `ORDERED`；只有结果正确性允许时才使用 `ALLOW_UNORDERED` |
| `retryOptions` | 可选 hint 派生的 `retryPredicate`、`retryStrategy`、`retryFixedDelay`、`retryMaxAttempts`；不同于 cache 配置 |
| `table.exec.state.ttl` | 用于可选 upsert materialize 状态，不用于普通无状态 `LookupJoinRunner` |

## 作用、join type 与 RowKind

- 对每条左记录，Flink 提取 lookup key，在处理时间查询维表 source，执行可选 calc 与剩余谓词，再连接返回行；不会重建事件时间历史版本。
- INNER 在无匹配结果时丢弃左行；LEFT 输出左行并用 null 补齐维表字段。right/full/semi/anti 均被拒绝。
- 普通同步/异步 runner 用左输入的 `RowKind` 构造输出；LEFT 的 null 补位也沿用该 kind。因此 append-only 输入产生 `+I` 输出。
- 启用 `upsertMaterialize` 时，累积消息执行 lookup 并记录查出结果；撤回输入使用已存记录并输出 `DELETE`。`lookupKeyContainsPrimaryKey` 决定保存一行还是 list。

## Flink 实现

1. 当右 source 支持 lookup 且 snapshot period 是左侧处理时间属性时，`StreamPhysicalLookupJoinRule` 转换 snapshot-on-table-scan 与 snapshot-on-calc-table-scan 形态。`StreamPhysicalLookupJoin#translateToExecNode` 拆分条件并提供 lookup、async、retry、changelog 与 materialize 字段。
2. `StreamExecLookupJoin#translateToPlanInternal` 委托 `CommonExecLookupJoin#createJoinTransformation`。后者校验 source 与 join type，解析同步/异步 lookup function 及 cache/retry 包装，生成 fetch/calc/condition 代码，并翻译唯一的流输入。
3. 普通同步路径在 `ProcessOperator` 下执行 `LookupJoinRunner#processElement`；异步路径经 `AsyncWaitOperatorFactory` 执行 `AsyncLookupJoinRunner#asyncInvoke`。这里不存在一对 regular join 记录状态。connector cache 与 reload 由 provider 决定，不是事件时间 join 状态。
4. 需要 `upsertMaterialize` 时只允许同步 lookup。`StreamExecLookupJoin#createSyncLookupJoinWithState` 增加 key 分区与 `KeyedLookupJoinWrapper`；`#open` 创建带可选 TTL 的 `ValueState<RowData>` 或 `ValueState<List<RowData>>`，`#processElement` 处理累积查询和基于状态的删除。
5. `StreamPhysicalLookupJoin#requireWatermark` 为 false，runner 不注册事件时间 timer。处理时间 lookup、cache 过期/reload、异步 timeout、materialize 状态 TTL 是不同机制，不能混为一谈。
6. 普通 runner 没有需要 checkpoint 的双侧 keyed join 状态。materialize 状态是 managed keyed state，由 Flink checkpoint/restore；connector cache 的 checkpoint 行为仍由 connector 决定。异步输出顺序本身不构成 changelog 保证。

## Nexmark q13：本地证据有限

Nexmark q13 对应处理时间维表查询场景：`bid` 通过处理时间属性上的 `FOR SYSTEM_TIME AS OF` 从 `side_input` 丰富记录。它是本页相关场景，不是事件时间 `StreamExecTemporalJoin` 的证据。

目标工作区源码中的资源目录 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` **没有 `q13.sql`、没有 `side_input` DDL，也没有保存的 `EXPLAIN`**。`NexmarkTest#executeQuery` 只在多语句查询注释中提到 q13；该注释既不是查询定义，也不是通过的测试。

将 q13 用于验证前，必须恢复其准确 SQL 与维表 connector，运行 `EXPLAIN`，确认处理时间语义的 `LookupJoin`、lookup key、同步/异步选择及任何 `upsertMaterialize`。随后与原生 Flink 比较输出，包括 lookup miss 和适用时的 LEFT 补位。这些事实在本地均未建立。

## GFV 映射与边界

- 本地 shadow stream 目录有 `StreamExecJoin`、`StreamExecWindowJoin`，没有 `StreamExecLookupJoin`。因此未覆盖的官方 LookupJoin 会走 Flink 原生翻译，不能作为 Velox 下推证据。
- 本地 velox4j plan 目录没有 LookupJoin 计划镜像，`StatefulPlanner#transformStatefulOperators` 也只分派 stream/window join，没有 Flink lookup join 节点，不能宣称端到端 GFV q13 支持。
- Velox 通用 `IndexLookupJoinNode` 要求右侧 indexed `TableScanNode`，支持 INNER/LEFT；它本身并未实现 Flink `TemporalTableSourceSpec`、同步/异步 connector lookup、cache/retry、处理时间语义或 upsert materialize。
- 真正的 GFV 映射需要显式定义 lookup key 提取、source provider 调用、剩余 calc、左侧 RowKind、异步顺序/timeout、cache 生命周期、可选 keyed 撤回状态与 checkpoint 契约。这些是设计缺口，不是已验证能力。

## 易混淆点

- `stream-exec-lookup-join` 不是 `stream-exec-temporal-join`。后者是另一个 ExecNode，其 row-time 路径创建 `TemporalRowTimeJoinOperator`。仅出现 `FOR SYSTEM_TIME AS OF` 不能证明选择了哪个物理实现。
- LookupJoin 不是带右侧流状态的 regular 双流 join，`upsertMaterialize` 也不会把它变成事件时间 WindowJoin 或 IntervalJoin。
- `ALLOW_UNORDERED` 描述异步结果顺序，不代表允许无序 changelog 语义。
- 本地缺少 q13 与 Velox 存在 `IndexLookupJoinNode`，都不能被改写成“q13 已规划且 GFV 已验证”。

## 源码索引

- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalLookupJoinRule.scala` — `StreamPhysicalLookupJoinRule#doTransform`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalLookupJoin.scala` — `StreamPhysicalLookupJoin#translateToExecNode`、`#requireWatermark`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLookupJoin.java` — `StreamExecLookupJoin#translateToPlanInternal`、`#createSyncLookupJoinWithState`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecLookupJoin.java` — `CommonExecLookupJoin#createJoinTransformation`、`#createSyncLookupJoinFunction`、`#validate`
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/utils/LookupJoinUtil.java` — `AsyncLookupOptions#AsyncLookupOptions`、`RetryLookupOptions#fromJoinHint`、`LookupJoinUtil#getMergedAsyncOptions`
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/codegen/LookupJoinCodeGenerator.scala` — `LookupJoinCodeGenerator#generateSyncLookupFunction` 及左侧 `RowKind` 保留
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/LookupJoinRunner.java` — `LookupJoinRunner#processElement`、`#padNullForLeftJoin`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/AsyncLookupJoinRunner.java` — `AsyncLookupJoinRunner#asyncInvoke`
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/join/lookup/KeyedLookupJoinWrapper.java` — `KeyedLookupJoinWrapper#open`、`#processElement`
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java` — `ExecutionConfigOptions` 的 async lookup 与 state TTL 配置
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecTemporalJoin.java` — `StreamExecTemporalJoin#createJoinOperator`，用于区分 row-time 路径
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` — `StatefulPlanner#transformStatefulOperators`
- `repos/velox/velox/core/PlanNode.h` — `IndexLookupJoinNode#IndexLookupJoinNode`、`#isSupported`
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java` — `NexmarkTest#executeQuery` 及其有限的 q13 注释
