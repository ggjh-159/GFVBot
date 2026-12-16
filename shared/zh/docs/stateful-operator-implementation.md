# 有状态算子实现指南

新增有状态算子的实现契约：后端中立的 keyed state 提供什么保证、算子要实现什么、状态管理如何交给后端。本文是spec与design阶段的主要技术参考；算子壳、事件模型与任务驱动见[internals/stateful-operator.md](internals/stateful-operator.md)。

接口基线（2026-12-15按已合入的`bigo-sg/velox#111`复核：`gluten-20260829`上的squash提交`b2d7229c09`，含key space命名的最终修订与批作用域handle契约）。GroupAggregator指导以`bigo-sg/velox#86`为准，该PR仍为open；其公开head `7f000efe6a`中的GroupAggregator与本文描述的修订一致，`GroupAggregatorTest`也在该PR中，尚未进入`gluten-20260829`。RocksDB引擎（`RocksDBStateBackend`以`VELOX_UNSUPPORTED`失败）、跨后端checkpoint迁移与完整rescale流程不在该基线交付范围内。

## 总览

```text
gluten planner（Java）              velox native（C++）
──────────────────────             ─────────────────────────────────────────
影子ExecNode                        StatefulTask
  构造算子节点＋StateKeySpec         ├─ initializeState（params，records）
  包进StatefulPlanNode              │    ├─ task级StateBackend
  JSON跨JNI ───────────────►        │    ├─ 算子注册State并执行restore生命周期
GlutenOneInputOperator             │    └─ completeRestore后才初始化运行
（Flink侧保持非keyed）               StatefulOperator（keyed算子）
                                      ├─ initialize()               无状态设施
                                      ├─ initializeStateBackend()   建后端、注册State
                                      ├─ addInput()/advance()       暂存与批处理
                                      └─ close()/析构               幂等释放
                                    KeyedStateBackend（非模板）
                                      ├─ StateKeySpace/KeySelector → StateKeyHandle
                                      ├─ StateRegistry：按名管理StateStorage
                                      ├─ typed State工厂 → erased storage
                                      └─ snapshot/restore：流式checkpoint
                                    HeapKeyedStateBackend
                                      ├─ HeapStateKeySpace：Heap key身份与引用计数
                                      └─ StateTable/StateMap：Entry与COW快照
```

| 层 | 职责 |
|---|---|
| 计划（gluten＋velox4j） | 算子节点、`StateKeySpec`（key通道＋类型，纯计划数据）、serde镜像 |
| task（`StatefulTask`） | `KeyedStateBackendParameters`（后端类型、maxParallelism与key-group子范围）、checkpoint编排 |
| 算子（`StatefulOperator`子类） | 生命周期、业务逻辑、changelog、Descriptor与聚合回调；不感知后端物理Key布局 |
| keyed后端（`KeyedStateBackend`） | Key解析、typed State创建、同名State身份检查、批边界、checkpoint/restore与资源释放 |
| Heap物理实现 | HeapStateKeySpace intern、StateTable/StateMap Entry存储、accumulator RowContainer、Key回收与COW快照 |

### 源码布局

以下路径均相对于基线提交中的`velox/experimental/stateful/`：

- 公共Key、Backend与State接口：`state/StateKeyHandle.h`（`StateKeyHandle`、`StateKeyOps`、`StateKeySerializer`）、`state/StateKeySpace.h`（`StateKeySpace`、`ProbeResult`）、`state/KeyedStateBackend.h`、`state/State.h`与`state/TypedState.h`。
- 共享Registry、Descriptor、codec与checkpoint生命周期保留在`state/`根目录：`StateRegistry.h`、`StateDescriptor.h`、`KeyColumnCodec.h`、`KeyTypeSupport.h`、`CheckpointStream.h`与`CheckpointListener.h`。
- Heap实现位于`state/heap/`：`HeapStateKeySpace.h`、`HeapKeyedStateBackend.h`、`HeapStateStorage.h`、`HeapAggregatingState.h`、`StateTable.h`、`StateMap.h`、`KeyRowLifecycleObserver.h`与`HashMapStateBackend.h/.cpp`。
- RocksDB桩与未来实现锚点位于`state/rocksdb/`；这些文件存在不代表引擎可用。独立契约测试字节后端位于`tests/ByteKeyedStateBackend.h`（`ByteKeySpace`）。

## 后端契约

| 保证 | 机制 |
|---|---|
| Key表示与后端解耦 | 算子、KeySelector、Backend和State统一使用非模板`StateKeyHandle{ops,handle,hash,keyGroup}`；Heap handle是HeapStateKeySpace row，字节后端handle是encoded bytes view |
| 物理操作封装 | `StateKeyOps`负责精确比较、当前后端serde、批量`extractKeyColumn`与restore构造；算子不得解引用handle或直接访问RowContainer |
| probe不创建状态 | 一次probe按首次出现顺序返回`distinctKeys`，并给出输入行到distinct Key的`distinctOf`映射；Heap可intern Key row，但不会创建Value/List/Map/Aggregating Entry |
| Key身份唯一 | Heap探测走`HashTable::groupProbe`，hash只负责定位，命中后精确比较；hash碰撞不会合并不同Key，restore也经同一HeapStateKeySpace入口 |
| 当前后端Key serde | `StateKeySerializer`经Key自身的`StateKeyOps`编码、经目标KeySpace反序列化；不提供跨后端读取或迁移 |
| 非 owning、分作用域的句柄 | `StateKeyHandle`不拥有任何对象。Heap StateMap Entry经HeapStateKeySpace引用计数固定row，使其在Entry契约保持期间可于 owning backend 生命周期内稳定使用；byte view只保证到该client下一次probe。跨批或跨作用域保存的是序列化Key bytes或extractKeyColumn得到的键列，不是handle |
| 分片稳定 | `keyGroup = hash % maxParallelism`；后端只服务`[startKeyGroup,start+num)`；空Key集合表示global state，公共wrapper要求当前subtask从key group 0开始 |
| State身份一致 | `StateRegistry + StateMeta`按name复用底层storage，并检查StateKind、Namespace kind/schema/runtime type、Value schema及有序runtime types；factory成功后才注册 |
| 聚合新Entry可判定 | `AggregatingState::rows()`批量返回opaque accumulator rows和`created`；首见或删除后重建为true，跨批已存在及restore恢复的Entry为false |
| 批边界显式 | `commit()`提交后端仍持有的变更，`reclaim()`释放无Entry引用的资源；两者分开，Heap可原地提交，但所有后端都遵守同一调用契约 |

Heap row的引用固定不意味着算子可以缓存任意probe handle：只probe而未写入的row没有Entry引用，可在`reclaim()`回收。只有契约明确的框架持有方（selector当批结果、`ProbeResult`与Heap `StateMap` Entry）可以保留handle；离开这些作用域的数据必须保存为序列化Key bytes或extractKeyColumn得到的键列。

Key列当前支持定宽标量与varchar/varbinary；复杂类型需先归约为可支持的标量列。默认构造的空`StateKeyHandle`只作容器占位，不能进入State存储。

## 状态句柄选型

选型基准是Flink原生算子的状态设计：Flink用keyed state的算子这里必须用keyed state；operator state只用于Flink原生就用operator state的场景，不得以实现简便为由用operator state替代keyed state——偏离须有Flink源码依据并经用户裁决。两类state的区别以Flink官方文档为准：https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/state/ 。

新算子使用`KeyedStateBackend`上的typed工厂；下列句柄都直接接收`StateKeyHandle`，不再带K模板。

| 句柄 | descriptor | 算子侧值形态与语义 | 适用 |
|---|---|---|---|
| `TypedAggregatingState<N>` | `AggregatingStateDescriptor` | opaque accumulator row；布局与HashAggregation同构 | 聚合：函数更新accumulator slot |
| `TypedValueState<N,V>` | `ValueStateDescriptor<V>` | `std::optional<V>`区分miss与已存储的0；pointer-like null update等同remove | 每key单值、标记 |
| `TypedListState<N,T>` | `ListStateDescriptor<T>` | list元素；miss表现为空list，null元素可保留 | 每key追加序列 |
| `TypedMapState<N,UK,UV>` | `MapStateDescriptor<UK,UV>` | 区分UK不存在与UK存在但UV为null；put保存owning UK/UV | 每key子索引（join、rank） |

namespace类型`N`：无第二维分区语义用`VoidNamespace`；窗口等场景使用具体Namespace。具体类型提供静态`kKind`、`equals/hash/clone`，由`NamespaceSerializerTraits<N>`创建serializer；不要求默认构造。storage使用运行期`Namespace`，typed adapter保留编译期N检查。

legacy `ValueState<K,N,V>`、`ListState<K,N,T>`、`MapState<K,N,UK,UV>`只保留给尚未迁移的算子，其固定类型backend入口在迁移前fail loud。typed句柄不继承legacy接口；尤其不要把typed ValueState的optional语义与legacy可空指针语义混用。

Aggregating Descriptor与回调契约：

- `aggregates`与`accumulators`按相同顺序一一对应；State构造value storage时完成每个Aggregate的allocator/offset wiring，算子不再调用`valueRows()`、`setAllocator()`或`setOffsets()`。
- `initializeRows(rows,numRows)`：对整批新建row调用，包装`Aggregate::initializeNewGroups`。
- `mergeRow(row,columns)`：restore时State先经`initializeRows`构造并初始化新行，再调用本回调把单行intermediate列经`addSingleGroupIntermediateResults`合入；回调自身不重复初始化。
- `setOperatorColumns({BIGINT()},{0})`可声明算子自有dependent列；当前只支持BIGINT。State负责显式初始化、读写承载及snapshot/restore，列布局进入value schema，不创建隐藏Aggregate。
- Aggregate指针与回调均为non-owning；每个Descriptor使用独立Aggregate实例，且Aggregate与算子回调捕获对象必须活到State和backend释放之后。

## 分步实现

### 1 计划节点（三仓镜像）

- velox：`StatefulPlanNode.h`加节点类（参照`GroupAggregationNode`：handler子节点＋`StateKeySpec`）；实现serialize/create/registerSerDe三件套。
- velox4j：提供与目标分支一致的`StateKeySpec`镜像及serde注册；C++类名已由`KeyedStateSpec`改为`StateKeySpec`，但计划字段和C++ accessor仍叫`keyedStateSpec`，不要顺手改字段名。
- `StateKeySpec`只含key通道与类型；后端类型和key-group范围来自task参数，运行期backend只在`initializeStateBackend`创建。

### 2 planner分派

`StatefulPlanner#transformStatefulOperators`按内层节点类型分派；新算子加一个分支：递归建targets→`EmptyOperator`占位→构造算子。纯流式算子没有batch算子本体，处理全在流式路径。

### 3 算子生命周期

| 钩子 | 职责 | 纪律 |
|---|---|---|
| 构造 | 持节点指针 | 计划约束钉成CHECK（输出schema、不支持的语义） |
| `initialize()` | 无状态设施（如聚合函数经`makeAggregateInfos`） | 不碰state；retract计划在此时检查`RetractableAggregate`能力 |
| `initializeStateBackend()` | 建keyed后端、绑定selector、注册全部checkpointed State | 必须先于restore完成注册 |
| `addInput()` | 暂存待处理StreamElement | GroupAggregator在此校验没有未处理输入，不执行聚合 |
| `advance()` | 执行批处理、changelog、清理与批边界 | 空输入直接返回；处理后不得继续使用本批Key/row view |
| `close()`与析构 | 共用幂等`releaseKeyedState()`；仅`close()`随后调用基类close | State→selector→backend close/reset；保证Aggregate仍存活 |

`initializeStateBackend`五步：

1. `stateBackend->createKeyedStateBackend(spec,memoryPool())`经公共创建入口建后端；公共wrapper检查global Key是否位于key group 0所属subtask。
2. `KeySelector(backend->keySpace(),spec.keyChannels())`绑定后端StateKeySpace；selector不再带模板。
3. 构造Descriptor；Aggregating需同时提供Aggregate指针、accumulators及init/merge回调。
4. 在创建State前声明operator columns，再经`getOrCreateXxxState<N,...>()`取得typed句柄；wiring由State完成。
5. 调基类实现转发下游。

范本摘录（`GroupAggregator::initializeStateBackend`）：

```cpp
void GroupAggregator::initializeStateBackend(StateBackend* stateBackend) {
  const auto& spec = *node_->keyedStateSpec();
  keyedBackend_ = stateBackend->createKeyedStateBackend(spec, memoryPool());
  keySelector_ = std::make_unique<KeySelector>(
      keyedBackend_->keySpace(), spec.keyChannels());

  std::vector<exec::Aggregate*> functions;
  std::vector<exec::Accumulator> accumulators;
  for (const auto& aggregate : aggregates_) {
    functions.push_back(aggregate.function.get());
    accumulators.emplace_back(
        aggregate.function.get(), aggregate.intermediateType);
  }
  AggregatingStateDescriptor descriptor(
      "group-agg-accumulators",
      std::move(functions),
      std::move(accumulators),
      [this](char** rows, size_t numRows) { initializeRows(rows, numRows); },
      [this](char* row, const std::vector<VectorPtr>& columns) {
        mergeRow(row, columns);
      },
      memoryPool());
  const bool countsInOperatorColumn =
      needRetraction_ && recordCounter_ == nullptr;
  if (countsInOperatorColumn) {
    descriptor.setOperatorColumns({BIGINT()}, {0});
  }
  state_ =
      keyedBackend_->getOrCreateAggregatingState<VoidNamespace>(descriptor);
  if (countsInOperatorColumn) {
    recordCounter_ = std::make_unique<RecordCounter>(state_.get(), 0);
  }

  StatefulOperator::initializeStateBackend(stateBackend);
}
```

公开`createKeyedStateBackend`是非虚wrapper，不是自由模板函数：它先执行公共检查，再分派到受保护的`doCreateKeyedStateBackend`虚函数。`HashMapStateBackend`创建Heap后端；声明ROCKSDB在引擎落地前直接`VELOX_UNSUPPORTED`，不静默回落Heap。

`addInput`/`advance`七步范式（`GroupAggregator`为范例）：

1. `addInput`暂存`StreamRecord`；`advance`取走待处理记录并对空批次返回。
2. `keySelector_->probe(input)`得到`distinctKeys/distinctOf`；不再从probe读取`newGroups`。
3. `state_->rows(distinctKeys,ns,stateRows,created)`解析accumulator rows；同时提取批前final values，retract计划还提取批前记录数。
4. 按RowKind拆分：`+I/+U`经`addRawInput`累计，`-U/-D`经`RetractableAggregate::retractRawInput`撤回；两条路径共用常量参数、输入列与FILTER mask处理，不支持的能力在初始化或输入入口fail loud。
5. 提取批后值并规划changelog：insert-only路径由`created`与值变化决定；retract路径由批前/批后记录数与值变化共同决定。
6. 组装并`pushOutput`：Key列经`KeySelector::extractKeyColumn`读回；`-U/-D`取批前镜像，`+I/+U`取批后镜像。
7. 删除应退休的Key，随后`keyedBackend_->commit()`与`reclaim()`；算子的本批Key/row view到此结束，Heap Entry仅保留自身引用计数固定的handle。

changelog与retract的关键口径：

- Insert-only路径：新建Entry发`+I`；已有Entry值变化时，按计划发`-U/+U`或仅`+U`；未变化不输出；restore的Entry不是新Entry。
- retract计划优先复用合格的计划内`count(*)`，否则使用算子自有BIGINT dependent列；该`count(*)`也必须支持retraction。
- 首见Key只有本批净记录数为正才发`+I`，否则清理且不输出；存活Key恰好归零时用批前镜像发`-D`并清状态；负计数仍保持存活。
- 当前测试中的可撤回COUNT/SUM是test-local fixtures，只证明算子控制流；生产retract验收仍需真实可撤回聚合函数。

水位线默认级联即可；仅事件时间算子（窗口类）需要覆写`processWatermark`。

### 4 gluten接线

- 影子覆盖Flink包名内的ExecNode：`translateToPlanInternal`构造velox4j节点树包进`StatefulPlanNode`，operator用`GlutenOneInputOperator`。
- 铁律：**Flink侧transformation保持非keyed**。Key归Velox所有（`StateKeySpec`喂C++后端），路由由C++ StreamPartition决定；声明Flink key selector会让runtime用Flink哈希重算key group并对照KeyGroupRange断言，与Velox路由在并行度>1时冲突。

### 5 checkpoint

- `StatefulOperator`基类持有operator-owned backend；checkpoint walk经`ownedKeyedStateBackend()`收集和恢复，无需每个算子重写持久化代码。
- 公共流式接口是`snapshot(CheckpointSink&)`与`restore(CheckpointSource&)`；`snapshotBytes()/restoreBytes()`只是内存便捷入口。snapshot先执行commit/reclaim。
- 外层walk记录使用`VSKR` envelope：magic、独立envelope version、planNodeId与payload length。外来记录跳过；本协议记录出现未知版本、截断、长度越界或尾部多余字节时fail loud。
- 内层CheckpointStream保持v1：header（maxParallelism、key-group范围、flags）→schema表→按key group写Entry→CRC32。`StateKind`与`type_index`只用于进程内检查，不加入线上格式。
- 恢复生命周期固定为：construct→注册State→`beginRestore`→对每条匹配记录直接`restore(source)`→`completeRestore`→running。walk不得对每条记录再调用自带begin/complete的`restoreBytes`。
- restore先验证完整schema table，再写Entry；未知或不兼容State必须在任何Entry写入前失败。恢复Key经当前后端的`StateKeyOps`构造；Heap反序列化会重新进入`HeapStateKeySpace`，使恢复Key与运行期同值Key保持同一身份。
- 非重叠key-group流在header/CRC校验后计数并跳过；重叠流只恢复分配给当前后端的key groups。多流顺序恢复、同键后写赢不等于已经交付完整rescale；记录保存、Java Union State和rescale编排仍是独立工作。
- StateMap snapshot使用move-only RAII guard；backend与operator close均幂等。当前快照同步执行，异步深拷贝、跨后端迁移、backend级TTL（join、TopN等算子各自携带`StateTtlConfig`）与schema evolution不在现行契约内。

### 6 测试

- 公共契约：`KeyedStateBackendContractTest`同时跑Heap与独立byte-key backend，覆盖Value/List/Map/Aggregating、Key生命周期与有效作用域、后端生命周期、多流恢复、operator columns及非重叠skip；不能用Heap内部接口代替公共面验证。
- 后端设施：`StateBackendTest`、`StateKeySerializerTest`、`KeySelectorTest`、`CheckpointFormatTest`与`StatefulOperatorCheckpointTest`覆盖碰撞、null/composite/global Key、schema/type冲突、corrupt bytes、envelope与close幂等。
- 算子：`GroupAggregatorTest`（位于`bigo-sg/velox#86`，尚未合入）覆盖SUM、多聚合、AVG多列accumulator、批内去重、常量、mask、changelog、unsupported plans、record counter及析构不close。
- 持久化必须包含真实`StatefulTask`链路：预热状态→snapshot→第二个task从checkpoint records初始化→继续输入，断言accumulator延续且恢复Entry不重新发`+I`。
- retract路径区分test-local控制流验证与生产函数验证；operator-owned计数列需覆盖初始化、加减、归零`-D`、删除重建和snapshot/restore。
- 多流测试覆盖disjoint skip与overlap apply；不得把这些局部契约写成完整rescale已验收。

## 陷阱

| 症状 | 成因 | 规避 |
|---|---|---|
| 并行度>1时Flink断言key group不一致 | Flink侧transformation被声明成keyed | transformation保持非keyed |
| 后端无法替换或Key读取错误 | 算子解引用handle、直接访问HeapStateKeySpace/RowContainer | 只传递`StateKeyHandle`，经`extractKeyColumn`读列 |
| Key handle悬空或指向复用buffer | `StateKeyHandle`或byte view被保留到产生它的KeySpace契约作用域之外 | 跨批/跨作用域保存序列化Key bytes或extractKeyColumn得到的键列，绝不缓存handle |
| accumulator写坏、串线或析构踩空 | 算子手工接线、多个State共享同一Aggregate实例，或Aggregate过早销毁 | Descriptor一次完成wiring；每Descriptor独立函数实例；State/backend先于Aggregate释放 |
| 状态接口语义混乱 | 新算子使用固定类型legacy工厂，或混用legacy与typed State | 经`StateBackend`公共创建入口创建，使用`KeyedStateBackend` typed API |
| 初始化即RocksDB unsupported | 把扩展契约误当成已实现的RocksDB引擎 | 当前仅HEAP可用；ROCKSDB保持fail loud |
| global Key落在错误subtask或分片漂移 | global subtask不含key group 0，或maxParallelism改变 | 公共wrapper检查起点；maxParallelism全生命周期固定 |
| 恢复被拒或写入半恢复状态 | State未注册、schema/type漂移，或运行中再次restore | 先注册并验证完整schema，再写Entry；严格走restore阶段 |
| checkpoint生命周期嵌套错误 | walk中对每条流调用`restoreBytes` | 外层只配对一次begin/complete，每条流直接`restore(source)` |
| key列含array/map/row报错 | 当前Key编解码只支持定宽标量＋varchar/varbinary | Key用支持的标量列或先归约 |
| 无引用Heap row未回收或作用域内view失效 | 未调用commit/reclaim，或handle越出产生它的KeySpace契约作用域 | 每批末尾依次commit/reclaim；snapshot自动先执行；跨作用域保存序列化Key bytes或键列而非handle |
