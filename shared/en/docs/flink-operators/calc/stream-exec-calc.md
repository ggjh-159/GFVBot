# StreamExecCalc: streaming projection and filtering

> Official Flink behavior is pinned to the `release-1.19.3` tag of `apache/flink`. GFV statements use only local source evidence. The local `gluten-flink/pom.xml` declares Flink 1.19.2, so the GFV section is not proof of 1.19.3 compatibility.

## Name and layers

| Layer | Name and responsibility |
|---|---|
| SQL/logical semantics | SELECT projections, expression evaluation, and WHERE conditions form a `FlinkLogicalCalc`. Aggregation, joins, and windows are not Calc. |
| Streaming physical RelNode | `StreamPhysicalCalc`, holding a Calcite `RexProgram`. |
| ExecNode | `org.apache.flink.table.planner.plan.nodes.exec.stream.StreamExecCalc`, extending `CommonExecCalc`; its JSON name is `stream-exec-calc`. |
| Official runtime | `CommonExecCalc` uses `CalcCodeGenerator` to produce a `CodeGenOperatorFactory` whose operator base class is `TableStreamOperator`. |
| GFV runtime | The shadow ExecNode builds Velox `FilterNode`/`ProjectNode` objects executed by `GlutenOneInputOperator`. |

**SQL determines** the logical expressions and predicates. **SQL alone does not determine** whether they remain a standalone `Calc`, are split/merged, or are pushed into a source or another operator. Use `EXPLAIN` or the compiled JSON plan to determine whether `StreamExecCalc` exists, its projection/condition, and its position.

## Operator-specific parameters

| Field/method | Required/default | Meaning |
|---|---|---|
| `List<RexNode> projection` | Required, non-null; no default | Output expressions expanded against input fields, ordered according to `outputType` fields. |
| `RexNode condition` | Optional; null means no filter | Filter expression. Only true passes; false and unknown under SQL three-valued logic do not pass. |
| `RowType outputType` | Required; no default | Internal row type and field names after projection. |
| `InputProperty.DEFAULT` | Fixed during physical-node conversion | No hash/singleton requirement is expressed here; distribution belongs to a neighboring Exchange. |
| `retainHeader` | `StreamExecCalc` always passes `true` | A code-generation switch for preserving record header information, not a SQL option. |

The `StreamExecCalc` metadata declares no Calc-specific `table.exec.*` option. General codegen, parallelism, and expression-behavior settings must not be misrepresented as constructor parameters of this node.

## Purpose, input/output, and changelog

Calc consumes one `RowData` stream. For each input record, it emits one projected record if there is no condition or the condition passes, and zero records otherwise. It does not aggregate one input into multiple outputs or generate retractions/updates to correct an earlier result.

Official Flink Calc preserves the input RowKind through `retainHeader=true`, while output fields and values come from the expressions. Append input therefore remains append on that official path. Stateless projection/filter over update/delete input neither supplies a target primary key nor fixes disorder; those concerns belong to sink materialization/shuffle logic. Whether GFV preserves this behavior must be checked in its row-conversion path rather than inferred here.

## Flink 1.19.3 implementation

1. `StreamPhysicalCalcRule#matches` excludes programs containing Python or async calls so they can use dedicated physical nodes. `#convert` turns an ordinary `FlinkLogicalCalc` into `StreamPhysicalCalc`.
2. `StreamPhysicalCalc#translateToExecNode` uses `RexProgram#expandLocalRef` to expand the projection and optional condition, then creates `StreamExecCalc`.
3. `StreamExecCalc` itself only stores parameters and selects `TableStreamOperator.class` with `retainHeader=true`. The actual `translateToPlanInternal` is in `CommonExecCalc`.
4. `CommonExecCalc#translateToPlanInternal` first invokes `ExecEdge#translateToPlan`, calls `CalcCodeGenerator#generateCalcOperator`, and then uses `ExecNodeUtil#createOneInputTransformation` to create a single-input Transformation named `calc` with input parallelism.
5. Official Calc has no keyed/operator state, generates no watermark, and registers no event-time timer. Framework propagation of record timestamps/watermarks and upstream/downstream state are not a Calc-specific state machine. Operator fusion/codegen does not change these relational semantics.

## Local Nexmark cases

These SQL files provide projection/filter material for Calc, but a standalone Calc still requires `EXPLAIN`. In particular, view `event_type` filters and source pushdown can change node boundaries.

| Query | Projection/condition in local SQL | What it exercises |
|---|---|---|
| q0 | Selects `auction/bidder/price/dateTime/extra` from `bid` | Minimal pass-through projection; pass-through does not imply that the planner must retain Calc. |
| q1 | `0.908 * price`, written to `DECIMAL(23,3)` | Decimal arithmetic, type conversion, and output schema. |
| q2 | `MOD(auction,123)=0`, selecting only `auction/price` | A condition plus MOD/comparison expressions. |
| q10 | Two `DATE_FORMAT(dateTime,...)` expressions produce `dt/hm` | Temporal string projection; its filesystem sink is a local UT sink exception, not part of Calc semantics. |
| q14 | Decimal range filter, hour-based CASE, and `count_char(extra,'c')` | Conversion of the whole tree of compound conditions, CASE, temporal extraction, and UDF. |
| q21 | CASE over `lower(channel)`, `REGEXP_EXTRACT`, and an OR/IN/IS NOT NULL condition | String-function composition and filtering; inspect the plan for the actual OR/SEARCH Rex form. |
| q22 | Three calls to `SPLIT_INDEX(url,'/',3/4/5)` | Multiple split columns derived from the same input expression. |

The extra `q10_orc.sql` has the same DATE_FORMAT projection, but the local datagen test turns it into a batch query over a synthetic view and the Kafka test skips it. It is not additional evidence for streaming Calc coverage. Datagen blackhole queries wait for job completion; Kafka blackhole queries only check RUNNING and then cancel. Neither asserts expression results row by row, so functional correctness needs dedicated result checks.

## GFV mapping and current boundaries

1. Local shadow `StreamExecCalc#translateToPlanInternal` replaces the subclass translation path rather than using official `CommonExecCalc` codegen. It translates the input first, then converts condition and projection through `RexNodeConverter#toTypedExpr`.
2. A non-null condition produces one `FilterNode`; projection always produces a `ProjectNode`. The root `EmptyNode` is a plan placeholder that `GlutenOneInputOperator#initSession` connects to an ExternalStream input at runtime.
3. The subtree is wrapped in `StatefulPlanNode` and passed to `GlutenOneInputOperator`, producing a Transformation named `gluten-calc` with input parallelism. Velox `StatefulPlanner#transformOperator` can combine adjacent Filter/Project into `exec::FilterProject`.
4. `RexCallConverterFactory#getConverter` is the allow-list and type-adaptation entry. Local mappings visibly include `MOD`, `*`, comparisons, `CASE`, `DATE_FORMAT`, `SPLIT_INDEX`, `REGEXP_EXTRACT`, `LOWER`, `EXTRACT`, `SEARCH`, and `count_char`. A listed name does not imply support for every type overload; converters still validate applicability.
5. An unknown `RexNode`, function name, or unsuitable type throws during translation. The Calc path has no per-expression native fallback. Generic `GlutenOneInputOperator#snapshotState` must not be mistaken for Calc-owned business state.
6. `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/vectorized/FlinkRowToVLVectorConvertor.java` appends `$row_kind` on input, but the shadow Calc's `ProjectNode` projects only `outputType` fields and drops that column. When `$row_kind` is absent, `#toRowData` falls back to `GenericRowData.of(...)`, meaning INSERT. The local Calc path therefore does not yet preserve `-U/+U/-D`; this needs a dedicated implementation and changelog tests.

## Confusing points and source locations

- `FlinkLogicalCalc`, `StreamPhysicalCalc`, `StreamExecCalc`, and runtime `FilterProject` are different layers. A `Calc` in EXPLAIN does not prove that GFV offloaded it.
- WHERE does not necessarily produce a standalone Filter ExecNode, and SELECT does not necessarily retain a standalone Calc. Source abilities, rule merging, and projection pruning all affect the result.
- A GFV `ProjectNode` is not a watermark assigner. The latter also contains a ProjectNode but additionally produces watermarks/status signals.

Flink repository-relative paths and methods:
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/rules/physical/stream/StreamPhysicalCalcRule.scala`: `StreamPhysicalCalcRule#matches/#convert`.
- `flink-table/flink-table-planner/src/main/scala/org/apache/flink/table/planner/plan/nodes/physical/stream/StreamPhysicalCalc.scala`: `StreamPhysicalCalc#translateToExecNode`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/common/CommonExecCalc.java`: `CommonExecCalc#translateToPlanInternal`.
- `flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecCalc.java`: constructors and the `TableStreamOperator`/`retainHeader` settings.

GFV repository-relative paths and methods:
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/stream/StreamExecCalc.java`: `StreamExecCalc#translateToPlanInternal`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/RexNodeConverter.java`: `RexNodeConverter#toTypedExpr`.
- `repos/gluten/gluten-flink/planner/src/main/java/org/apache/gluten/rexnode/functions/RexCallConverterFactory.java`: `RexCallConverterFactory#getConverter`.
- `repos/gluten/gluten-flink/runtime/src/main/java/org/apache/gluten/table/runtime/operators/GlutenOneInputOperator.java`: `#initSession/#processElement/#drainTaskOutput`.
- `repos/velox/velox/experimental/stateful/StatefulPlanner.cpp`: `StatefulPlanner#transformOperator`.
- Queries are under `repos/gluten/gluten-flink/ut/src/test/resources/nexmark/` as q0/q1/q2/q10/q14/q21/q22 SQL files; the UT entry is `NexmarkTest#executeQuery`.

Related documents: [TableSourceScan](../source-sink/stream-exec-table-source-scan.md), [Sink](../source-sink/stream-exec-sink.md), [WatermarkAssigner](../runtime-support/stream-exec-watermark-assigner.md), and [runtime execution](../../internals/runtime-execution.md).
