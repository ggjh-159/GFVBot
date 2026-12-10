# StreamExecCalc：流式投影与过滤

> Flink 官方行为以 `apache/flink` 的 `release-1.19.3` 标签为准。GFV 结论只来自当前本地源码；本地 `gluten-flink/pom.xml` 声明 Flink 1.19.2，因此 GFV 小节不是 1.19.3 兼容性证明。

## 名称与层次

| 层次 | 名称与职责 |
|---|---|
| SQL/逻辑语义 | SELECT 投影、表达式求值和 WHERE 条件形成 `FlinkLogicalCalc`；聚合、join、window 不属于 Calc。 |
| 流式物理 RelNode | `StreamPhysicalCalc`，保存 Calcite `RexProgram`。 |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecCalc`，继承 `CommonExecCalc`，JSON 名为 `stream-exec-calc`。 |
| 官方 runtime | `CommonExecCalc` 经 `CalcCodeGenerator` 生成 `CodeGenOperatorFactory`，operator base class 为 `TableStreamOperator`。 |
| GFV runtime | shadow ExecNode 构造 Velox `FilterNode`/`ProjectNode`，由 `GlutenOneInputOperator` 执行。 |

**SQL 可确定**逻辑上需要哪些表达式和谓词；**不能仅凭 SQL 确定**它们最终是否仍是独立 `Calc`、是否被拆分/合并、是否下推进 source 或其他算子。是否出现 `StreamExecCalc`、其 projection/condition 及位置必须以 `EXPLAIN` 或编译 JSON 计划为准。

## 特有参数

| 字段/方法 | 必填/默认 | 含义 |
|---|---|---|
| `List<RexNode> projection` | 必填，非 null，无默认 | 已按输入字段展开的输出表达式列表，顺序对应 `outputType` 字段。 |
| `RexNode condition` | 可选，null 表示无过滤条件 | 过滤表达式；为 true 才输出，false 或被 SQL 三值逻辑判为未知均不通过。 |
| `RowType outputType` | 必填，无默认 | 投影后的内部行类型与字段名。 |
| `InputProperty.DEFAULT` | 物理节点转换时固定使用 | 此处不表达 hash/singleton 分布要求；分布由相邻 Exchange 负责。 |
| `retainHeader` | `StreamExecCalc` 固定传入 `true` | 官方代码生成时保留记录头信息的开关，不是 SQL 配置项。 |

`StreamExecCalc` 的 metadata 没声明 Calc 专属 `table.exec.*` 配置。通用 codegen、并行度和表达式行为配置不能当成该节点的构造参数逐一罗列。

## 作用、输入输出与 changelog

Calc 消费一个 `RowData` 流。对每条输入，condition 不存在或通过时输出一条 projection 结果，否则输出零条；不会自行把一条输入聚合成多行，也不会生成 retract/update 来“修正”旧结果。

官方 Flink Calc 通过 `retainHeader=true` 保留输入 RowKind，输出字段和值由表达式决定。因此官方路径中 append 输入仍 append；对 update/delete 输入做无状态投影/过滤，也不会自动提供目标主键或解决乱序，后者属于 Sink 的 materialize/shuffle 逻辑。GFV 是否保留该行为必须另看其行转换实现，不能由此处直接推导。

## Flink 1.19.3 实现

1. `StreamPhysicalCalcRule#matches` 排除包含 Python 或 async call 的程序，让它们走专门物理节点；`#convert` 把普通 `FlinkLogicalCalc` 转为 `StreamPhysicalCalc`。
2. `StreamPhysicalCalc#translateToExecNode` 使用 `RexProgram#expandLocalRef` 展开 projection 和可选 condition，再创建 `StreamExecCalc`。
3. `StreamExecCalc` 自身只保存参数并指定 `TableStreamOperator.class` 与 `retainHeader=true`；真正的 `translateToPlanInternal` 位于 `CommonExecCalc`。
4. `CommonExecCalc#translateToPlanInternal` 先执行 `ExecEdge#translateToPlan`，再调用 `CalcCodeGenerator#generateCalcOperator`，最后用 `ExecNodeUtil#createOneInputTransformation` 生成名为 `calc` 的单输入 Transformation，并继承输入并行度。
5. 官方 Calc 本身无 keyed/operator state，不生成 watermark，也不注册事件时间 timer。记录时间戳/watermark 的框架传播与上下游状态不属于 Calc 的专属状态机；operator fusion/codegen 也不改变上述关系语义。

## Nexmark 本地案例

以下 SQL 都提供 Calc 的投影/过滤素材，但“独立 Calc 是否存在”仍需 `EXPLAIN`，尤其是视图 `event_type` 过滤和 source pushdown 可能改变节点边界。

| 查询 | 本地 SQL 中的投影/条件 | 验证重点 |
|---|---|---|
| q0 | 从 `bid` 选择 `auction/bidder/price/dateTime/extra` | 最小直通投影；不要因“直通”就假设 planner 一定保留 Calc。 |
| q1 | `0.908 * price`，结果写入 `DECIMAL(23,3)` | decimal 算术、类型转换和输出 Schema。 |
| q2 | `MOD(auction,123)=0`，仅选 `auction/price` | condition 与 MOD/比较表达式。 |
| q10 | 两个 `DATE_FORMAT(dateTime,...)` 产生 `dt/hm` | 时间字符串投影；其 filesystem sink 是本地 UT 的 sink 例外，不是 Calc 语义的一部分。 |
| q14 | decimal 范围过滤、按小时的 CASE、`count_char(extra,'c')` | 复合条件、CASE、时间提取与 UDF 整树转换。 |
| q21 | `lower(channel)` 的 CASE、`REGEXP_EXTRACT`，以及 OR/IN/IS NOT NULL 条件 | 字符串函数组合与过滤；OR/SEARCH 的实际 Rex 形态看计划。 |
| q22 | 三次 `SPLIT_INDEX(url,'/',3/4/5)` | 同一输入表达式的多列拆分。 |

额外 `q10_orc.sql` 也有相同的 DATE_FORMAT 投影，但本地 datagen 测试把它改成合成 view 的 batch 查询，Kafka 测试跳过；它不是上述流式 Calc 覆盖的额外证据。datagen 的 blackhole 查询等待作业完成；Kafka 的 blackhole 查询只检查作业进入 RUNNING 后取消。两者都没有逐行断言表达式结果，功能正确性还需专门结果校验。

## GFV 映射与当前边界

1. 本地 shadow `StreamExecCalc#translateToPlanInternal` 覆盖的是子类翻译入口，而非官方 `CommonExecCalc` 的 codegen。它先翻译输入，再用 `RexNodeConverter#toTypedExpr` 转换 condition 与 projection。
2. condition 非 null 时构造一个 `FilterNode`；projection 总是构造 `ProjectNode`。根部的 `EmptyNode` 是计划占位，运行时由 `GlutenOneInputOperator#initSession` 接到 ExternalStream 输入。
3. 子树封装为 `StatefulPlanNode`，交给 `GlutenOneInputOperator`，生成名为 `gluten-calc` 的 Transformation，继承输入并行度。Velox `StatefulPlanner#transformOperator` 可把相邻 Filter/Project 组合成 `exec::FilterProject`。
4. `RexCallConverterFactory#getConverter` 是允许清单与类型适配入口：本地明确可见 `MOD`、`*`、比较、`CASE`、`DATE_FORMAT`、`SPLIT_INDEX`、`REGEXP_EXTRACT`、`LOWER`、`EXTRACT`、`SEARCH`、`count_char` 等映射。名字存在不代表任意类型重载都已支持，converter 仍会校验适用性。
5. 未识别的 `RexNode`、函数名或不适用的类型会在翻译时抛异常；Calc 路径没有“把单个不支持表达式退回原生”的分支。通用 `GlutenOneInputOperator#snapshotState` 也不应被误读为 Calc 自己拥有业务状态。
6. 当前 GFV 行转换在 `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/vectorized/FlinkRowToVLVectorConvertor.java` 中追加 `$row_kind`，但 shadow Calc 的 `ProjectNode` 只投影 `outputType` 字段，未保留该列；`#toRowData` 缺少 `$row_kind` 时回退 `GenericRowData.of(...)`，即 INSERT。因此本地 Calc 对 `-U/+U/-D` 的保留尚未成立，需要专门实现和 changelog 测试。

## 易混淆点与源码定位

- `FlinkLogicalCalc`、`StreamPhysicalCalc`、`StreamExecCalc` 和 runtime `FilterProject` 是不同层次；EXPLAIN 中的 `Calc` 不等于 GFV 已经 offload。
- WHERE 不一定产生独立 Filter ExecNode，SELECT 也不一定保留独立 Calc；source ability、规则合并和投影裁剪都会影响结果。
- GFV 的 `ProjectNode` 不是 watermark assigner；后者虽也包含 ProjectNode，却额外产生 watermark/status。

Flink 仓库相对路径与方法：
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalCalcRule.scala`：`StreamPhysicalCalcRule#matches/#convert`。
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalCalc.scala`：`StreamPhysicalCalc#translateToExecNode`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecCalc.java`：`CommonExecCalc#translateToPlanInternal`。
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecCalc.java`：构造器与 `TableStreamOperator`/`retainHeader` 设置。

GFV 仓库相对路径与方法：
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecCalc.java`：`StreamExecCalc#translateToPlanInternal`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/RexNodeConverter.java`：`RexNodeConverter#toTypedExpr`。
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/functions/RexCallConverterFactory.java`：`RexCallConverterFactory#getConverter`。
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`：`#initSession/#processElement/#drainTaskOutput`。
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`：`StatefulPlanner#transformOperator`。
- 查询位于 `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` 下的 q0/q1/q2/q10/q14/q21/q22 SQL 文件；UT 入口为 `NexmarkTest#executeQuery`。

相关文档：[TableSourceScan](../source-sink/stream-exec-table-source-scan.md)、[Sink](../source-sink/stream-exec-sink.md)、[WatermarkAssigner](../runtime-support/stream-exec-watermark-assigner.md)、[运行时执行](../../internals/runtime-execution.md)。
