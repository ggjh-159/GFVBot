# StreamExecTableSourceScan: streaming table source scan

> Official Flink behavior is pinned to the `release-1.19.3` tag of `apache/flink`. GFV statements use only evidence from the target workspace sources. In the target workspace, `repos/gluten/gluten-flink/pom.xml` declares Flink 1.19.2, so this does not establish certified 1.19.3 compatibility.

## Name and layers

| Layer | Name and responsibility |
|---|---|
| SQL/logical semantics | `CREATE TABLE ... WITH (...)` defines a `ScanTableSource`; a table reference in a query forms a `FlinkLogicalTableSourceScan`. |
| Streaming physical RelNode | `StreamPhysicalTableSourceScan`, carrying the table definition and applied source abilities. |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecTableSourceScan`, extending `CommonExecTableSourceScan`; its JSON name is `stream-exec-table-source-scan`. |
| Runtime | There is no single fixed operator. `ScanTableSource.ScanRuntimeProvider` selects a FLIP-27 source, legacy source, InputFormat, or connector-defined Transformation. A successful GFV match replaces it with `GlutenStreamSource`. |

**SQL determines** the catalog table, schema, computed columns, and watermark declaration. **SQL alone does not determine** the final scan count, projection/filter/watermark pushdown, provider type, parallelism, or neighboring Exchanges. Use `EXPLAIN`, the compiled plan, and the connector implementation for those physical properties.

## Operator-specific parameters and configuration

| Field/method | Required/default | Meaning |
|---|---|---|
| `DynamicTableSourceSpec tableSourceSpec` | Required; no default | Carries the resolved table, connector options, `DynamicTableSource`, and `SourceAbilitySpec` list. |
| `RowType outputType` | Required; no default | Internal row type exposed to subsequent ExecNodes; it need not equal the connector's raw physical schema. |
| `ScanTableSource#getScanRuntimeProvider` | Required; supplied by the connector | Selects the actual runtime construction branch; there is no universal TableSourceScanOperator. |
| `ParallelismProvider#getParallelism` | Optional; without it, derivation uses `ExecutionConfig.PARALLELISM_DEFAULT` (-1) | An explicit provider parallelism must be positive. A non-parallel legacy `SourceFunction` is still forced to parallelism 1. |
| `table.exec.source.idle-timeout` | Optional; default `0 ms` | Values greater than zero enable source idleness detection, and only on the actual watermark path. |

## Purpose, input/output, and changelog

This node has no upstream ExecNode input. It turns external data into a `RowData` stream with the node's `outputType`. It does not silently turn an append-only stream into an upsert stream; `ScanTableSource#getChangelogMode` can declare `INSERT`, `UPDATE_BEFORE/AFTER`, `DELETE`, and other kinds.

For paths that reach `applySourceTransformationWrapper`, an explicitly configured provider parallelism with a non-insert-only changelog requires a source primary key and adds a `KeyGroupStreamPartitioner` after `SourceTransformationWrapper`, preserving per-key change order across the parallelism change. A parallel `SourceFunction` with configured parallelism has an early-return branch and must not be assumed to pass through this post-processing. Normalization needed by upsert or duplicate CDC sources belongs to the `StreamPhysicalChangelogNormalize` that the physical rule may insert, not to hidden logic in the scan itself.

## Flink 1.19.3 implementation

1. `StreamPhysicalTableSourceScanRule#matches/#convert` converts only logical scans backed by `ScanTableSource`; under upsert or CDC deduplication conditions, it can add changelog normalization after the scan.
2. `StreamPhysicalTableSourceScan#translateToExecNode` puts `tableSourceTable.abilitySpecs` into `DynamicTableSourceSpec` and creates `StreamExecTableSourceScan`.
3. The real translation entry is `CommonExecTableSourceScan#translateToPlanInternal` in the base class. It resolves the `ScanTableSource`, obtains its provider, derives parallelism, and constructs a Transformation according to the provider type.
4. `StreamExecTableSourceScan#createInputFormatTransformation` overrides only the InputFormat branch and uses `StreamExecutionEnvironment#createInput` in streaming mode. All other branches remain in the base class.

| Provider | Official Transformation/runtime behavior |
|---|---|
| `SourceProvider` | `env.fromSource(...)` creates a `SourceTransformation`. The default at this call site is `WatermarkStrategy.noWatermarks()`; a pushed-down strategy is applied through the source ability/connector. |
| `SourceFunctionProvider` | Builds `StreamSource` and `LegacySourceTransformation`; function/provider properties determine parallelism support and boundedness. |
| `InputFormatProvider` | Uses the `createInput` branch above. |
| `DataStreamScanProvider` / `TransformationScanProvider` | The connector produces the DataStream/Transformation, and the planner adds metadata and the output type. |

Watermarks, timers, state, and checkpoints belong to the concrete source rather than a common implementation in the scan base class. FLIP-27 split state and legacy `CheckpointedFunction` operator state must not be conflated. See [WatermarkAssigner](../runtime-support/stream-exec-watermark-assigner.md) for a standalone assigner.

## Local Nexmark cases and complete scope

The complete set of numbered queries in `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` is `q0, q1, q2, q3, q4, q5, q7, q8, q9, q10, q11, q12, q14, q15, q16, q17, q18, q19, q20, q21, q22`; q6/q13/q23 are absent. The directory also contains the extension `q10_orc.sql`.

- `ddl_gen.sql` defines `connector=nexmark`, while `ddl_kafka.sql` defines `connector=kafka`; `ddl_views.sql` splits the unified event stream into the `person/auction/bid` views.
- `NexmarkTest#testAllNexmarkSourceQueries` executes the 21 numbered queries through the Nexmark source path; `#testAllKafkaSourceQueries` executes the same 21 through the Kafka source path.
- q10's filesystem sink is a local UT exception on the result side; it does not change the fact that q10 reads source events from the `bid` view.
- Although the extra `q10_orc.sql` is discovered as a query file, the datagen test redirects it to `NexmarkTest#executeQ10OrcBatchQuery`, which uses a synthetic `bid` view in a batch environment. The Kafka test skips it. It therefore does not prove streaming Nexmark/Kafka `StreamExecTableSourceScan` coverage.
- View filters, computed columns, and watermarks can change the boundary between scan and Calc. Do not substitute a fixed topology from one query for `EXPLAIN`.

## GFV mapping and current boundaries

1. The local shadow `StreamExecTableSourceScan#translateToPlanInternal` first calls the official base implementation to build a native Transformation, extracts `WatermarkPushDownSpec`, and then enters `VeloxSourceSinkFactory#buildSource`. If no factory matches, `#buildSource` returns the native Transformation unchanged.
2. `NexmarkSourceFactory#match/#buildVeloxSource` matches the source simple class name `NexmarkSource`, converts split configuration into `NexmarkParallelSplit`, builds `TableScanNode + NexmarkTableHandle`, and wraps them in `GlutenStreamSource + LegacySourceTransformation`.
3. `KafkaSourceSinkFactory#match` accepts only an unbounded `KafkaSource`. Its `#buildVeloxSource` creates `TableScanWithWatermarkNode` when a pushed-down spec exists, and plain `TableScanNode` otherwise. The current code takes only the first topic and distinguishes JSON/raw by format class name; it is not a generic translator for every Kafka source configuration.
4. `GlutenSourceFunction#initSession` selects a parallel split per subtask. `#snapshotState/#initializeState` stores native checkpoint records in Flink `ListState`. This proves an explicit local snapshot channel, not equivalent end-to-end semantics for every connector.
5. The shadow `#getWatermarkPushDownSpec` extracts a spec only when the native Transformation is a `SourceTransformation`. It explicitly forwards only the expression, idle timeout, and auto-watermark interval, and sets the rowtime index to -1. It is not evidence that GFV supports watermark alignment and every emission strategy represented by `WatermarkParams`.

## Confusing points and source locations

- `TableSourceScan` is a relational plan node, not one Java runtime operator. `CommonExecTableSourceScan` is its base class, not another SQL operator.
- The absence of `watermark=[...]` on a scan does not mean the DDL lacks a watermark; it may simply not be pushed down. Conversely, after pushdown, do not require a standalone assigner at the same location.
- A GFV source factory miss falls back to native execution rather than failing the query. Expression conversion failures do not inherit this fallback.

Flink repository-relative paths and methods:
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalTableSourceScanRule.scala`: `StreamPhysicalTableSourceScanRule#convert`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalTableSourceScan.scala`: `StreamPhysicalTableSourceScan#translateToExecNode`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecTableSourceScan.java`: `CommonExecTableSourceScan#translateToPlanInternal/#applySourceTransformationWrapper`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/abilities/source/WatermarkPushDownSpec.java`: `WatermarkPushDownSpec#apply`.

GFV repository-relative paths and methods:
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecTableSourceScan.java`: `StreamExecTableSourceScan#translateToPlanInternal/#getWatermarkPushDownSpec`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/velox/VeloxSourceSinkFactory.java`: `VeloxSourceSinkFactory#buildSource`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/NexmarkSourceFactory.java` and `KafkaSourceSinkFactory.java` in the same directory: their `#match/#buildVeloxSource` methods.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenSourceFunction.java`: `GlutenSourceFunction#snapshotState/#initializeState`.
- Queries and UT: `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`, and `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`: `NexmarkTest#testAllNexmarkSourceQueries/#testAllKafkaSourceQueries/#executeQ10OrcBatchQuery`.

Related documents: [Calc](../calc/stream-exec-calc.md), [Sink](stream-exec-sink.md), and [plan rewrite](../../internals/plan-rewrite.md).
