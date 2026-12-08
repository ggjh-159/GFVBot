# StreamExecWindowAggregate

范围：Apache Flink `release-1.19.3`，对应 1.19.3 版本线。本页属于 window TVF 家族，不属于 legacy GROUP WINDOW 家族；元数据 `version = 1`，最低 plan/state 版本均为 1.15。

## 名称与层次

| 层次 | 名称 |
| --- | --- |
| SQL/逻辑层 | `TUMBLE`、`HOP`、`CUMULATE` 或 TVF `SESSION` 后接 grouping，并携带 TVF window 元数据 |
| 物理 RelNode | `StreamPhysicalWindowAggregate`，由 `FlinkLogicalAggregate` 派生 |
| ExecNode | `StreamExecWindowAggregate`，序列化名 `stream-exec-window-aggregate` |
| Transformation | `window-aggregate` |
| Runtime | 由 `WindowAggOperatorBuilder` 构造的 `WindowAggOperator`，使用 slicing 或 unslicing processor |
| 优化相关节点 | 独立的 LocalWindowAggregate 与 GlobalWindowAggregate，仅在 planner 改写后出现 |

## 作用与 changelog

- 将行分配到窗口，按 key/window namespace 维护聚合状态，并按需附加 `window_start`、`window_end` 或 `window_time` 属性。
- 正常 TVF 结果在窗口触发时输出 `INSERT`，不是无界、带 retraction 的 `GROUP BY` 结果。
- 上游 TVF `WindowAggOperator` 不支持 early firing 或 late firing；其最后一个关联窗口已触发的迟到行会被丢弃。
- `needRetraction` 控制聚合输入处理，但不表示 TVF 窗口关闭后还会重复输出更新结果。

## 参数与配置

| 字段或配置 | 含义 |
| --- | --- |
| `grouping` | 非窗口 grouping 字段下标，也是 keyed-state selector |
| `aggCalls` | 在 window namespace 中求值的聚合调用 |
| `windowing` | Window spec、time-attribute 类型及 time/slice 字段下标 |
| `namedWindowProperties` | 输出 window property 及其字段名 |
| `needRetraction` | 生成的聚合 handler 是否需要 retraction 支持 |
| `table.local-time-zone` | 用于 `TIMESTAMP_LTZ` 窗口边界偏移；持久化到 ExecNode 元数据 |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` 禁止 local/global 窗口改写；`AUTO`/`TWO_PHASE` 仅保留候选资格 |
| Watermark DDL/策略 | 推进 event-time 窗口所必需；processing-time 窗口改用 processing-time timer |

## Flink 实现

### 规则与 translate

1. `StreamPhysicalWindowAggregateRule#matches` 要求 simple grouping、无 Python 聚合，并满足 `WindowUtil#isValidWindowAggregate`。
2. `convert` 将 window start/end/time 列与普通 grouping key 分离。`buildWindowAggregateNode` 创建 `WindowAttachedWindowingStrategy`；`buildCalcProjection` 恢复原字段顺序。
3. `PullUpWindowTableFunctionIntoWindowAggregateRule#onMatch` 可消除中间的 Calc/window-TVF 结构，并重映射 grouping、聚合参数和 FILTER 下标。
4. `StreamPhysicalWindowAggregate#translateToExecNode` 检查 emit 配置，并把 `AggregateUtil#needRetraction` 传给 ExecNode。仅 rowtime windowing 的 `requireWatermark` 为 true。
5. `StreamExecWindowAggregate#translateToPlanInternal` 创建 assigner、推导 accumulator 类型、生成 namespace handler、构造 operator，并设置 transformation 的 key selector/type。

### 状态、timer、checkpoint 与 local/global merge

- `createAggsHandler` 按需启用 accumulate 和 retract。对 shared-slice 或 unaligned 窗口启用 merge；aligned 窗口使用 `Long` slice-end namespace，unaligned 窗口使用 `TimeWindow`。
- `WindowAggOperatorBuilder#buildSlicingWindowProcessor` 为 HOP/CUMULATE 选择 shared-slice processor，为 TUMBLE 选择 unshared-slice processor，并安装聚合 combiner。
- `WindowAggOperator#processWatermark` 推进 event-time 进度；processing-time 窗口由 `onProcessingTime` 推进。`onTimer` 触发并清理 keyed window。
- Slicing processor 在 managed memory 中缓冲，并刷入 keyed window state；`UnsliceWindowAggProcessor` 直接更新 keyed window state。`prepareSnapshotPreBarrier` 调用 processor 的 checkpoint 准备；`snapshotState` 保存、`initializeState` 恢复 union-list watermark 状态。
- `TwoStageOptimizedWindowAggregateRule#matches` 要求 rowtime、非 SESSION、支持 partial merge、非 `ONE_PHASE`，且 exchange 前分布不满足要求；它没有分组聚合规则中的 mini-batch 前置条件。
- 该规则把一个 WindowAggregate 替换为 local partial slice、hash exchange 和 global merge。计划中只看到 `StreamExecWindowAggregate`，说明显示出的计划没有保留这次改写。

## Nexmark 案例：SQL 事实与物理证明

SQL 位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`；该目录没有对应的 EXPLAIN 输出。

| 查询 | SQL 层窗口事实 |
| --- | --- |
| `q5.sql` | 两个基于 `bid.dateTime` 的 event-time HOP 分支，size 10 s、slide 2 s，各有一个 `COUNT(*)`；外层 `MAX(num)` 是独立的非窗口聚合 |
| `q7.sql` | 一个基于 `bid.dateTime` 的 event-time 10 s TUMBLE，仅按 window bounds 分组，执行 `MAX(price)` |
| `q8.sql` | 两个 event-time 10 s TUMBLE 分支：person 按 id/name/window，auction 按 seller/window；SQL 中两者的聚合调用列表均为空 |
| `q12.sql` | 一个基于 `PROCTIME()` 的 10 s TUMBLE，按 bidder/window 做 `COUNT(*)`；属于 processing-time，不是 event-time |

只有结合实际 DDL 和配置运行 `EXPLAIN`，才能确认 `WindowAggregate` 或 local/global 变体、source reuse、Calc 位置及分布。q12 不是 local/global 优化案例。

## GFV 映射与本地边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowAggregate.java` 的 `StreamExecWindowAggregate#translateToPlanInternal` 构造 `AggregationNode(AggregateStep.SINGLE)`、`StreamWindowAggregationNode` 和 GFV `WindowAggOperator`。
- 其 event-time native plan 包含一个 local aggregation 对象；processing-time plan 把该对象置为 null。这个内部对象不能证明存在独立的 local/global ExecNode。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` 的 `StatefulPlanner#transformStreamWindowAggregationOperator` 把节点映射为 native `WindowAggregator` 或 `LocalWindowAggregator`。
- `repos/velox/velox/experimental/stateful/WindowAggregator.cpp` 的 `WindowAggregator#processWatermarkInternal/#onProcessingTime/#onTimer` 实现 native 缓冲、状态更新、timer 和输出；`sliceStateMergeTarget` 仍是原样返回输入的 TODO。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/WindowUtils.java` 的 `WindowUtils#extractWindowParameters` 要求 HOP size 是 slide 的整数倍，对 CUMULATE/SESSION 的 size/slide 提取则不完整。
- GFV `WindowAggOperator#initializeState` 注册 `window-aggs` 并初始化 native state，但它不是上游 builder/runtime。上游 watermark union-state 恢复和精确的迟到数据行为仍需单独验证。
- 本地没有计划证据证明 q5/q7/q8/q12 都生成该 shadow 节点，也不能证明它们以 Flink 等价结果执行。

## 易混淆点

- TVF WindowAggregate 与 legacy GroupWindowAggregate 的逻辑输入、规则和 runtime 均不同。
- HOP 状态 slicing 与把计划拆成 local/global 算子不是同一种优化。
- GFV 内部 local aggregation 对象不等于序列化的 `stream-exec-local-window-aggregate` 节点。
- Event-time `dateTime` 与 q12 的 `PROCTIME()` descriptor 有不同的进度和 timer 语义。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWindowAggregateRule.scala`，`StreamPhysicalWindowAggregateRule#matches/#convert/#buildCalcProjection`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWindowAggregate.scala`，`StreamPhysicalWindowAggregate#translateToExecNode/#requireWatermark`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWindowAggregate.java`，`StreamExecWindowAggregate#translateToPlanInternal/#createAggsHandler`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/window/WindowAggOperatorBuilder.java`，`WindowAggOperatorBuilder#build/#buildSlicingWindowProcessor`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/window/tvf/common/WindowAggOperator.java`，`WindowAggOperator#processWatermark/#onProcessingTime/#onTimer/#snapshotState/#initializeState/#prepareSnapshotPreBarrier`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedWindowAggregateRule.java`，`TwoStageOptimizedWindowAggregateRule#matches/#onMatch`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/WindowAggOperator.java`，`WindowAggOperator#initializeState`。
