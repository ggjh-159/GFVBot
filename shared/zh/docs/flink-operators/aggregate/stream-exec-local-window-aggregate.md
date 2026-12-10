# StreamExecLocalWindowAggregate

范围：Apache Flink `release-1.19.3`，对应 1.19.3 版本线。这是 TVF WindowAggregate 由 planner 生成的 P1 物理计划变体，不是独立的 SQL 算子；元数据 `version = 1`，最低 plan/state 版本均为 1.15。

## 名称与层次

| 层次 | 名称 |
| --- | --- |
| 来源 | `StreamPhysicalWindowAggregate` 位于 `StreamPhysicalExchange` 之上，由 `TwoStageOptimizedWindowAggregateRule` 改写 |
| 物理 RelNode | `StreamPhysicalLocalWindowAggregate`，是全局 shuffle 前的 stage 1 |
| ExecNode | `StreamExecLocalWindowAggregate`，序列化名 `stream-exec-local-window-aggregate` |
| Transformation | `local-window-aggregate` |
| Runtime | 带 `RecordsWindowBuffer` 和 `LocalAggCombiner` 的 `LocalSlicingWindowAggOperator` |
| 必需配对节点 | `StreamPhysicalGlobalWindowAggregate` / `StreamExecGlobalWindowAggregate` |

## 作用与 changelog

- 按 group key 和互不重叠的 slice end 划分输入，在全局 shuffle 前预聚合每个 key/slice，以减少网络传输和全局状态工作。
- 其行类型包含透传的 group key、partial accumulator，以及末尾的 `slice_end` 或 `window_end` 字段；不暴露查询最终的 window property。
- 输出是供下游 merge 的 partial accumulator 行，不是用户可见的最终查询结果。把它直接当作最终 COUNT/AVG 结果是错误的。
- 上游 local operator 只支持 event-time。Processing-time 必须在单节点内物化，SESSION 也没有基于 slicing 的两阶段路径。

## 参数与配置

| 字段或配置 | 含义 |
| --- | --- |
| `grouping` | 作为 local group key 透传的原始输入字段下标 |
| `aggCalls` | 转为 partial accumulator 语义的原始调用 |
| `windowing` | 原始 slicing strategy 和 rowtime 字段 |
| `needRetraction` | 在生成的 local namespace handler 中启用 retraction |
| `table.local-time-zone` | 用于创建 assigner 并确定 watermark flush 边界 |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` 阻止改写；`AUTO`/`TWO_PHASE` 只允许其他谓词继续决定 |
| 分布与聚合元数据 | 输入不满足所需分布、所有调用支持 partial merge 是必需条件，但它们不是 SQL 配置项 |

## Flink 实现

### 生成规则与 translate

1. `TwoStageOptimizedWindowAggregateRule#matches` 要求 WindowAggregate/Exchange 模式、event-time、非 SESSION、非 `ONE_PHASE`、所有调用支持 partial merge，且输入尚未满足分布。
2. `onMatch` 在 exchange 前创建 local 节点，在其后创建 global 节点。Global grouping 下标变为 `0..grouping.length-1`，local 的 end 字段成为 global 的 slice/window 输入。
3. `StreamPhysicalLocalWindowAggregate#deriveRowType` 使用非 state-backend data view 推导 accumulator 行类型。`translateToExecNode` 创建序列化 ExecNode。
4. `StreamExecLocalWindowAggregate#translateToPlanInternal` 要求 `SliceAssigner`，推导面向堆内存的 accumulator 元数据，生成 `LocalWindowAggsHandler`，并使用完整窗口 operator 一半的 managed-memory ratio。

### Buffer、watermark、checkpoint 与 merge

- Handler 启用 `accumulate` 和 `merge`；`RecordsWindowBuffer.LocalFactory` 安装 `LocalAggCombiner`，在内存中合并相同 key/slice 的记录。
- `LocalSlicingWindowAggOperator#processElement` 提取 key、分配 slice end，并把行加入 buffer；buffer 容量不足时也可提前输出。
- `processWatermark` 推进 buffer 进度并 flush 符合条件的 partial accumulator，然后转发 watermark。它不注册 per-window timer，也不持有 keyed window state。
- `prepareSnapshotPreBarrier` 在 checkpoint barrier 前 flush 内存 buffer。该 buffer 不能替代 checkpointed keyed state。
- Local merge 只是 stage 1。要得到正确最终结果，global operator 必须把 partial accumulator 合并到状态；对于 shared-slice 窗口，还要把 slice 合并为最终窗口。

## Nexmark 证据与不绑定原则

本地没有 EXPLAIN JSON 或文本把任何 Nexmark 查询绑定到此节点。SQL 只能描述上游规则的可能输入。

| SQL 文件 | 安全结论 |
| --- | --- |
| `q5.sql` | 包含两个 event-time HOP COUNT 分支，但每个分支仍需 mergeability 和 distribution 证明；不声称绑定了 local 节点 |
| `q7.sql` | 包含 event-time TUMBLE MAX，只是可能的形状，不是选择两阶段的证明 |
| `q8.sql` | 包含两个 event-time TUMBLE grouping 分支且无显式聚合调用；不能假定符合资格或生成节点 |
| `q12.sql` | 使用 `PROCTIME()`，明确不符合此优化条件 |
| `q11.sql` | 使用 legacy SESSION，既不是该 TVF 路径，也不是合格的 slicing 改写 |

上述文件都位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。将某查询写成案例前，必须使用真实 DDL/配置运行 EXPLAIN，并看到相邻的 `LocalWindowAggregate` 与 `GlobalWindowAggregate`。

## GFV 映射与本地边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLocalWindowAggregate.java` 的 `StreamExecLocalWindowAggregate#translateToPlanInternal` 构造 `StreamWindowAggregationNode`，设置 `isLocalAgg = true`、内部 `localAgg` 为 null，window-property 下标为 `-1`。
- 它使用 `GlutenOneInputOperator`，而不是上游 `LocalSlicingWindowAggOperator`。嵌套 aggregation 使用 `AggregateStep.SINGLE`，所以该结构映射本身不能证明 partial/final accumulator 语义。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` 的 `StatefulPlanner#transformStreamWindowAggregationOperator` 在 `isLocalAgg` 为 true 时选择 native `LocalWindowAggregator`。
- `repos/velox/velox/experimental/stateful/LocalWindowAggregator.cpp` 的 `LocalWindowAggregator#advance/#processWatermarkInternal` 按 key/slice 缓冲，并在 watermark flush 时附加 slice end；其 header 中 time-zone shift 仍为 TODO。
- 该 native 类中看不到 local pre-barrier flush，`GlutenOneInputOperator#prepareSnapshotPreBarrier` 也只委托给 superclass。没有专项测试时，不能声称与上游 checkpoint flush 等价。
- 本地 GFV 树有 shadow ExecNode 代码，但没有查询计划证明两阶段规则触发。不得把它描述成每个 Nexmark 查询都使用的优化。

## 易混淆点

- LocalWindowAggregate 既不是 q4 用户手写嵌套聚合的 local 半部分，也不是 LocalGroupAggregate。
- Slicing 与 local/global 是可同时讨论的独立优化，不是同义词。
- q12 的 processing-time TUMBLE 仍是 WindowAggregate 候选，但不是 local/global 案例。
- 其他节点中名为 `localAgg` 的 native 字段，不能证明存在独立的 local ExecNode。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`，`TwoStageOptimizedWindowAggregateRule#matches/#onMatch`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalLocalWindowAggregate.scala`，`StreamPhysicalLocalWindowAggregate#deriveRowType/#translateToExecNode`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecLocalWindowAggregate.java`，`StreamExecLocalWindowAggregate#translateToPlanInternal/#createAggsHandler`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/LocalSlicingWindowAggOperator.java`，`LocalSlicingWindowAggOperator#processElement/#processWatermark/#prepareSnapshotPreBarrier`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`，`GlutenOneInputOperator#prepareSnapshotPreBarrier/#processWatermark`。
- `repos/velox/velox/experimental/stateful/LocalWindowAggregator.h`，`LocalWindowAggregator#processWatermark`。
