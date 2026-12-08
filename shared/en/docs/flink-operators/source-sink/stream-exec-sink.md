# StreamExecSink: streaming dynamic table write

> Official Flink behavior is pinned to the `release-1.19.3` tag of `apache/flink`. GFV statements use only local source evidence. The local `gluten-flink/pom.xml` declares Flink 1.19.2, so the GFV section is not proof of 1.19.3 compatibility.

## Name and layers

| Layer | Name and responsibility |
|---|---|
| SQL/logical semantics | A write through `INSERT INTO` or `EXECUTE STATEMENT SET` forms a `FlinkLogicalSink` targeting a `DynamicTableSink`. |
| Streaming physical RelNode | `StreamPhysicalSink`, carrying target columns, sink abilities, input changelog, and the upsert-materialization decision. |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecSink`; its JSON name is `stream-exec-sink`. |
| Base class | `org.apache.flink.table.planner.plan.nodes.exec.common.CommonExecSink` **is the base class of `StreamExecSink`, not another SQL operator needing its own page**. GFV's shadow rewrite is also in this base class. |
| Runtime | Determined by `DynamicTableSink.SinkRuntimeProvider`: it can be `SinkOperator`, a Sink V1/V2 Transformation, a DataStream, or a fully custom Transformation. |

**SQL determines** the target table, target columns, static partitions, and query expressions. **SQL alone does not determine** whether the final `StreamPhysicalSink` has `upsertMaterialize=true`, whether primary-key shuffle/constraint/timestamp sub-Transformations appear, or which provider the connector selects. Confirm these with `EXPLAIN`, the compiled plan, and connector source.

## Operator-specific parameters and configuration

| Field/configuration | Required/default | Meaning |
|---|---|---|
| `DynamicTableSinkSpec tableSinkSpec` | Required; no default | Carries the target table, target columns, `DynamicTableSink`, and `SinkAbilitySpec` instances. |
| `ChangelogMode inputChangelogMode` | Required; no default | Optimizer-inferred input change kinds, not a user-facing connector option. |
| `boolean upsertMaterialize` | Set by the optimizer; `StreamPhysicalSink` constructor default is `false` | Whether an upsert view must be maintained by target primary key before the sink. The materializer is actually added only for non-insert-only input. |
| `int[] inputUpsertKey` | Nullable or empty | Metadata about upsert keys already present in the input, used for comparison and optimization; do not confuse it with the target primary key. |
| `table.exec.sink.not-null-enforcer` | Default `ERROR`; also `DROP` | Throws or silently drops a row when null violates a NOT NULL column. |
| `table.exec.sink.type-length-enforcer` | Default `IGNORE`; also `TRIM_PAD` | Controls trimming/padding to the declared CHAR/VARCHAR/BINARY/VARBINARY lengths. |
| `table.exec.sink.upsert-materialize` | Default `AUTO`; also `NONE/FORCE` | `AUTO` enables it for non-insert-only input and sink, a target primary key, and insufficient input upsert-key ordering. `FORCE` also requires a non-empty target primary key. |
| `table.exec.sink.keyed-shuffle` | Default `AUTO`; also `NONE/FORCE` | Controls primary-key shuffle when a target key exists. `AUTO` normally applies when sink and input parallelism differ and sink parallelism is not 1; `FORCE` excludes singleton parallelism. |
| `table.exec.sink.rowtime-inserter` | Default `ENABLED`; can be `DISABLED` | Controls `StreamRecordTimestampInserter` before some providers, and can avoid errors caused by multiple rowtime attributes. |
| `table.exec.state.ttl` | Default `0 ms`, meaning no automatic cleanup | Relevant only when state such as `SinkUpsertMaterializer` is actually created; operator-level state metadata can further determine TTL. |

## Purpose, input/output, and changelog

The node consumes one `RowData` input Transformation and writes to an external target. The relational query has no downstream output; translation returns a terminal `Transformation<Object>`. A connector uses `DynamicTableSink#getChangelogMode` to declare the change forms it accepts/produces, so an arbitrary retract stream cannot be written to an append-only sink.

The official preprocessing chain can conditionally contain `ConstraintEnforcer` (error, row drop, or trim/pad), a primary-key `PartitionTransformation`, `SinkUpsertMaterializer` (an upsert view organized by target primary key), `RowKindSetter` for row-level update/delete abilities, and a rowtime timestamp inserter. Consequently, row count, RowKind, and field values immediately before the provider need not be item-for-item identical to the original input.

## Flink 1.19.3 implementation

1. `StreamPhysicalSinkRule#convert` creates the physical sink. For partitioned tables it applies static partition specs, and when `sink.shuffle-by-partition.enable=true`, it requires hash distribution by dynamic partition keys. Streaming mode rejects partition grouping when `requiresPartitionGrouping(false)` is true.
2. `FlinkChangelogModeInferenceProgram.SatisfyUpdateKindTraitVisitor#analyzeUpsertMaterializeStrategy` sets the physical sink flag from configuration, input changelog, target primary keys, and input upsert keys.
3. `StreamPhysicalSink#translateToExecNode` obtains the input `ChangelogMode` and smallest input upsert key, then creates `StreamExecSink`.
4. `StreamExecSink#translateToPlanInternal` translates the input, resolves the `DynamicTableSink`, and selects the unique rowtime field. A collect sink or disabled inserter yields index -1; multiple candidate rowtime attributes cause an error unless insertion is disabled.
5. It then enters `CommonExecSink#createSinkTransformation`, which applies constraints, primary-key shuffle, optional materialization, RowKind setting, and `#applySinkProvider`. Sink parallelism comes from `ParallelismProvider` or otherwise from the input. Non-insert-only input with different parallelism and no target primary key is rejected.
6. `SinkFunctionProvider`/`OutputFormatProvider` use `LegacySinkTransformation + SinkOperator`. `SinkProvider`/`SinkV2Provider` use `DataStreamSink.forSinkV1/forSink`, respectively. `DataStreamSinkProvider` and `TransformationSinkProvider` let the connector construct its own runtime path.

Only the optional `SinkUpsertMaterializer` explicitly uses keyed `ValueState<List<RowData>>` and TTL at this layer. Actual connector commit, timers, watermarks, and checkpoints belong to the selected sink implementation. `SinkOperator` is only its legacy wrapper and exposes processing time, current watermark, and an optional rowtime timestamp through `SinkFunction.Context`.

## Local Nexmark cases and complete scope

The 21 numbered query files present locally are `q0, q1, q2, q3, q4, q5, q7, q8, q9, q10, q11, q12, q14, q15, q16, q17, q18, q19, q20, q21, q22`, and each has a result table and `INSERT INTO`. q6/q13/q23 are absent.

- Twenty use blackhole: `q0, q1, q2, q3, q4, q5, q7, q8, q9, q11, q12, q14, q15, q16, q17, q18, q19, q20, q21, q22`.
- **q10 is the local UT sink exception**: `q10.sql` uses filesystem + CSV with dynamic `dt/hm` partitions, partition-time commit, a one-minute delay, success-file policy, and one-minute rolling intervals. It is not blackhole.
- `NexmarkTest#testAllNexmarkSourceQueries` and `#testAllKafkaSourceQueries` both execute those 21 numbered queries, so both source paths reach these result sinks. Changing the source does not change the sink type.
- The extra `q10_orc.sql` is a filesystem + ORC extension, not part of the numbered set. The datagen test uses `#executeQ10OrcBatchQuery` with a synthetic view and batch environment, while the Kafka test skips it. It does not prove streaming `StreamExecSink` coverage for Kafka-to-ORC.
- Blackhole cases primarily prove that plans can be generated and run; they do not validate external result content. q10/q10_orc also do not replace focused upsert, primary-key disorder, and checkpoint-recovery tests.

## GFV mapping and current boundaries

1. There is no local shadow `StreamExecSink`; GFV shadows base-class `CommonExecSink#createSinkTransformation`. The official `StreamExecSink` subclass still handles input translation and rowtime selection. The shadow base class retains the native constraint, primary-key shuffle, materialization, and related steps, then calls `VeloxSourceSinkFactory#buildSink` after `#applySinkProvider`.
2. `VeloxSourceSinkFactory#getFactory/#buildSink` tries `ServiceLoader` and then the local factory class-name list. A miss returns the native Transformation. The blackhole `DiscardingSink` instead matches `FuzzerSourceSinkFactory#match`; `#buildVeloxSink` constructs `TableWriteNode + DiscardDataTableHandle + GlutenOneInputOperator`, so these queries use the Velox discard-writer rather than native fallback. They still do not validate external result content.
3. `FileSystemSinkFactory#match` recognizes a Sink V2 topology containing `StreamingFileWriter`, optionally followed by `PartitionCommitter`, and excludes Hive. `#buildVeloxSink` replaces the writer with `TableWriteNode + FileSystemInsertTableHandle + GlutenStreamingFileWriterOperator`, while retaining the native partition committer and outer `SinkTransformation`.
4. `GlutenStreamingFileWriterOperator#snapshotNativeState/#initializeNativeState` stores file-writer checkpoint records in Flink `ListState`. `#notifyCheckpointComplete` emits `PartitionCommitInfo` to the downstream native committer. It also removes a native rowtime inserter from the input chain because the local Velox writer does not read `StreamRecord.timestamp`.
5. This mapping depends on Flink-internal Transformation names and reflected fields, and replaces only the matched provider segment. Constraint and upsert-materializer nodes upstream remain native. It is not a generic equivalence guarantee for every filesystem, Hive, or upsert sink.

## Confusing points and source locations

- `CommonExecSink` is the shared translation base class; the operator documented here remains `stream-exec-sink`. Do not create a separate CommonExecSink page.
- `upsertMaterialize`, sink primary-key shuffle, and `StreamExecExchange` can all alter the topology, but their triggers and purposes differ.
- `SinkOperator`, Sink V1/V2, and the file writer are different runtime paths. The presence of StreamExecSink does not imply the presence of SinkOperator.

Flink repository-relative paths and methods:
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalSinkRule.scala`: `StreamPhysicalSinkRule#convert`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/optimize/program/FlinkChangelogModeInferenceProgram.scala`: `FlinkChangelogModeInferenceProgram.SatisfyUpdateKindTraitVisitor#analyzeUpsertMaterializeStrategy`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalSink.scala`: `StreamPhysicalSink#translateToExecNode`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecSink.java`: `StreamExecSink#translateToPlanInternal/#applyUpsertMaterialize`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecSink.java`: `CommonExecSink#createSinkTransformation/#applySinkProvider`.
- `flink-table/flink-table-api-java/src/main/java/org/apache/flink/table/api/config/ExecutionConfigOptions.java`: the `TABLE_EXEC_SINK_*` options above. `flink-table/flink-table-runtime/src/main/java/org/apache/flink/table/runtime/operators/sink/SinkUpsertMaterializer.java`: `SinkUpsertMaterializer#processElement`.

GFV repository-relative paths and methods:
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecSink.java`: `CommonExecSink#createSinkTransformation`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/velox/VeloxSourceSinkFactory.java`: `VeloxSourceSinkFactory#buildSink`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/FuzzerSourceSinkFactory.java`: `FuzzerSourceSinkFactory#match/#buildVeloxSink`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/velox/FileSystemSinkFactory.java`: `FileSystemSinkFactory#match/#buildVeloxSink`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenStreamingFileWriterOperator.java`: `#snapshotNativeState/#initializeNativeState/#notifyCheckpointComplete`.
- Queries and UT: `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`, and `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`: `NexmarkTest#executeQuery/#executeQ10OrcBatchQuery`.

Related documents: [TableSourceScan](stream-exec-table-source-scan.md), [Calc](../calc/stream-exec-calc.md), and [plan rewrite](../../internals/plan-rewrite.md).
