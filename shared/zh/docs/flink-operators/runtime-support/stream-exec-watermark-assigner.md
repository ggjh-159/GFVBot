# StreamExecWatermarkAssigner：独立流式水位线分配

> Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准。GFV 结论只来自当前本地源码；本地 `gluten-flink/pom.xml` 声明 Flink 1.19.2，因此 GFV 小节不是 1.19.3 兼容性证明。

## 名称与层次

| 层次 | 名称与职责 |
|---|---|
| SQL/逻辑语义 | `WATERMARK FOR rowtime_col AS watermark_expr` 定义事件时间进度；逻辑节点为 `FlinkLogicalWatermarkAssigner`。 |
| 流式物理 RelNode | `StreamPhysicalWatermarkAssigner`，保存 rowtime 字段下标与 watermark 表达式。 |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecWatermarkAssigner`，直接继承 `ExecNodeBase<RowData>`，JSON 名为 `stream-exec-watermark-assigner`。 |
| 官方 runtime | `WatermarkAssignerOperatorFactory` 创建 `WatermarkAssignerOperator`。 |
| GFV runtime | shadow ExecNode 构造 `ProjectNode + WatermarkAssignerNode`，由 `GlutenOneInputOperator` 和 Velox `stateful::WatermarkAssigner` 执行。 |

**SQL 可确定**rowtime 属性和 watermark 表达式的语义；**不能仅凭 SQL 确定**独立 `WatermarkAssigner` 是否保留、位于哪个 Calc 前后或被推入哪个 source。是否出现该物理节点必须以 `EXPLAIN`/编译计划为准；本页不为 Nexmark 查询写死出现位置。

## 特有参数与配置

| 字段/配置 | 必填/默认 | 含义 |
|---|---|---|
| `RexNode watermarkExpr` | 必填，非 null，无默认 | 从输入行计算候选 watermark；例如 `dateTime - INTERVAL '4' SECOND`。 |
| `int rowtimeFieldIndex` | 必填，无默认 | 输入行中 rowtime 字段的零基下标，用于提取时间戳和 null 检查；不是输出字段下标的任意猜测。 |
| `RowType outputType` | 必填，无默认 | 记录 Schema；算子转发原记录，不把 watermark 作为普通新列暴露给查询。 |
| `table.exec.source.idle-timeout` | 默认 `0 ms` | 大于 0 时检测无输入并发出 IDLE，记录恢复后回到 ACTIVE；0 表示不启用。 |
| `pipeline.auto-watermark-interval` | 默认 `200 ms` | 官方 operator 在 `open()` 从 `ExecutionConfig` 读取周期发射间隔；GFV shadow 在翻译时显式读取同一配置。 |

## 作用、输入输出与 changelog

输入和输出的数据记录均为同一逻辑 RowData 流，记录内容和 RowKind 不由该算子重写；额外输出是单调推进的 `Watermark` 以及可选 `WatermarkStatus.IDLE/ACTIVE`。rowtime 为 null 时官方实现抛异常，而不是把该行当普通迟到数据处理。

watermark 不是 changelog 消息，也不是窗口结果。它向事件时间窗口、join、rank 等下游传播时间进度；具体谁消费、何时触发由下游算子决定。

## Flink 1.19.3 实现

1. `DynamicSourceUtils#pushWatermarkAssigner` 在表 scan、metadata/计算列投影之后，根据 `ResolvedSchema` 的 `WatermarkSpec` 调 `FlinkRelBuilder#watermark`；批模式不添加。
2. `PushWatermarkIntoTableSourceScanRule#matches/#onMatch` 可把逻辑 assigner 推入支持 `SupportsWatermarkPushDown` 的 scan；`PushWatermarkIntoTableSourceScanAcrossCalcRule#onMatch` 处理中间隔着 Calc 的情况。下推后由 `WatermarkPushDownSpec#apply` 给 source 应用 `WatermarkStrategy`。
3. 未消除的逻辑节点经 `StreamPhysicalWatermarkAssignerRule#convert` 变成物理节点，再由 `StreamPhysicalWatermarkAssigner#translateToExecNode` 创建 ExecNode。
4. `StreamExecWatermarkAssigner#translateToPlanInternal` 用 `WatermarkGeneratorCodeGenerator#generateWatermarkGenerator` 生成代码，把 rowtime index、idle timeout 和 generator 交给 `WatermarkAssignerOperatorFactory`，创建同并行度的单输入 Transformation。
5. `WatermarkAssignerOperator#processElement` 更新最大候选 watermark、原样转发记录，并可提前发射；`#onProcessingTime` 负责周期发射和 idle 检查。`#processWatermark` 忽略普通上游 watermark，仅透传 `Long.MAX_VALUE` 结束信号；`#finish` 也发送最终 watermark。
6. 官方 `currentWatermark` 等运行变量是 transient，本算子不维护 keyed state 或事件时间 timer；processing-time timer 用于发射/idle，checkpoint 语义由框架和上下游状态共同承担。

## Nexmark 本地案例：计划相关而非固定位置

- `ddl_gen.sql` 与 `ddl_kafka.sql` 都在统一事件表上声明 `WATERMARK FOR dateTime AS dateTime - INTERVAL '4' SECOND`，`ddl_views.sql` 把该字段带入三个视图。
- `NexmarkTest#testNexmarkSourceSqlDoesNotPushDownWatermark` 明确断言 Nexmark 计划含 `WatermarkAssigner`，且 `TableSourceScan` 行不含 `watermark=[...]`。
- `NexmarkTest#testKafkaSourceSqlPushesDownWatermark` 明确断言 Kafka 的 `TableSourceScan` 行含 `watermark=[...]`；这说明同一 DDL 可因 connector 能力形成不同物理计划。
- 事件时间窗口、join 或 rank 查询是否消费该 watermark，以及 assigner 在视图/Calc/Exchange 的哪一侧，都必须逐查询 `EXPLAIN`。不要把 q5/q7/q8 等任何编号写成必然拥有某个固定位置的 assigner。
- 本地 UT 的并行度在 `NexmarkTest#setup` 固定为 1；idle、多 source 分区和跨 channel watermark 进度仍需另外设计并行测试。

## GFV 映射与当前边界

1. 本地 shadow `StreamExecWatermarkAssigner#translateToPlanInternal` 不再生成 Java watermark generator，而是把表达式转为 Velox `ProjectNode`，再封装带 `idleTimeout/rowtimeFieldIndex/watermarkInterval` 的 `WatermarkAssignerNode`。
2. 该节点由 `GlutenOneInputOperator` 承载，输出并行度继承输入；`#drainTaskOutput` 把 native watermark/status 转回 Flink 信号。Velox `StatefulPlanner#transformWatermarkAssignerOperator` 创建 `exec::FilterProject + stateful::WatermarkAssigner`。
3. Velox `WatermarkAssigner#addInput/#advance` 校验 rowtime、转发切片并按间隔阈值发射；`#checkWatermarkStatus/#scheduleIdleTimer` 处理 idle 并唤醒 Java mailbox。本地 `GlutenOneInputWatermarkAssignerIdleTest` 覆盖 IDLE→ACTIVE 和连续记录不 idle 两种场景。
4. **语义边界需警惕**：官方 `#onProcessingTime` 有独立的周期 watermark 发射路径；本地 C++ `WatermarkAssigner` 可见的 timer 主要驱动 idle 检查，`watermarkInterval` 在记录驱动的 `#advance` 中作为发射阈值。仅凭现有代码/UT 不能认定“无新记录时周期发射”已与官方完全等价。
5. 独立 assigner 没有表达式级原生回退，转换不支持会失败。若 watermark 已推入 Kafka，本地走的是 `KafkaSourceSinkFactory` 的 `TableScanWithWatermarkNode` 和 Velox `WatermarkSource`，不是本页独立 `WatermarkAssignerNode` 路径。

## 易混淆点与源码定位

- DDL 中的 watermark 声明、EXPLAIN 中的独立 `WatermarkAssigner`、scan 上的 `watermark=[...]` 是同一语义的不同计划表现，不能要求三者同时出现。
- `pipeline.auto-watermark-interval` 不是 SQL 中 `INTERVAL '4' SECOND`：前者控制发射/检查节奏，后者改变候选事件时间 watermark。
- GFV 的 watermark ProjectNode 只计算表达式，不是对用户可见 Schema 增加一列。

Flink 仓库相对路径与方法：
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/connectors/DynamicSourceUtils.java`：`DynamicSourceUtils#pushWatermarkAssigner`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/logical/PushWatermarkIntoTableSourceScanRule.java` 及同目录 `...AcrossCalcRule.java`：各自 `#onMatch`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWatermarkAssignerRule.scala`：`#convert`；`flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWatermarkAssigner.scala`：`#translateToExecNode`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWatermarkAssigner.java`：`StreamExecWatermarkAssigner#translateToPlanInternal`。
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/wmassigners/WatermarkAssignerOperator.java`：`#processElement/#onProcessingTime/#processWatermark`。
- `flink-core/src/main/java/org/apache/flink/configuration/PipelineOptions.java`：`AUTO_WATERMARK_INTERVAL`；`flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java`：`TABLE_EXEC_SOURCE_IDLE_TIMEOUT`。

GFV 仓库相对路径与方法：
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWatermarkAssigner.java`：`StreamExecWatermarkAssigner#translateToPlanInternal`。
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/WatermarkAssignerNode.java`：字段与序列化契约。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`：`StatefulPlanner#transformWatermarkAssignerOperator`。
- `repos/velox/velox/experimental/stateful/WatermarkAssigner.cpp`：`WatermarkAssigner#advance/#checkWatermarkStatus/#scheduleIdleTimer`。
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/streaming/api/operators/GlutenOneInputWatermarkAssignerIdleTest.java` 与 `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`：对应 UT 方法。

相关文档：[TableSourceScan](../source-sink/stream-exec-table-source-scan.md)、[Calc](../calc/stream-exec-calc.md)、[Exchange](stream-exec-exchange.md)、[运行时执行](../../internals/runtime-execution.md)。
