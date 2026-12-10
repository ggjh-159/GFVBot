# StreamExecWatermarkAssigner: standalone streaming watermark assignment

> Official Flink behavior is pinned to the `release-1.19.3` tag of `apache/flink`. GFV statements use only local source evidence. The local `gluten-flink/pom.xml` declares Flink 1.19.2, so the GFV section is not proof of 1.19.3 compatibility.

## Name and layers

| Layer | Name and responsibility |
|---|---|
| SQL/logical semantics | `WATERMARK FOR rowtime_col AS watermark_expr` defines event-time progress; the logical node is `FlinkLogicalWatermarkAssigner`. |
| Streaming physical RelNode | `StreamPhysicalWatermarkAssigner`, holding the rowtime field index and watermark expression. |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecWatermarkAssigner`, directly extending `ExecNodeBase<RowData>`; its JSON name is `stream-exec-watermark-assigner`. |
| Official runtime | `WatermarkAssignerOperatorFactory` creates `WatermarkAssignerOperator`. |
| GFV runtime | The shadow ExecNode builds `ProjectNode + WatermarkAssignerNode`, executed by `GlutenOneInputOperator` and Velox `stateful::WatermarkAssigner`. |

**SQL determines** the rowtime attribute and watermark-expression semantics. **SQL alone does not determine** whether a standalone `WatermarkAssigner` remains, where it sits relative to Calc, or which source receives it through pushdown. Use `EXPLAIN`/the compiled plan for the physical node. This page deliberately does not hard-code its location for Nexmark queries.

## Operator-specific parameters and configuration

| Field/configuration | Required/default | Meaning |
|---|---|---|
| `RexNode watermarkExpr` | Required, non-null; no default | Computes a candidate watermark from an input row, for example `dateTime - INTERVAL '4' SECOND`. |
| `int rowtimeFieldIndex` | Required; no default | Zero-based input field index used for timestamp extraction and null checking; it is not an arbitrary output-field index. |
| `RowType outputType` | Required; no default | Record schema. The operator forwards original records and does not expose watermark as an ordinary new query column. |
| `table.exec.source.idle-timeout` | Default `0 ms` | Values greater than zero detect missing input and emit IDLE; records restore ACTIVE. Zero disables the feature. |
| `pipeline.auto-watermark-interval` | Default `200 ms` | The official operator reads this periodic-emission interval from `ExecutionConfig` in `open()`; the GFV shadow reads the same option explicitly during translation. |

## Purpose, input/output, and changelog

Input and output data records belong to the same logical RowData stream. Record contents and RowKind are not rewritten by this operator; additional outputs are monotonically advancing `Watermark` values and optional `WatermarkStatus.IDLE/ACTIVE`. A null rowtime causes an error in the official implementation rather than treating the row as ordinary late data.

A watermark is neither a changelog message nor a window result. It communicates time progress to event-time windows, joins, rank, and other downstream operators; those consumers determine when and how to use it.

## Flink 1.19.3 implementation

1. After the table scan and metadata/computed-column projections, `DynamicSourceUtils#pushWatermarkAssigner` uses the `WatermarkSpec` in `ResolvedSchema` to invoke `FlinkRelBuilder#watermark`. Batch mode does not add it.
2. `PushWatermarkIntoTableSourceScanRule#matches/#onMatch` can push the logical assigner into a scan supporting `SupportsWatermarkPushDown`. `PushWatermarkIntoTableSourceScanAcrossCalcRule#onMatch` handles an intervening Calc. After pushdown, `WatermarkPushDownSpec#apply` applies a `WatermarkStrategy` to the source.
3. A surviving logical node becomes physical through `StreamPhysicalWatermarkAssignerRule#convert`; `StreamPhysicalWatermarkAssigner#translateToExecNode` then creates the ExecNode.
4. `StreamExecWatermarkAssigner#translateToPlanInternal` generates code through `WatermarkGeneratorCodeGenerator#generateWatermarkGenerator`, passes rowtime index, idle timeout, and generator to `WatermarkAssignerOperatorFactory`, and creates a single-input Transformation with input parallelism.
5. `WatermarkAssignerOperator#processElement` updates the maximum candidate watermark, forwards the record unchanged, and can emit early. `#onProcessingTime` handles periodic emission and idle checks. `#processWatermark` ignores ordinary upstream watermarks and forwards only the `Long.MAX_VALUE` end signal; `#finish` also emits the final watermark.
6. Official variables such as `currentWatermark` are transient. This operator maintains no keyed state or event-time timer. Processing-time timers support emission/idleness, while checkpoint semantics involve the framework and stateful upstream/downstream operators.

## Local Nexmark cases: plan-dependent, not fixed positions

- Both `ddl_gen.sql` and `ddl_kafka.sql` declare `WATERMARK FOR dateTime AS dateTime - INTERVAL '4' SECOND` on the unified event table; `ddl_views.sql` carries the field into the three views.
- `NexmarkTest#testNexmarkSourceSqlDoesNotPushDownWatermark` explicitly asserts that the Nexmark plan contains `WatermarkAssigner` and that the `TableSourceScan` line does not contain `watermark=[...]`.
- `NexmarkTest#testKafkaSourceSqlPushesDownWatermark` explicitly asserts that Kafka's `TableSourceScan` line contains `watermark=[...]`. The same DDL can therefore produce different physical plans depending on connector capability.
- Whether an event-time window, join, or rank query consumes this watermark, and whether an assigner sits before/after a view, Calc, or Exchange, must be checked query by query with `EXPLAIN`. Do not claim that q5/q7/q8 or any other numbered query always has an assigner at a fixed position.
- The local UT sets parallelism to 1 in `NexmarkTest#setup`. Idleness, multiple source partitions, and cross-channel watermark progress require separately designed parallel tests.

## GFV mapping and current boundaries

1. Local shadow `StreamExecWatermarkAssigner#translateToPlanInternal` does not generate a Java watermark generator. It converts the expression into a Velox `ProjectNode`, then wraps it in `WatermarkAssignerNode` with `idleTimeout/rowtimeFieldIndex/watermarkInterval`.
2. `GlutenOneInputOperator` hosts the node with input parallelism. `#drainTaskOutput` converts native watermark/status events back into Flink signals. Velox `StatefulPlanner#transformWatermarkAssignerOperator` creates `exec::FilterProject + stateful::WatermarkAssigner`.
3. Velox `WatermarkAssigner#addInput/#advance` validates rowtime, forwards slices, and emits according to an interval threshold. `#checkWatermarkStatus/#scheduleIdleTimer` handles idleness and wakes the Java mailbox. Local `GlutenOneInputWatermarkAssignerIdleTest` covers IDLE-to-ACTIVE and continuous-records-remain-active scenarios.
4. **A semantic boundary needs caution**: official `#onProcessingTime` has a separate periodic-watermark emission path. In the local C++ `WatermarkAssigner`, the visible timer primarily drives idle checks, while `watermarkInterval` is an emission threshold in record-driven `#advance`. Existing code/UT does not establish full equivalence for periodic emission when no new records arrive.
5. The standalone assigner has no expression-level native fallback; unsupported conversion fails. When watermark is pushed into Kafka, local execution instead uses `KafkaSourceSinkFactory`'s `TableScanWithWatermarkNode` and Velox `WatermarkSource`, not this page's standalone `WatermarkAssignerNode` path.

## Confusing points and source locations

- A DDL watermark declaration, a standalone `WatermarkAssigner` in EXPLAIN, and `watermark=[...]` on a scan are different physical representations of related semantics; do not require all three simultaneously.
- `pipeline.auto-watermark-interval` is not the SQL `INTERVAL '4' SECOND`: the former controls emission/check cadence, while the latter changes the candidate event-time watermark.
- A GFV watermark ProjectNode only evaluates the expression; it does not add a user-visible schema column.

Flink repository-relative paths and methods:
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/connectors/DynamicSourceUtils.java`: `DynamicSourceUtils#pushWatermarkAssigner`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/rules/logical/PushWatermarkIntoTableSourceScanRule.java` and `PushWatermarkIntoTableSourceScanAcrossCalcRule.java` in the same directory: their `#onMatch` methods.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalWatermarkAssignerRule.scala`: `#convert`. `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalWatermarkAssigner.scala`: `#translateToExecNode`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWatermarkAssigner.java`: `StreamExecWatermarkAssigner#translateToPlanInternal`.
- `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/wmassigners/WatermarkAssignerOperator.java`: `#processElement/#onProcessingTime/#processWatermark`.
- `flink-core/src/main/java/org/apache/flink/configuration/PipelineOptions.java`: `AUTO_WATERMARK_INTERVAL`; `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java`: `TABLE_EXEC_SOURCE_IDLE_TIMEOUT`.

GFV repository-relative paths and methods:
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecWatermarkAssigner.java`: `StreamExecWatermarkAssigner#translateToPlanInternal`.
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/WatermarkAssignerNode.java`: field and serialization contract.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`: `StatefulPlanner#transformWatermarkAssignerOperator`.
- `repos/velox/velox/experimental/stateful/WatermarkAssigner.cpp`: `WatermarkAssigner#advance/#checkWatermarkStatus/#scheduleIdleTimer`.
- `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/streaming/api/operators/GlutenOneInputWatermarkAssignerIdleTest.java` and `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`: the corresponding UT methods.

Related documents: [TableSourceScan](../source-sink/stream-exec-table-source-scan.md), [Calc](../calc/stream-exec-calc.md), [Exchange](stream-exec-exchange.md), and [runtime execution](../../internals/runtime-execution.md).
