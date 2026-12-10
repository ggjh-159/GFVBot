# StreamExecGlobalWindowAggregate

范围：Apache Flink `release-1.19.3`，对应 1.19.3 版本线。这是 TVF WindowAggregate 由 planner 生成的 P1 物理计划变体的第二阶段，不是独立 SQL 算子；元数据 `version = 1`，最低 plan/state 版本均为 1.15。

## 名称与层次

| 层次 | 名称 |
| --- | --- |
| 来源 | `TwoStageOptimizedWindowAggregateRule` 作用于 Exchange 之上的 WindowAggregate |
| 物理 RelNode | `StreamPhysicalGlobalWindowAggregate`，位于 local aggregation 和全局分布之后 |
| ExecNode | `StreamExecGlobalWindowAggregate`，序列化名 `stream-exec-global-window-aggregate` |
| Transformation | `global-window-aggregate` |
| Runtime | 由 `WindowAggOperatorBuilder#globalAggregate` 构造的 TVF `WindowAggOperator` |
| 必需输入 | 带 slice/window end 的 local window partial accumulator，而不是原始数据行 |

## 作用与 changelog

- 把 local partial accumulator 合并到 keyed global window state，并产生原 WindowAggregate 的结果 schema 和 property。
- Global grouping 指向 local 输出中位于前部的 key 字段；`localAggInputRowType` 保存重新生成聚合 handler 所需的原始输入 schema。
- 对 HOP/CUMULATE，global 阶段还要把 shared slice 合并成最终窗口。对 TUMBLE，一个 slice 可以直接代表窗口。
- 正常最终输出在窗口触发时为 `INSERT`。Local accumulator 行是内部数据，不能作为带更新的用户结果暴露。

## 参数与配置

| 字段或配置 | 含义 |
| --- | --- |
| `grouping` | Local-output key 下标，通常是规则产生的连续前缀 |
| `aggCalls` | 用于构造 merge handler 的原始聚合调用 |
| `windowing` | 指向 local slice/window end 的 `SliceAttachedWindowingStrategy` 或 `WindowAttachedWindowingStrategy` |
| `namedWindowProperties` | 最终输出的 window property |
| `localAggInputRowType` | Local aggregate 的原始输入行类型，生成 handler 时必需 |
| `needRetraction` | 传入生成聚合元数据的 retraction 需求 |
| `table.local-time-zone` | 窗口/slice 边界及触发时间处理 |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` 阻止该节点对生成；其他值不保证生成 |

## Flink 实现

### 生成规则与 translate

1. `TwoStageOptimizedWindowAggregateRule#matches` 在创建节点对之前，强制要求 event-time、非 SESSION、支持 partial merge、非 `ONE_PHASE`，且输入分布不满足要求。
2. `onMatch` 把 local aggregation 放在所需 exchange 前，为 time-attribute 输入选择 `SliceAttachedWindowingStrategy`，为 attached window 选择 `WindowAttachedWindowingStrategy`，再创建 global 节点。
3. `StreamPhysicalGlobalWindowAggregate#translateToExecNode` 同时传入最终输出类型和 `inputRowTypeOfLocalAgg`。其合法性检查拒绝无关的 windowing strategy。
4. `StreamExecGlobalWindowAggregate#translateToPlanInternal` 要求 `SliceAssigner`，分别推导 local/global accumulator 元数据，并构造 keyed one-input transformation。

### 状态、timer、checkpoint 与 merge

- Translate 创建三个生成的 handler：`LocalWindowAggsHandler` 合并 local 内存 accumulator，`GlobalWindowAggsHandler` 把一个 local accumulator 合并进状态，`StateWindowAggsHandler` 把状态 slice 合并为最终窗口。
- `WindowAggOperatorBuilder#globalAggregate` 安装 `GlobalAggCombiner`；其 slicing build 仍根据 assigner 选择 shared 或 unshared processor。
- `WindowAggOperator#processWatermark` 推进 event-time 缓冲工作，timer 调用 `onTimer` 触发并清理最终窗口。Processing-time 不会经该规则进入两阶段计划。
- `prepareSnapshotPreBarrier` flush processor buffer；keyed accumulator state 和 timer 会纳入 checkpoint，`snapshotState` 保存、`initializeState` 恢复 operator 的 watermark union-list state。
- Global aggregation 不是简单对 local 输出再写一个 SQL `GROUP BY`。AVG 等函数及 shared-slice HOP 都需要能识别 accumulator 的 handler 和 namespace 语义。

## Nexmark 证据与不绑定原则

本地没有 EXPLAIN 产物证明任何查询生成 `GlobalWindowAggregate`。SQL 是必要但不充分的证据。

| SQL 文件 | 安全结论 |
| --- | --- |
| `q5.sql` | 两个 event-time HOP COUNT 分支具有可能的窗口形状，但实际 global 节点、shared-slice merge 和 exchange 位置都需 EXPLAIN |
| `q7.sql` | Event-time TUMBLE MAX 只是可能的输入形状，不声称绑定两阶段节点 |
| `q8.sql` | 两个 event-time TUMBLE grouping 分支没有显式聚合调用；不能推断生成 global aggregate |
| `q12.sql` | 基于 `PROCTIME()` 的 processing-time TUMBLE 被 `TwoStageOptimizedWindowAggregateRule#matches` 排除，不是 global 优化案例 |
| `q11.sql` | Legacy SESSION 使用 GroupWindowAggregate，且 SESSION 被此 TVF 改写明确排除 |

文件位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`。只有 EXPLAIN 含 local/global 节点对且配置满足规则时才能绑定案例；绝不能声称每个 Nexmark 查询都生成这些节点。

## GFV 映射与本地边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGlobalWindowAggregate.java` 的 `StreamExecGlobalWindowAggregate#translateToPlanInternal` 创建带内部 `localAgg` 的 `StreamWindowAggregationNode` 和 GFV `WindowAggOperator`。
- 两个嵌套 aggregation 对象都使用 `AggregateStep.SINGLE`；shadow translation 没有实例化上游的三个生成 merge handler。结构对应不等于 partial/global merge 行为等价。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` 的 `StatefulPlanner#transformStreamWindowAggregationOperator` 为 event-time 输入创建带 local operator 的 native `WindowAggregator`。
- `repos/velox/velox/experimental/stateful/WindowAggregator.cpp` 的 `WindowAggregator#processWatermarkInternal/#onTimer` 把 flush 的 local 输出与 window state 合并，并输出/清理结果。
- 该类中的 `sliceStateMergeTarget` 仍是 TODO，并原样返回参数。因此，包括任何 q5 绑定在内的 shared-slice HOP 正确性都需要专门证据，不能靠推断。
- GFV `WindowAggOperator#initializeState` 注册 `window-aggs` 和 native RocksDB 参数，但这不同于上游 watermark-state 恢复。`GlutenOneInputOperator#snapshotState` 调用 native snapshot 支持；checkpoint 语义等价仍待测试。
- 本地没有计划/配置证据把 q5/q7/q8/q12 连接到该 shadow 节点；q12 甚至在考虑 GFV 限制前就已被规则排除。

## 易混淆点

- GlobalWindowAggregate 合并窗口 accumulator；GlobalGroupAggregate 合并非窗口分组 accumulator。
- Global 不会重读原始输入，脱离 local 输出 schema 就无法理解它。
- WindowAggregate 内部的 slicing merge 与跨 exchange 的 local/global merge 解决不同问题。
- q12 是 processing-time，q11 是 legacy SESSION；二者都不能证明该优化。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`，`TwoStageOptimizedWindowAggregateRule#matches/#onMatch`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGlobalWindowAggregate.scala`，`StreamPhysicalGlobalWindowAggregate#isValid/#translateToExecNode`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGlobalWindowAggregate.java`，`StreamExecGlobalWindowAggregate#translateToPlanInternal/#createAggsHandler`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/WindowAggOperatorBuilder.java`，`WindowAggOperatorBuilder#globalAggregate/#buildSlicingWindowProcessor`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/common/WindowAggOperator.java`，`WindowAggOperator#processWatermark/#onTimer/#prepareSnapshotPreBarrier/#snapshotState/#initializeState`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/WindowAggOperator.java`，`WindowAggOperator#initializeState`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`，`GlutenOneInputOperator#snapshotState`。
