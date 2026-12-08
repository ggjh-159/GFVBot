# StreamExecSink：流式动态表写入

> Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准。GFV 结论只来自当前本地源码；本地 `gluten-flink/pom.xml` 声明 Flink 1.19.2，因此 GFV 小节不是 1.19.3 兼容性证明。

## 名称与层次

| 层次 | 名称与职责 |
|---|---|
| SQL/逻辑语义 | `INSERT INTO`/`EXECUTE STATEMENT SET` 中的写入形成 `FlinkLogicalSink`，目标为 `DynamicTableSink`。 |
| 流式物理 RelNode | `StreamPhysicalSink`，携带目标列、sink abilities、输入 changelog 与 upsert materialize 决策。 |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecSink`，JSON 名为 `stream-exec-sink`。 |
| 基类 | `org.apache.flink.table.planner.plan.nodes.exec.common.CommonExecSink` **是 `StreamExecSink` 的基类，不是另一个需要单独建页的 SQL 算子**；GFV 的 shadow 改写也在这个基类中。 |
| runtime | 由 `DynamicTableSink.SinkRuntimeProvider` 决定；可能是 `SinkOperator`、Sink V1/V2 Transformation、DataStream 或完全自定义 Transformation。 |

**SQL 可确定**目标表、目标列、静态分区和查询表达式；**不能仅凭 SQL 确定**最终 `StreamPhysicalSink` 是否带 `upsertMaterialize=true`、是否生成主键 shuffle/约束/timestamp 子 Transformation，以及 connector 选择哪种 provider。需用 `EXPLAIN`、编译计划及 connector 源码确认。

## 特有参数与配置

| 字段/配置 | 必填/默认 | 含义 |
|---|---|---|
| `DynamicTableSinkSpec tableSinkSpec` | 必填，无默认 | 目标表、目标列、`DynamicTableSink` 和 `SinkAbilitySpec` 的载体。 |
| `ChangelogMode inputChangelogMode` | 必填，无默认 | 优化器推导的输入变更种类，不是用户填写的 connector option。 |
| `boolean upsertMaterialize` | 由优化器设置；`StreamPhysicalSink` 构造默认 `false` | 是否需要在 sink 前按目标主键维护 upsert 视图；只有输入非 insert-only 时才会真正添加 materializer。 |
| `int[] inputUpsertKey` | 可空/可为空 | 输入流已有的 upsert key 元数据，用于比较与优化；不要与目标表 primary key 混同。 |
| `table.exec.sink.not-null-enforcer` | 默认 `ERROR`；另有 `DROP` | 对 NOT NULL 列遇到 null 时报错或静默丢弃。 |
| `table.exec.sink.type-length-enforcer` | 默认 `IGNORE`；另有 `TRIM_PAD` | 是否按 CHAR/VARCHAR/BINARY/VARBINARY 声明长度裁剪/填充。 |
| `table.exec.sink.upsert-materialize` | 默认 `AUTO`；另有 `NONE/FORCE` | `AUTO` 在非 insert-only、sink 非 insert-only、目标有主键且输入 upsert key 不能保证顺序时启用；`FORCE` 也要求目标主键非空。 |
| `table.exec.sink.keyed-shuffle` | 默认 `AUTO`；另有 `NONE/FORCE` | 有目标主键时控制按主键 shuffle；`AUTO` 通常在 sink 与输入并行度不同且 sink 并行度非 1 时启用，`FORCE` 排除单并行度。 |
| `table.exec.sink.rowtime-inserter` | 默认 `ENABLED`；可设 `DISABLED` | 控制部分 provider 前的 `StreamRecordTimestampInserter`，也可避免多个 rowtime 属性导致的选择错误。 |
| `table.exec.state.ttl` | 默认 `0 ms`，即不自动清理 | 仅在实际生成 `SinkUpsertMaterializer` 等状态时相关；operator-level state metadata 可进一步决定 TTL。 |

## 作用、输入输出与 changelog

该节点消费一个 `RowData` 输入 Transformation，向外部目标写入，关系查询没有下游输出；翻译结果为终止型 `Transformation<Object>`。connector 通过 `DynamicTableSink#getChangelogMode` 声明可接受/产生的变更形式，不能把任意 retract 流写给只接受 append 的 sink。

官方预处理链可按条件包含：`ConstraintEnforcer`（报错、丢行或裁剪/填充）、主键 `PartitionTransformation`、`SinkUpsertMaterializer`（按目标主键把变更整理成 upsert 视图）、`RowKindSetter`（row-level update/delete 能力）以及 rowtime timestamp inserter。因而 sink 前看到的行数、RowKind 或字段值不一定与原始输入逐项相同。

## Flink 1.19.3 实现

1. `StreamPhysicalSinkRule#convert` 创建物理 sink；对分区表应用静态分区规格，并在 `sink.shuffle-by-partition.enable=true` 时要求按动态分区键 hash 分布。流模式不支持 `requiresPartitionGrouping(false)` 为真的分区 grouping。
2. `FlinkChangelogModeInferenceProgram.SatisfyUpdateKindTraitVisitor#analyzeUpsertMaterializeStrategy` 根据配置、输入 changelog、目标主键和输入 upsert keys 设置物理 sink 的标志。
3. `StreamPhysicalSink#translateToExecNode` 取得输入 `ChangelogMode` 与最小输入 upsert key，创建 `StreamExecSink`。
4. `StreamExecSink#translateToPlanInternal` 翻译输入、解析 `DynamicTableSink`、选择唯一 rowtime 字段；collect sink 或禁用 inserter 时使用 -1，多个可选 rowtime 属性且未禁用时抛错。
5. 随后进入 `CommonExecSink#createSinkTransformation`，依次应用约束、主键 shuffle、可选 materialize、RowKind 设置和 `#applySinkProvider`。sink 并行度来自 `ParallelismProvider`，否则继承输入；非 insert-only 输入在并行度不同且没有目标主键时会报错。
6. `SinkFunctionProvider`/`OutputFormatProvider` 使用 `LegacySinkTransformation + SinkOperator`；`SinkProvider`/`SinkV2Provider` 分别走 `DataStreamSink.forSinkV1/forSink`；`DataStreamSinkProvider` 与 `TransformationSinkProvider` 由 connector 自行构造。

只有可选 `SinkUpsertMaterializer` 在此层显式使用 keyed `ValueState<List<RowData>>` 和 TTL；真正 connector 的提交、timer、watermark 与 checkpoint 由所选 sink 实现负责。`SinkOperator` 仅是其 legacy 包装之一，并向 `SinkFunction.Context` 提供处理时间、当前 watermark 和可选 rowtime 时间戳。

## Nexmark 本地案例：覆盖范围

本地实际存在的 21 个编号查询是 `q0、q1、q2、q3、q4、q5、q7、q8、q9、q10、q11、q12、q14、q15、q16、q17、q18、q19、q20、q21、q22`，每个都有结果表与 `INSERT INTO`；目录没有 q6/q13/q23。

- 其中 20 个使用 blackhole：`q0、q1、q2、q3、q4、q5、q7、q8、q9、q11、q12、q14、q15、q16、q17、q18、q19、q20、q21、q22`。
- **q10 是本地 UT 的 sink 例外**：`q10.sql` 使用 filesystem + CSV，以 `dt/hm` 动态分区，配置 partition-time 提交、1 分钟延迟、success-file 以及 1 分钟 rolling 间隔；不是 blackhole。
- `NexmarkTest#testAllNexmarkSourceQueries` 和 `#testAllKafkaSourceQueries` 都执行上述 21 个编号查询，所以两种源路径都会经过这些结果 sink；源不同不改变 sink 类型。
- 额外 `q10_orc.sql` 是 filesystem + ORC 扩展，不是标准编号集合的一员。datagen 测试由 `#executeQ10OrcBatchQuery` 改用合成 view 和 batch 环境，Kafka 测试跳过它；不能拿它证明流式 `StreamExecSink` 的 Kafka→ORC 覆盖。
- blackhole 用例主要证明计划可生成并运行，不验证外部结果内容；q10/q10_orc 也不能替代 upsert、主键乱序和 checkpoint 恢复的专项测试。

## GFV 映射与当前边界

1. 本地没有 shadow `StreamExecSink`，而是 shadow 基类 `CommonExecSink#createSinkTransformation`。官方 `StreamExecSink` 子类仍负责输入翻译与 rowtime 选择；shadow 基类保留原生约束、主键 shuffle、materialize 等步骤，并在 `#applySinkProvider` 之后调用 `VeloxSourceSinkFactory#buildSink`。
2. `VeloxSourceSinkFactory#getFactory/#buildSink` 依次通过 `ServiceLoader` 和本地工厂类名清单匹配；没有匹配项时返回原生 Transformation。上述 blackhole 的 `DiscardingSink` 命中 `FuzzerSourceSinkFactory#match`，其 `#buildVeloxSink` 构造 `TableWriteNode + DiscardDataTableHandle + GlutenOneInputOperator`，因此走的是 Velox discard-writer，而不是原生回退；它仍不验证外部结果内容。
3. `FileSystemSinkFactory#match` 识别 Sink V2 拓扑中的 `StreamingFileWriter`（可带 `PartitionCommitter`）并排除 Hive；`#buildVeloxSink` 用 `TableWriteNode + FileSystemInsertTableHandle + GlutenStreamingFileWriterOperator` 替换 writer，保留原生 partition committer 和最外层 `SinkTransformation`。
4. 文件 writer 的 checkpoint records 由 `GlutenStreamingFileWriterOperator#snapshotNativeState/#initializeNativeState` 放入 Flink `ListState`；`#notifyCheckpointComplete` 产生 `PartitionCommitInfo` 给后续原生 committer。它还会移除输入链上的原生 rowtime inserter，因为本地 Velox writer 不读取 `StreamRecord.timestamp`。
5. 该映射依赖 Flink 内部 Transformation 名称和反射字段，且只替换匹配到的 provider 段；约束、upsert materializer 等上游节点仍是原生实现。不能推广为所有 filesystem/Hive/upsert sink 的通用等价保证。

## 易混淆点与源码定位

- `CommonExecSink` 是共享翻译基类；本页算子名仍是 `stream-exec-sink`，不应另建 `CommonExecSink` 页面。
- `upsertMaterialize`、sink primary-key shuffle 和 `StreamExecExchange` 都可改变拓扑，但触发条件与用途不同。
- `SinkOperator`、Sink V1/V2 和文件 writer 是不同 runtime 路径；“有 StreamExecSink”不等于“有 SinkOperator”。

Flink 仓库相对路径与方法：
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalSinkRule.scala`：`StreamPhysicalSinkRule#convert`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/optimize/program/FlinkChangelogModeInferenceProgram.scala`：`FlinkChangelogModeInferenceProgram.SatisfyUpdateKindTraitVisitor#analyzeUpsertMaterializeStrategy`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalSink.scala`：`StreamPhysicalSink#translateToExecNode`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecSink.java`：`StreamExecSink#translateToPlanInternal/#applyUpsertMaterialize`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecSink.java`：`CommonExecSink#createSinkTransformation/#applySinkProvider`。
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java`：上述 `TABLE_EXEC_SINK_*` 配置；`flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/sink/SinkUpsertMaterializer.java`：`SinkUpsertMaterializer#processElement`。

GFV 仓库相对路径与方法：
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecSink.java`：`CommonExecSink#createSinkTransformation`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/velox/VeloxSourceSinkFactory.java`：`VeloxSourceSinkFactory#buildSink`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/FuzzerSourceSinkFactory.java`：`FuzzerSourceSinkFactory#match/#buildVeloxSink`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/FileSystemSinkFactory.java`：`FileSystemSinkFactory#match/#buildVeloxSink`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenStreamingFileWriterOperator.java`：`#snapshotNativeState/#initializeNativeState/#notifyCheckpointComplete`。
- 查询与 UT：`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`，`repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`：`NexmarkTest#executeQuery/#executeQ10OrcBatchQuery`。

相关文档：[TableSourceScan](stream-exec-table-source-scan.md)、[Calc](../calc/stream-exec-calc.md)、[计划改写](../../internals/plan-rewrite.md)。
