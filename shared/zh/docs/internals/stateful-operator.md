# stateful算子：velox内的流式运行时

`velox/experimental/stateful/`下的流式运行时：它怎么把批式出身的velox执行改造成无限流，以及一个新的stateful算子要实现的API。先读[运行时执行](runtime-execution.md)了解Java怎么驱动这一侧；本页讲C++内部，typed keyed-state的详细契约见[实现指南](../stateful-operator-implementation.md)。

三个设计决策承载一切：

1. **拉取式单线程**：`StatefulTask`继承`exec::Task`并固定`ExecutionMode::kSerial`——没有driver线程；Java每来一条数据/一次timer回调推进一轮。
2. **组合而不是重写**：`StatefulOperator`是个壳，持有原生`exec::Operator`（无状态的FilterProject/TableScan直接复用）；有状态语义的算子继承壳来实现。
3. **统一事件模型**：数据记录、水位线、空闲标记都是`StreamElement`，同一条通道传递。

```text
+---------------- StatefulTask（exec::Task，kSerial）----------------+
|  operatorChain_ ＝ StatefulOperator链                                |
|                                                                      |
|   +------------------ StatefulOperator（壳）------------------+     |
|   | operator_      内嵌的原生exec::Operator                    |     |
|   |                （FilterProject/TableScan/HashProbe...）    |     |
|   | targets_       下游壳列表                                  |     |
|   | keyedBackend_  operator-owned KeyedStateBackend（可空）    |     |
|   +-----------------------------------------------------------+     |
|                                                                      |
|  推进：链头advanceWithFuture                                         |
|    -> operator_->getOutput()拉原生算子的输出                         |
|       -> pushOutput：结果 -> targets[i]->addInput+advance           |
|          （递归级联；中间没有队列；链尾把元素交给                    |
|           task的pendings_，等Java侧来取）                            |
|                                                                      |
|  事件：StreamRecord/Watermark/WatermarkStatus同通道                  |
+----------------------------------------------------------------------+
  旁路：水位线沿链processWatermark（多输入合并取最小再下发）；
  timer触发进Triggerable#onEventTime/onProcessingTime（处理时间
  回调经Java mailbox回流）；checkpoint沿链snapshotState/restoreState
  访问wrapped operator、owned keyed backend与targets。
```

| 阶段 | 入口 | 回答的问题 |
|---|---|---|
| 1 事件模型 | `StreamElement`层级（`experimental/stateful/StreamElement.h`） | 链上流动的是什么 |
| 2 任务 | `StatefulTask::create`/`#init`/`#initStateBackend` | 拉取式任务怎么建、状态后端怎么注入 |
| 3 壳 | `StatefulOperator`（`StatefulOperator.h/.cpp`） | 原生算子怎么被包住、链怎么级联 |
| 4 组装 | `StatefulPlanner::plan`/`#transformStatefulOperators` | 新算子的组装接入点在哪 |
| 5 状态与timer | `KeyedStateBackend` typed API及其固定类型legacy工厂 | 新旧算子分别使用哪套状态面 |
| 6 checkpoint | `StatefulOperator#snapshotState`/`#restoreState` | operator-owned backend怎样进入任务checkpoint |
| 7 样板 | `GroupAggregator`（`agg/GroupAggregator.h/.cpp`） | typed keyed算子怎样完成一批处理 |

## 阶段1：统一事件模型

`StreamRecord`（载荷是`RowVectorPtr`——整条链路保持向量化）、`Watermark`（事件时间已推进到t）、`WatermarkStatus`（我这个输入暂时没数据，下游别傻等水位线）。一种元素类型意味着一条addInput/输出路径、一份级联实现；数据与控制消息不抢专用通道。

## 阶段2：任务

`StatefulTask::create`注册进任务池；构造器全部工作就是`kSerial`那个参数。`init`建链并初始化。`initStateBackend`接收Java侧参数并构造task级`StateBackend`，再注入链上每个算子。keyed算子在`initializeStateBackend`中通过`StateBackend::createKeyedStateBackend`创建自己的operator-owned backend；当前该typed创建面只有HEAP实现，声明ROCKSDB会fail loud，不能把它理解为已有可用引擎。

## 阶段3：壳与级联

`StatefulOperator`持有内嵌原生算子、下游target列表与可空的operator-owned `keyedBackend_`。基类虚函数构成流式生命周期API——`initialize`、`initializeStateBackend`、`initializeState`、`isFinished`、`addInput`、`advance`、`advanceWithFuture`、`close`、`finish`、`processWatermark`、`processWatermarkStatus`、`checkWatermarkStatus`——默认实现委托内嵌算子并递归targets，纯无状态变换零代码接入。

承重方法是`pushOutput`：非链尾算子的输出直接进`targets_[i]->addInput`+`advance`（递归）；链尾把元素交给task的pendings_。一次推进让数据滚到链尾或停在某个算子里（攒窗口的）——中间不经任何队列。`finish`负责排干：noMoreInput后循环getOutput直到干——窗口算子的最后一批输出在这里flush。多输入水位线合并各输入（合取最小）并在空闲状态变化时补发状态事件，与Flink的combined watermark语义一致。

## 阶段4：组装分发

`StatefulPlanner#transformStatefulOperators`解开每个`StatefulPlanNode`、按内层节点类型分发：stateful专属节点各有定制transform（构造对应`StatefulOperator`子类）；其余走通用包装（[计划序列化](plan-serde.md)）。KeySelector与typed State不再由planner代建，而是在算子的`initializeStateBackend`中绑定和注册。**新算子的组装接入点就是这条阶梯上的一个分支。**

## 阶段5：状态与timer

新keyed算子使用非模板`KeyedStateBackend` typed API，不直接命名Heap物理类型，也不使用固定类型legacy工厂：

| API | 形态 | 典型用途 |
|---|---|---|
| `StateBackend::createKeyedStateBackend` | `StateKeySpec`＋task参数→`unique_ptr<KeyedStateBackend>` | 创建后端，统一检查global Key位置 |
| `KeySelector::probe` | 输入列→`StateKeyHandle`、distinctKeys/distinctOf | 批内Key解析，不创建State Entry |
| `getOrCreateAggregatingState<N>` | Descriptor→`TypedAggregatingState<N>` | 聚合accumulator rows |
| `getOrCreateValue/List/MapState<N,...>` | Descriptor→对应TypedState | 单值、序列、Map子索引 |
| `commit()`/`reclaim()` | 每个批边界依次调用 | 提交变更并回收无Entry引用资源 |
| `createTimerService(triggerable)` | 固定类型legacy入口→`InternalTimerService` | legacy timer；迁移前fail loud |

typed路径没有current-key纪律：每次State调用显式传入`StateKeyHandle`与Namespace。handle不拥有任何对象；byte view只保证到该client下一次probe，Heap StateMap Entry经HeapStateKeySpace引用计数固定row，使其在Entry契约保持期间可于owning backend生命周期内稳定使用。算子经`extractKeyColumn`读键值；跨批或跨作用域保存的是序列化Key bytes或extractKeyColumn得到的键列，不是handle。

legacy `ValueState<K,N,V>`/`ListState`/`MapState`接口与尚未迁移的window/join/rank算子仍然保留，但其固定类型backend入口在迁移前fail loud。个别遗留实现自己的current-key设置只留在该实现内部，不属于typed API；typed optional语义也不得与legacy可空指针语义混用。

`InternalTimerService`提供`registerEventTimeTimer`/`registerProcessingTimeTimer`/`delete...`/`advanceWatermark`——事件时间timer随水位线推进触发；处理时间回调经Java mailbox回流（[运行时执行](runtime-execution.md)）。

## 阶段6：checkpoint

`StatefulOperator#snapshotState`沿链递归处理三类来源：wrapped operator快照、operator-owned keyed backend与targets。typed后端经`snapshot(CheckpointSink&)`产出keyed stream；walk用带`VSKR` magic/version、planNodeId与payload length的envelope封装记录，再交回Java侧。snapshot前自动执行`commit()/reclaim()`。

恢复顺序是construct→`initializeStateBackend`注册State→`beginRestore`→逐条匹配记录直接`restore(CheckpointSource&)`→`completeRestore`→running。walk对全部匹配流只配对一次begin/complete；`restoreBytes`仅是独立单流便捷入口。后端先验证完整schema table再写Entry，非重叠key-group流校验后跳过，重叠流只恢复分配给当前后端的范围。

当前同步Heap快照使用StateMap COW与RAII资源保护。RocksDB类与扩展接口存在不等于引擎可用：typed公共创建入口在ROCKSDB声明下保持`VELOX_UNSUPPORTED`，旧文档所述“新typed算子直接读写Flink活RocksDB实例”不是现行能力。记录保存、Java Union State、完整rescale、跨后端迁移与异步深拷贝均不在当前交付边界。

## 阶段7：样板

`GroupAggregator`是typed keyed算子的样板：

1. `initialize`创建聚合函数并检查计划能力；retract计划在此检查`RetractableAggregate`。
2. `initializeStateBackend`经StateBackend公共创建入口建后端，绑定非模板KeySelector，用Descriptor注册`TypedAggregatingState<VoidNamespace>`。
3. `addInput`只暂存记录；`advance`执行probe→`rows(...,created)`→批前镜像→accumulate/retract→批后镜像→changelog→输出。
4. 删除退休Key后依次`commit()/reclaim()`；Key列经`extractKeyColumn`读回，算子不接触HeapStateKeySpace或value RowContainer。
5. `close`与析构共用幂等释放路径，按State→selector→backend close/reset顺序执行，保证Aggregate回调对象仍存活。

`WindowAggregator`仍可作为legacy状态与timer的历史参考，但新keyed算子不得照抄其固定类型State获取或旧后端创建方式；其他legacy算子的current-key处理同样不属于typed API。

## 新增场景：新增一个stateful算子

1. **计划节点**（velox）：`StatefulPlanNode.h`里仿`GroupAggregationNode`加节点类，带齐静态参数与`StateKeySpec`；`serialize()`＋`static create`；注册进`StatefulPlanNode::registerSerDe()`。
2. **Java镜像**（velox4j）：`plan/`下同名同字段的PlanNode类及目标分支要求的StateKeySpec镜像，注册进`ISerializableRegistry`——名字与C++ serde完全一致（[计划序列化](plan-serde.md)）。C++计划字段/accessor仍是`keyedStateSpec`。
3. **算子**（velox）：继承`StatefulOperator`（要timer再加`Triggerable`）；keyed算子仿`GroupAggregator`，在`initializeStateBackend`建后端并注册State，在`advance`执行批处理。
4. **工厂**（velox）：`transformStatefulOperators`加构造该算子的分支（阶段4）。
5. **planner侧**（gluten）：构造该节点的ExecNode覆盖（[计划改写](plan-rewrite.md)），Flink transformation保持非keyed。
6. **运行时侧**（gluten）：通常直接用`GlutenOneInputOperator`就够；特殊生命周期才写子类。

必实现API速查：节点的serialize/create/registerSerDe三件套；算子的`initialize`/`addInput`/`advance`（keyed状态加`initializeStateBackend`）；工厂分支；Java侧serde注册；带资源算子的幂等close/析构。按语义可选：`processWatermark`、`checkWatermarkStatus`、`numInputs`、`needsFinishDrain`。

## 陷阱

| 症状 | 成因 | 规避 |
|---|---|---|
| legacy与typed状态语义混用 | 固定类型legacy调用或current-key设置泄入typed算子 | typed调用显式传`StateKeyHandle`；超出view作用域只保留序列化Key bytes或键列 |
| 新算子意外依赖Heap | 直接new Heap、访问HeapStateKeySpace/RowContainer或手工accumulator接线 | 经StateBackend公共创建入口与typed API；Key列走extractKeyColumn |
| 下游没被初始化 | 覆写`initializeState`/`initializeStateBackend`忘了递归 | 像默认实现那样递归targets |
| 输出到不了Java | 产出没走`pushOutput` | 一切经pushOutput出去；链尾进pendings |
| 事件时间timer不触发 | 它只随水位线推进 | 查水位线是否真到了该算子（空闲输入！） |
| 恢复后状态缺失或重新发首见输出 | backend没进入task checkpoint walk，或created语义错误 | 用operator-owned backend与真实StatefulTask恢复测试；restored Entry必须为created=false |
| RocksDB初始化报unsupported | 把扩展接口当成可用引擎 | 当前typed路径仅HEAP可用，ROCKSDB保持fail loud |
| 最后一个窗口的输出丢了 | flush发生在`finish`里 | 尊重`needsFinishDrain`与排干循环 |
