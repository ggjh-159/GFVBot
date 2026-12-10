# StreamExecGroupAggregate

范围：Apache Flink `release-1.19.3`，对应 1.19.3 版本线。该序列化节点的 `version = 1`，最低 plan/state 版本均为 1.15。

## 名称与层次

| 层次 | 名称 |
| --- | --- |
| SQL/逻辑层 | 非窗口 `GROUP BY`；不属于合法 TVF 窗口聚合时由 `FlinkLogicalAggregate` 表示 |
| 物理 RelNode | `StreamPhysicalGroupAggregate`；local/global 分组聚合是另外的类 |
| ExecNode | `StreamExecGroupAggregate`，序列化名 `stream-exec-group-aggregate` |
| Transformation | `group-aggregate` |
| Runtime | `KeyedProcessOperator<GroupAggFunction>`；启用 mini-batch 时为 `KeyedMapBundleOperator<MiniBatchGroupAggFunction>` |

## 作用与 changelog

- 在无界流上为每个 grouping key 维护一个持续变化的结果；空 grouping 产生一个全局结果。
- 新 key 输出 `INSERT`。已有 key 的结果变化时输出 `UPDATE_AFTER`；仅在下游规划要求时先输出 `UPDATE_BEFORE`。
- 未启用 state TTL 时可抑制新旧值相等的输出。retraction 使 key 的记录数归零时，runtime 输出 `DELETE` 并清理状态。
- 输入 retraction 与每个聚合调用的 retraction 需求由 planner 推导，不能只凭 SQL 文本断定。

## 参数与配置

| 字段或配置 | 含义 |
| --- | --- |
| `grouping` | 作为 key 和状态选择器的输入字段下标 |
| `aggCalls` | Calcite 聚合调用，包含参数、DISTINCT 和 FILTER 元数据 |
| `aggCallNeedRetractions` | 每个调用是否生成 retract 代码的标志 |
| `generateUpdateBefore` | 输出是否必须包含 `UPDATE_BEFORE` |
| `needRetraction` | 当前节点是否消费带 retraction 的输入 |
| `state` / `stateMetadataList` | 持久化状态元数据；ExecNode 元数据中的名称是 `groupAggregateState` |
| `table.exec.mini-batch.enabled` | 选择 bundle runtime，而不是逐行处理 |
| `table.exec.mini-batch.size`、`table.exec.mini-batch.allow-latency` | 限制 mini-batch 大小及触发延迟 |
| `table.exec.state.ttl` | 空闲状态保留时间；0 表示不清理 |
| `table.optimizer.agg-phase-strategy` | `ONE_PHASE` 禁止独立的 local/global 分组聚合优化；`AUTO`、`TWO_PHASE` 允许该优化 |

## Flink 实现

### 生成规则与 translate

1. `StreamPhysicalGroupAggregateRule#matches` 接受 simple、非 Python、非窗口聚合；`convert` 要求按 grouping key 做 hash 分布，全局聚合则要求 singleton 分布。
2. `StreamPhysicalGroupAggregate#translateToExecNode` 推导 `aggCallNeedRetractions`、`generateUpdateBefore`、`needRetraction` 和可选 state-TTL hint，再创建 ExecNode。
3. `StreamExecGroupAggregate#translateToPlanInternal` 构造生成的 `AggsHandleFunction` 和结果 equaliser，设置 `RowDataKeySelector`，并创建 one-input transformation。
4. 未启用 mini-batch 时构造 `GroupAggFunction`；启用后构造 `MiniBatchGroupAggFunction` 和 `MinibatchUtil#createMiniBatchTrigger`。

### 状态、时间、checkpoint 与 merge

- `GroupAggFunction#open` 创建名为 `accState` 的 keyed `ValueState<RowData>`，可按需配置 TTL，并建立 per-key state data view。`processElement` 执行 accumulate/retract 并输出 changelog。
- `MiniBatchGroupAggFunction#addInput` 将输入深拷贝到内存中的 per-key bundle；`finishBundle` 对每个 key 的每个 bundle 更新一次同类 keyed accumulator 状态。
- 该节点不要求 watermark，也没有 event-time 窗口 timer。State TTL 依赖 state backend，而不是 window-end timer。
- Accumulator `ValueState` 和注册的 data view 由所属 keyed operator/state backend 快照。Mini-batch 缓冲改变延迟，不改变持久化聚合状态的契约。
- `TwoStageOptimizedAggregateRule#matches` 还要求启用 mini-batch、非 `ONE_PHASE`、所有调用支持 partial merge，且输入分布不满足要求。`onMatch` 创建独立的 local/global 分组节点；该改写不是由本 ExecNode 完成的。

## Nexmark 案例：SQL 事实与物理证明

以下均为 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` 下的 SQL 层候选事实，并不是保存下来的 EXPLAIN 结果。

| 查询 | SQL 能确定的内容 |
| --- | --- |
| `q4.sql` | 两层聚合：内层按 auction id/category 做 `MAX(price)`，外层按 category 做 `AVG(final)` |
| `q5.sql` | 外层按 window start/end 做非窗口 `MAX(num)`；两个 HOP 分支属于 WindowAggregate |
| `q15.sql` | 按 day 恰好 12 个调用：4 个 bid 计数、4 个 bidder `COUNT(DISTINCT)`、4 个 auction `COUNT(DISTINCT)`；其中 9 个带 FILTER |
| `q16.sql` | 按 channel/day 恰好 13 个调用：与 q15 相同的 12 个，加 `MAX(DATE_FORMAT(dateTime, 'HH:mm'))`；`minute` 不是 grouping key |
| `q17.sql` | 按 auction/day 恰好 8 个调用：4 个 COUNT（其中 3 个带 FILTER），另有 MIN、MAX、AVG、SUM |

应使用实际 catalog、DDL、hint 和配置运行 `EXPLAIN`，确认 `GroupAggregate`、`LocalGroupAggregate`、`GlobalGroupAggregate`、distinct 改写和 exchange 位置。尤其不能把 q4 用户手写的两层聚合等同于 local/global 优化。

## GFV 映射与本地边界

- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java` 的 `StreamExecGroupAggregate#translateToPlanInternal` 用 `GroupAggsHandlerNode -> GroupAggregationNode -> GlutenOneInputOperator` 替代生成的 Java runtime，并设置 grouping-key selector。该 shadow 代码计算出的 aggregate 列表并未传入 `GroupAggsHandlerNode`。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp` 的 `StatefulPlanner#transformGroupAggregationOperator` 将该聚合包装为 `StreamKeyedOperator`。
- 同一文件的 `StatefulPlanner#transformOperator` 使用明确标为不完整的 `AggsHandleFunction` 构造 `GroupAggregator`，且不处理 state retention。native header 中 accumulator/value 方法仍是 stub，因此存在映射不等于具备语义覆盖。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/AggregateCallConverter.java` 的 `AggregateCallConverter#toAggregate` 传递 DISTINCT 标志，但没有把 `filterArg` 转成 Velox aggregate mask。没有经过验证的改写和结果测试，不能声称 FILTER COUNT 语义等价。
- shadow translation 虽计算 state TTL 供告警使用，却没有实例化上游 `GroupAggFunction`；不能自动把上游 TTL、mini-batch 和 changelog 行为归给 GFV。
- 本地没有 EXPLAIN 产物把 q4/q5/q15/q16/q17 绑定到该 shadow 节点，嵌套 SQL 聚合也不能证明 GFV 执行了 local/global。

## 易混淆点

- Mini-batch 是行缓冲；local/global 是还需额外条件的 planner 改写。
- `StreamExecGroupAggregate` 不是 TVF 窗口聚合，也不是 `StreamExecGroupWindowAggregate`。
- `DATE_FORMAT(..., 'yyyy-MM-dd')` 只是普通 grouping 表达式，不构成窗口。
- q16 是 13 个聚合调用，不是 12；q15 是 12 个，q17 是包含 3 个 FILTER COUNT 在内的 8 个。

## 源码索引

- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalGroupAggregateRule.scala`，`StreamPhysicalGroupAggregateRule#matches/#convert`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalGroupAggregate.scala`，`StreamPhysicalGroupAggregate#translateToExecNode`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecGroupAggregate.java`，`StreamExecGroupAggregate#translateToPlanInternal`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/GroupAggFunction.java`，`GroupAggFunction#open/#processElement`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/aggregate/MiniBatchGroupAggFunction.java`，`MiniBatchGroupAggFunction#addInput/#finishBundle`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/TwoStageOptimizedAggregateRule.scala`，`TwoStageOptimizedAggregateRule#matches/#onMatch`。
- `apache/flink@release-1.19.3`：`flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/OptimizerConfigOptions.java`，`OptimizerConfigOptions#TABLE_OPTIMIZER_AGG_PHASE_STRATEGY`。
- `repos/velox/velox/experimental/stateful/agg/AggsHandleFunction.h`，`AggsHandleFunction#createAccumulators/#getValue`。
