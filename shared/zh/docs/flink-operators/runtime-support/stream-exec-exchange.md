# StreamExecExchange：流式分布变更与网络分区

> Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准。GFV 结论只来自当前本地源码；本地 `gluten-flink/pom.xml` 声明 Flink 1.19.2，因此 GFV 小节不是 1.19.3 兼容性证明。

## 名称与层次

| 层次 | 名称与职责 |
|---|---|
| SQL/逻辑语义 | SQL 本身没有 `EXCHANGE` 关键字；优化器为满足 join、聚合、rank、sink 等输入分布要求而插入 Exchange。 |
| 流式物理 RelNode | `StreamPhysicalExchange`，继承 `CommonPhysicalExchange`，携带 `FlinkRelDistribution`。 |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecExchange`，继承 `CommonExecExchange`，JSON 名为 `stream-exec-exchange`。 |
| 官方 runtime | 不是普通处理函数：`StreamExecExchange` 生成 `PartitionTransformation`，再由 `PartitionTransformationTranslator` 变成 StreamGraph 虚拟分区节点和网络边。 |
| GFV runtime | 满足特定 HASH 条件时，在 PartitionTransformation 前增加 `GlutenOneInputOperator`，由 Velox 计算目标分区，再经 `GlutenKeyGroupStreamPartitioner` 选 channel。 |

**SQL 可确定**join key、group key、分区写入等逻辑需求；**不能仅凭 SQL 确定**是否已有分布可满足要求、是否插入 Exchange、hash keys、单点并行度或最终 channel 数。必须结合 `EXPLAIN`、输入/下游并行度和编译后的 Transformation/StreamGraph；本页不为 Nexmark 查询写死 Exchange 位置。

## 特有参数

| 字段/方法 | 必填/默认 | 含义 |
|---|---|---|
| `InputProperty.requiredDistribution` | 必填，由 physical distribution 转换 | ExecNode 真正消费的参数；本页不使用普通算子的 `InputProperty.DEFAULT`。 |
| `HashDistribution#getKeys` | HASH 时必填，至少一个字段 | 输入 RowType 的零基字段下标； planner 源码仍留有“去除重复 keys”的 TODO。 |
| `SINGLETON_DISTRIBUTION` | SINGLETON 时固定 | 使用 `GlobalPartitioner`，PartitionTransformation 并行度设为 1。 |
| `DEFAULT_LOWER_BOUND_MAX_PARALLELISM` | HASH partitioner 构造时固定传入 | 是 key-group 最大并行度下界，不是当前任务并行度，也不是 Velox 的 `numPartitions`。 |
| `ExecutionConfig.PARALLELISM_DEFAULT` | 官方 HASH 分支使用，值 -1 | 表示 PartitionTransformation 未固定具体并行度；不要解释成“并行度永远是 -1 个 task”。 |

## 作用、输入输出与 changelog

Exchange 消费一个 RowData 流并按所需分布重新路由，不增加、删除或计算字段，输出 RowType 与输入相同。记录 RowKind 原样随记录走；Exchange 不做 upsert 去重、乱序修复或 changelog normalize。

SINGLETON 把所有记录送到一个目标；HASH 让同一组 hash key 进入确定的分区，以满足键语义。是否因此产生网络传输还受上下游 chain、并行度和 StreamGraph 边类型影响，不能把计划中的一个 Exchange 机械等同于一次独立的 Task。

## Flink 1.19.3 实现

1. `FlinkExpandConversionRule#satisfyDistribution` 在输入分布不满足要求时创建 `StreamPhysicalExchange`，同时保留修改/更新 kind traits 并清空不再成立的 collation；流式物理目录没有单独的 `StreamPhysicalExchangeRule`。
2. `CommonPhysicalExchange#getRequiredDistribution` 把 Calcite distribution 转为 `InputProperty`；空 hash keys 会转成 SINGLETON。
3. `StreamPhysicalExchange#translateToExecNode` 用上述 required distribution 创建 `StreamExecExchange`。
4. `StreamExecExchange#translateToPlanInternal` 仅实现两类：SINGLETON 使用 `GlobalPartitioner` 且 parallelism=1；HASH 用 `KeySelectorUtil#getRowDataSelector` 生成 selector，并构造 `KeyGroupStreamPartitioner`，parallelism 使用默认值 -1。
5. 最终生成 `PartitionTransformation`，填写 exchange metadata 和输出类型。`PartitionTransformationTranslator#translateInternal` 调 `StreamGraph#addVirtualPartitionNode`，证明它不是另起一个用户处理 operator。
6. Exchange 自身无 keyed/operator state、watermark generator 或 timer。watermark、checkpoint barrier 和反压沿流运行时边传播/协调，状态恢复的关键是具体上下游算子及 partitioner 的 rescale 语义，而不是 Exchange 保存一份数据状态。

## Nexmark 本地案例：计划与并行度验证

- 本地全部查询共用 `ddl_gen.sql`/`ddl_kafka.sql` 和视图；join、group aggregate、window、rank、动态分区 sink 都可能提出分布要求，但“提出逻辑需求”不等于计划一定出现 Exchange。
- q0/q1/q2/q10/q14/q21/q22 的表达式形状也不能用来断言“绝无 Exchange”，因为 sink 或后续改写仍可能改变分布；反之，含 GROUP BY/JOIN 的查询也可能复用已满足的分布。
- 正确用法是对目标 SQL 执行 `EXPLAIN`，检查 `Exchange(distribution=...)` 及相邻节点，再分别以并行度 1 和大于 1 验证 plan、分区数和输出/changelog。
- `NexmarkTest#setup` 固定 `env.setParallelism(1)`，所以现有全查询 UT 不是多通道 hash 路由或扩缩容验证；`NexmarkSourceFactoryTest` 的并行 split 测试也不等于 Exchange 测试。
- q10 的 filesystem 动态分区是本地 sink 例外；只有 `sink.shuffle-by-partition.enable` 等实际配置和优化结果才能决定是否多一层 hash Exchange。额外 q10_orc 的 datagen 路径还是 batch 特例，不能混入本页流式结论。

## GFV 映射与当前边界

1. 本地 shadow `StreamExecExchange#translateToPlanInternal` 保留 SINGLETON 的原生 `GlobalPartitioner`。只有 HASH 且**直接输入**是可转成 `OneInputTransformation`、其 operator 实现 `GlutenOperator` 时，才进入 Velox 分支。
2. 该分支构造 `HashPartitionFunctionSpec + LocalPartitionNode(REPARTITION) + StreamPartitionNode`，用翻译时的 `inputTransform.getParallelism()` 作为 `numPartitions`，增加名为 `exchange-hash` 的 `GlutenOneInputOperator`，随后仍创建 `PartitionTransformation`。
3. Velox `StatefulPlanner#transformStreamPartitionOperator` 创建 `stateful::StreamPartition`；`StreamPartition#advance` 按 RowVector 计算分区，并把 partition index 写入输出 `StreamRecord.key`。
4. Java 侧 `GlutenKeySelector#getKey` 直接读取 `StatefulRecord#getKey`，`GlutenKeyGroupStreamPartitioner#selectChannel` 把该值作为 channel。尽管类名含 KeyGroup，当前这条直通路径使用 Velox 已算好的目标分区；源码还保留“partition function 不使用 max parallelism”的 TODO。
5. 对 `OneInputTransformation` 中 operator 不是 GlutenOperator 的情况，HASH 回退到官方 `KeyGroupStreamPartitioner`；其他 distribution 类型在本 ExecNode 的 switch 中抛 `TableException`。HASH 分支在检查前还有 `OneInputTransformation` 强转，因此不能把 offload 当成任意输入 Transformation 形态的通用保证。
6. offloaded `numPartitions` 固定取翻译时输入并行度，不等于下游算子并行度或 key-group max parallelism。并行度变化、rescale、changelog 顺序和原生/GFV hash 一致性都需要专门测试，本地现有单并行度 Nexmark UT 不足以覆盖。

## 易混淆点与源码定位

- Exchange 是分布语义，Calc 是表达式语义，Sink 内主键 shuffle 是写入顺序保障；它们可能在计划上相邻，但不能互相替代。
- `PartitionTransformation`、StreamGraph 虚拟节点、Velox `LocalPartitionNode` 和 `StreamPartitionNode` 不是同一个对象；GFV 同时包含 Java 网络 partitioner 与 native 分区计算两层。
- `numPartitions`、`maxParallelism`、输入并行度、下游并行度必须分别核对。

Flink 仓库相对路径与方法：
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/FlinkExpandConversionRule.scala`：`FlinkExpandConversionRule#satisfyDistribution`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/common/CommonPhysicalExchange.scala`：`CommonPhysicalExchange#getRequiredDistribution`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalExchange.scala`：`StreamPhysicalExchange#translateToExecNode`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecExchange.java`：`StreamExecExchange#translateToPlanInternal`。
- `flink-streaming-java/src/main/java/org/apache/flink/streaming/runtime/translators/PartitionTransformationTranslator.java`：`PartitionTransformationTranslator#translateInternal`。

GFV 仓库相对路径与方法：
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecExchange.java`：`StreamExecExchange#translateToPlanInternal`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/streaming/runtime/partitioner/GlutenKeyGroupStreamPartitioner.java`：`#selectChannel`；同 runtime 下 `table/runtime/keyselector/GlutenKeySelector.java`：`GlutenKeySelector#getKey`。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`：`StatefulPlanner#transformStreamPartitionOperator`。
- `repos/velox/velox/experimental/stateful/StreamPartition.cpp`：`StreamPartition#advance/#pushToTask`。
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamPartitionNode.java` 与 `LocalPartitionNode.java`：计划字段契约。
- Nexmark UT：`repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`：`NexmarkTest#setup`；SQL 位于同级 resources 的 `nexmark/`。

相关文档：[Calc](../calc/stream-exec-calc.md)、[Sink](../source-sink/stream-exec-sink.md)、[WatermarkAssigner](stream-exec-watermark-assigner.md)、[计划改写](../../internals/plan-rewrite.md)。
