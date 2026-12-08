# StreamExecExchange: streaming redistribution and network partitioning

> Official Flink behavior is pinned to the `release-1.19.3` tag of `apache/flink`. GFV statements use only local source evidence. The local `gluten-flink/pom.xml` declares Flink 1.19.2, so the GFV section is not proof of 1.19.3 compatibility.

## Name and layers

| Layer | Name and responsibility |
|---|---|
| SQL/logical semantics | SQL has no `EXCHANGE` keyword. The optimizer inserts Exchange to satisfy input-distribution requirements of joins, aggregates, rank, sinks, and other operators. |
| Streaming physical RelNode | `StreamPhysicalExchange`, extending `CommonPhysicalExchange` and carrying a `FlinkRelDistribution`. |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecExchange`, extending `CommonExecExchange`; its JSON name is `stream-exec-exchange`. |
| Official runtime | This is not an ordinary processing function. `StreamExecExchange` creates a `PartitionTransformation`, which `PartitionTransformationTranslator` turns into a virtual partition node and network edge in the StreamGraph. |
| GFV runtime | For a specific HASH case, GFV inserts `GlutenOneInputOperator` before PartitionTransformation so Velox computes target partitions, after which `GlutenKeyGroupStreamPartitioner` selects the channel. |

**SQL determines** logical requirements such as join keys, grouping keys, and partition writes. **SQL alone does not determine** whether an existing distribution already satisfies them, whether Exchange is inserted, its hash keys, singleton parallelism, or final channel count. Check `EXPLAIN`, input/downstream parallelism, and the compiled Transformation/StreamGraph. This page deliberately does not hard-code Exchange locations for Nexmark queries.

## Operator-specific parameters

| Field/method | Required/default | Meaning |
|---|---|---|
| `InputProperty.requiredDistribution` | Required; converted from the physical distribution | The distribution actually consumed by the ExecNode; this node does not use the ordinary `InputProperty.DEFAULT`. |
| `HashDistribution#getKeys` | Required for HASH; at least one field | Zero-based field indices in the input RowType. Planner source still has a TODO to remove duplicate keys. |
| `SINGLETON_DISTRIBUTION` | Fixed for SINGLETON | Uses `GlobalPartitioner` and sets PartitionTransformation parallelism to 1. |
| `DEFAULT_LOWER_BOUND_MAX_PARALLELISM` | Fixed when constructing the HASH partitioner | A lower bound for key-group max parallelism, not current task parallelism or Velox `numPartitions`. |
| `ExecutionConfig.PARALLELISM_DEFAULT` | Used by the official HASH branch; value -1 | Means the PartitionTransformation does not fix a concrete parallelism; it does not mean running negative-one tasks. |

## Purpose, input/output, and changelog

Exchange consumes one RowData stream and reroutes it to satisfy a required distribution. It neither adds/removes/computes fields nor changes the RowType. Record RowKind travels unchanged. Exchange performs no upsert deduplication, disorder repair, or changelog normalization.

SINGLETON sends every record to one target. HASH sends a given set of hash keys to a deterministic partition to satisfy key semantics. Whether this produces physical network traffic also depends on chaining, parallelism, and StreamGraph edge type; one Exchange in the plan is not mechanically equivalent to a separate Task.

## Flink 1.19.3 implementation

1. When input distribution is insufficient, `FlinkExpandConversionRule#satisfyDistribution` creates `StreamPhysicalExchange`, preserves modify/update-kind traits, and clears collation that no longer holds. There is no separate `StreamPhysicalExchangeRule` in the streaming physical-rule directory.
2. `CommonPhysicalExchange#getRequiredDistribution` converts Calcite distribution into `InputProperty`; empty hash keys become SINGLETON.
3. `StreamPhysicalExchange#translateToExecNode` uses that required distribution to create `StreamExecExchange`.
4. `StreamExecExchange#translateToPlanInternal` implements only two cases. SINGLETON uses `GlobalPartitioner` and parallelism=1. HASH uses `KeySelectorUtil#getRowDataSelector` to generate a selector, constructs `KeyGroupStreamPartitioner`, and uses the default parallelism value -1.
5. It finally creates `PartitionTransformation` with exchange metadata and output type. `PartitionTransformationTranslator#translateInternal` calls `StreamGraph#addVirtualPartitionNode`, demonstrating that no additional user processing operator is launched here.
6. Exchange itself owns no keyed/operator state, watermark generator, or timer. Watermarks, checkpoint barriers, and backpressure propagate/coordinate along runtime stream edges. Recovery semantics depend on the concrete upstream/downstream operators and partitioner rescaling behavior, not on Exchange storing a copy of the data.

## Local Nexmark cases: plan and parallelism validation

- All local queries share `ddl_gen.sql`/`ddl_kafka.sql` and the views. Joins, group aggregates, windows, rank, and dynamic-partition sinks can all impose distribution requirements, but a logical requirement does not guarantee an Exchange in the final plan.
- The expression shapes of q0/q1/q2/q10/q14/q21/q22 cannot be used to assert that Exchange is impossible, because a sink or later rewrite can still alter distribution. Conversely, a query with GROUP BY/JOIN can reuse an already sufficient distribution.
- The correct procedure is to run `EXPLAIN` for the target SQL, inspect `Exchange(distribution=...)` and its neighbors, and then compare plan, partition count, and output/changelog at parallelism 1 and at a value greater than 1.
- `NexmarkTest#setup` fixes `env.setParallelism(1)`, so the existing all-query UT is not validation of multi-channel hash routing or rescaling. Parallel split tests in `NexmarkSourceFactoryTest` are not Exchange tests either.
- q10's filesystem dynamic partitions are a local sink exception. Only actual settings such as `sink.shuffle-by-partition.enable` and the optimizer result determine whether another hash Exchange appears. The extra q10_orc datagen path is also a batch special case and must not be mixed into this streaming conclusion.

## GFV mapping and current boundaries

1. Local shadow `StreamExecExchange#translateToPlanInternal` retains native `GlobalPartitioner` for SINGLETON. It enters the Velox branch only for HASH whose **immediate input** can be cast to `OneInputTransformation` and whose operator implements `GlutenOperator`.
2. That branch builds `HashPartitionFunctionSpec + LocalPartitionNode(REPARTITION) + StreamPartitionNode`, uses translation-time `inputTransform.getParallelism()` as `numPartitions`, adds a `GlutenOneInputOperator` named `exchange-hash`, and still creates a `PartitionTransformation` afterwards.
3. Velox `StatefulPlanner#transformStreamPartitionOperator` creates `stateful::StreamPartition`. `StreamPartition#advance` partitions a RowVector and stores the partition index in the output `StreamRecord.key`.
4. On the Java side, `GlutenKeySelector#getKey` directly reads `StatefulRecord#getKey`, and `GlutenKeyGroupStreamPartitioner#selectChannel` uses that value as the channel. Despite the KeyGroup class name, this pass-through path uses the target partition already computed by Velox; source also retains a TODO that the partition function does not use max parallelism.
5. For a `OneInputTransformation` whose operator is not GlutenOperator, HASH falls back to official `KeyGroupStreamPartitioner`. Other distribution types throw `TableException` in this ExecNode's switch. The HASH branch also casts to `OneInputTransformation` before that check, so offload is not a generic guarantee for every input Transformation shape.
6. Offloaded `numPartitions` is fixed from translation-time input parallelism; it is neither downstream operator parallelism nor key-group max parallelism. Parallelism changes, rescaling, changelog order, and native/GFV hash consistency need focused tests. Existing local single-parallelism Nexmark UT is insufficient.

## Confusing points and source locations

- Exchange represents distribution, Calc represents expressions, and sink primary-key shuffle protects write ordering. They can be adjacent in a plan but cannot replace one another.
- `PartitionTransformation`, a StreamGraph virtual node, Velox `LocalPartitionNode`, and `StreamPartitionNode` are distinct objects. GFV has both a Java network partitioner and native partition computation.
- `numPartitions`, `maxParallelism`, input parallelism, and downstream parallelism must be checked separately.

Flink repository-relative paths and methods:
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/FlinkExpandConversionRule.scala`: `FlinkExpandConversionRule#satisfyDistribution`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/common/CommonPhysicalExchange.scala`: `CommonPhysicalExchange#getRequiredDistribution`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalExchange.scala`: `StreamPhysicalExchange#translateToExecNode`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecExchange.java`: `StreamExecExchange#translateToPlanInternal`.
- `flink-streaming-java/src/main/java/org/apache/flink/streaming/runtime/translators/PartitionTransformationTranslator.java`: `PartitionTransformationTranslator#translateInternal`.

GFV repository-relative paths and methods:
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecExchange.java`: `StreamExecExchange#translateToPlanInternal`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/streaming/runtime/partitioner/GlutenKeyGroupStreamPartitioner.java`: `#selectChannel`; `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/keyselector/GlutenKeySelector.java`: `GlutenKeySelector#getKey`.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`: `StatefulPlanner#transformStreamPartitionOperator`.
- `repos/velox/velox/experimental/stateful/StreamPartition.cpp`: `StreamPartition#advance/#pushToTask`.
- `repos/velox4j/src/main/java/io/github/zhztheplayer/velox4j/plan/StreamPartitionNode.java` and `LocalPartitionNode.java` in the same directory: plan-field contracts.
- Nexmark UT: `repos/gluten/gluten-flink/ut/src/test/java/org/apache/gluten/table/runtime/stream/custom/NexmarkTest.java`: `NexmarkTest#setup`; SQL files are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/`.

Related documents: [Calc](../calc/stream-exec-calc.md), [Sink](../source-sink/stream-exec-sink.md), [WatermarkAssigner](stream-exec-watermark-assigner.md), and [plan rewrite](../../internals/plan-rewrite.md).
