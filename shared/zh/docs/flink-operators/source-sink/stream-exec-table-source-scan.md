# StreamExecTableSourceScan：流式表源扫描

> Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准。GFV 结论只来自目标工作区源码；其中 `repos/gluten/gluten-flink/pom.xml` 声明的是 Flink 1.19.2，不能视为已完成 1.19.3 兼容性认证。

## 名称与层次

| 层次 | 名称与职责 |
|---|---|
| SQL/逻辑语义 | `CREATE TABLE ... WITH (...)` 定义 `ScanTableSource`；查询中的表引用形成 `FlinkLogicalTableSourceScan`。 |
| 流式物理 RelNode | `StreamPhysicalTableSourceScan`，携带表定义及已应用的 source abilities。 |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecTableSourceScan`，继承 `CommonExecTableSourceScan`，JSON 名为 `stream-exec-table-source-scan`。 |
| runtime | 不是固定算子：由 `ScanTableSource.ScanRuntimeProvider` 决定为 FLIP-27 source、legacy source、InputFormat 或 connector 自定义 Transformation。GFV 匹配成功时换成 `GlutenStreamSource`。 |

**SQL 可确定**读取哪张 catalog 表、Schema、计算列和 watermark 声明；**不能仅凭 SQL 确定**最终 scan 数量、project/filter/watermark 是否下推、provider 类型、并行度及相邻 Exchange。上述物理形态以 `EXPLAIN`、编译计划和 connector 实现为准。

## 特有参数与配置

| 字段/方法 | 必填/默认 | 含义 |
|---|---|---|
| `DynamicTableSourceSpec tableSourceSpec` | 必填，无默认 | 已解析表、connector options、`DynamicTableSource` 与 `SourceAbilitySpec` 列表的载体。 |
| `RowType outputType` | 必填，无默认 | 扫描节点向后续 ExecNode 提供的内部行类型；不一定等于 connector 的原始物理 Schema。 |
| `ScanTableSource#getScanRuntimeProvider` | 必填，由 connector 提供 | 决定真实运行时构造分支，没有一个通用的“TableSourceScanOperator”。 |
| `ParallelismProvider#getParallelism` | 可选；未提供时推导值为 `ExecutionConfig.PARALLELISM_DEFAULT`（-1） | provider 显式并行度必须大于 0；非并行的 legacy `SourceFunction` 仍会被强制为 1。 |
| `table.exec.source.idle-timeout` | 可选，默认 `0 ms` | 大于 0 才启用 source 空闲检测；只在实际 watermark 路径中生效。 |

## 作用、输入输出与 changelog

该节点无上游 ExecNode 输入，把外部数据变成 `RowData` 流，并按节点 `outputType` 输出。它本身不把 append-only 流擅自改成 upsert 流；`ScanTableSource#getChangelogMode` 可声明 `INSERT`、`UPDATE_BEFORE/AFTER`、`DELETE` 等种类。

对进入 `applySourceTransformationWrapper` 的路径，当 provider 显式设置并行度且 changelog 非 insert-only 时，官方实现要求源表有主键，并在 `SourceTransformationWrapper` 后按主键增加 `KeyGroupStreamPartitioner`，避免调整并行度破坏同一键的变更顺序。并行 `SourceFunction` 的显式并行度存在提前返回分支，不能套用这段后处理。upsert/重复 CDC 所需的规范化由物理规则可能插入的 `StreamPhysicalChangelogNormalize` 负责，不是 scan 自己隐式完成。

## Flink 1.19.3 实现

1. `StreamPhysicalTableSourceScanRule#matches/#convert` 只转换以 `ScanTableSource` 为目标的逻辑 scan；满足 upsert 或 CDC 去重条件时，可在 scan 后增加 changelog normalize。
2. `StreamPhysicalTableSourceScan#translateToExecNode` 把 `tableSourceTable.abilitySpecs` 装入 `DynamicTableSourceSpec`，再创建 `StreamExecTableSourceScan`。
3. 真正翻译入口是基类 `CommonExecTableSourceScan#translateToPlanInternal`：解析 `ScanTableSource`、取得 provider、推导并行度，再按 provider 类型构造 Transformation。
4. `StreamExecTableSourceScan#createInputFormatTransformation` 仅覆盖 InputFormat 分支，流模式使用 `StreamExecutionEnvironment#createInput`；其余分支都在基类。

| provider | 官方 Transformation/runtime 要点 |
|---|---|
| `SourceProvider` | `env.fromSource(...)` 生成 `SourceTransformation`；这里的默认策略是 `WatermarkStrategy.noWatermarks()`，已下推策略由 source ability/connector 应用。 |
| `SourceFunctionProvider` | 构造 `StreamSource` 与 `LegacySourceTransformation`；是否可并行及有界性来自 function/provider。 |
| `InputFormatProvider` | 走上述 `createInput` 分支。 |
| `DataStreamScanProvider` / `TransformationScanProvider` | 由 connector 生产 DataStream/Transformation，planner 补充 metadata 与输出类型。 |

watermark、timer、状态和 checkpoint 都属于具体 source 实现，而不是 scan 基类统一实现。比如 FLIP-27 source 的 split 状态和 legacy `CheckpointedFunction` 的 operator state 不可混为一谈；独立 watermark assigner 见[WatermarkAssigner](../runtime-support/stream-exec-watermark-assigner.md)。

## Nexmark 本地案例：覆盖范围

目标工作区目录 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` 的编号查询全集是 `q0、q1、q2、q3、q4、q5、q7、q8、q9、q10、q11、q12、q14、q15、q16、q17、q18、q19、q20、q21、q22`，没有 q6/q13/q23；另有扩展文件 `q10_orc.sql`。

- `ddl_gen.sql` 定义 `connector=nexmark`，`ddl_kafka.sql` 定义 `connector=kafka`；`ddl_views.sql` 再把统一事件流拆成 `person/auction/bid` 视图。
- `NexmarkTest#testAllNexmarkSourceQueries` 对上述 21 个编号查询执行 Nexmark source 路径；`#testAllKafkaSourceQueries` 对这 21 个查询执行 Kafka source 路径。
- q10 的 filesystem sink 是本地 UT 的结果端例外，不改变它仍从 `bid` 视图读取源事件这一事实。
- 额外 `q10_orc.sql` 虽会被文件发现，datagen 测试却转到 `NexmarkTest#executeQ10OrcBatchQuery`，使用合成 `bid` view 的 batch 环境；Kafka 测试直接跳过它。因此不能把它算作流式 Nexmark/Kafka `StreamExecTableSourceScan` 覆盖。
- 视图过滤、计算列和 watermark 可改变 scan 与 Calc 的边界；不要用某个查询的固定拓扑替代 `EXPLAIN`。

## GFV 映射与当前边界

1. 本地 shadow `StreamExecTableSourceScan#translateToPlanInternal` 先调用官方基类生成原生 Transformation，再提取 `WatermarkPushDownSpec`，最后进入 `VeloxSourceSinkFactory#buildSource`；没有工厂匹配时 `#buildSource` 原样返回原生 Transformation。
2. `NexmarkSourceFactory#match/#buildVeloxSource` 按 source 简单类名 `NexmarkSource` 匹配，把 split 配置转为 `NexmarkParallelSplit`，构造 `TableScanNode + NexmarkTableHandle`，再包装为 `GlutenStreamSource + LegacySourceTransformation`。
3. `KafkaSourceSinkFactory#match` 只接受非 bounded 的 `KafkaSource`；`#buildVeloxSource` 在有下推规格时构造 `TableScanWithWatermarkNode`，否则构造普通 `TableScanNode`。当前代码取第一个 topic，并用格式类名区分 JSON/raw，不是任意 Kafka source 配置的通用翻译器。
4. `GlutenSourceFunction#initSession` 按 subtask 选择 parallel split；`#snapshotState/#initializeState` 把 native checkpoint records 放入 Flink `ListState`。这说明本地 GFV 有显式快照通道，但不证明所有 connector 的端到端语义都已等价验证。
5. shadow 的 `#getWatermarkPushDownSpec` 只在原生 Transformation 为 `SourceTransformation` 时提取规格，并且只显式传递表达式、idle timeout 和 auto-watermark interval，将 rowtime index 设为 -1；不能据此宣称支持 `WatermarkParams` 的对齐和全部发射策略。

## 易混淆点与源码定位

- `TableSourceScan` 是关系计划节点，不等于某一个 Java runtime operator；`CommonExecTableSourceScan` 是基类，也不是另一张 SQL 算子。
- scan 上没有 `watermark=[...]` 不代表 DDL 没有 watermark，可能只是尚未下推；反之，下推后不应再要求同一位置保留独立 assigner。
- GFV 的 source 工厂回退是“回原生”，不是查询失败；表达式转换失败则不享受这个回退。

Flink 仓库相对路径与方法：
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalTableSourceScanRule.scala`：`StreamPhysicalTableSourceScanRule#convert`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalTableSourceScan.scala`：`StreamPhysicalTableSourceScan#translateToExecNode`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecTableSourceScan.java`：`CommonExecTableSourceScan#translateToPlanInternal/#applySourceTransformationWrapper`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/abilities/source/WatermarkPushDownSpec.java`：`WatermarkPushDownSpec#apply`。

GFV 仓库相对路径与方法：
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecTableSourceScan.java`：`StreamExecTableSourceScan#translateToPlanInternal/#getWatermarkPushDownSpec`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/velox/VeloxSourceSinkFactory.java`：`VeloxSourceSinkFactory#buildSource`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/NexmarkSourceFactory.java` 与 `KafkaSourceSinkFactory.java`：各自的 `#match/#buildVeloxSource`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenSourceFunction.java`：`GlutenSourceFunction#snapshotState/#initializeState`。
- 查询与 UT：`repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`，`repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`：`NexmarkTest#testAllNexmarkSourceQueries/#testAllKafkaSourceQueries/#executeQ10OrcBatchQuery`。

相关文档：[Calc](../calc/stream-exec-calc.md)、[Sink](stream-exec-sink.md)、[计划改写](../../internals/plan-rewrite.md)。
