# IMPLEMENTATION——<task-name>

> 实现记录。每次返工后原地刷新；交付前单测全过且代码评审通过。
> 清单条目不适用时写"不适用＋一行理由"，不删条。

## 1. 改动清单

逐文件列出，与`DESIGN.md`§4一一对应：

| 仓 | 文件 | 改动 | 对应设计条目 |
|---|---|---|---|
| velox | `velox/experimental/stateful/StatefulPlanNode.h` | 节点类＋serde三件套 | §3.3 |
| velox | `velox/experimental/stateful/StatefulPlanner.cpp` | 分派分支 | §3.3 |
| velox | `velox/experimental/stateful/<目录>/<Operator>.h/.cpp` | 新增算子 | §3.2 |
| velox | `velox/experimental/stateful/tests/<Test>.cpp` | 单测 | §7.1 |
| velox4j | `plan/<Node>.java` | 镜像类 | §3.3 |
| gluten | `planner/.../StreamExec<Xxx>.java` | 影子覆盖 | §3.3 |

超出设计影响清单的改动：<无/逐条说明理由（代码评审的致命发现项）>

## 2. 构建与部署

| 环节 | 命令入口 | 结果 | 日志 |
|---|---|---|---|
| 编译（禁跳过C++构建） | flink-velox-build技能 | <成功/失败> | `tmp/<task-name>/logs/cmd-outputs/` |
| 部署与集群重启 | 同上 | <成功/失败> | |

## 3. 单元测试

| 用例组 | 数量 | 通过 | 失败 |
|---|---|---|---|
| appendOnly/INSERT/混合kinds | | | |
| changelog与created/restored语义 | | | |
| 真实StatefulTask snapshot/restore往返 | | | |
| 多流、disjoint skip与overlap apply | | | |
| Key/schema/生命周期反例与close幂等 | | | |

与设计§7.1矩阵的对应：<逐条对上/缺X条，原因>

失败用例处理：<无/逐条：原因、修复或挂起理由>

## 4. 轻量e2e自测

| 用例 | 输入 | 输出 | 验证方式 | 结果 |
|---|---|---|---|---|
| 冒烟SQL | | | <脚本/人工核对> | |

## 5. 契约自查清单（对照实现契约文档§分步实现）

- [ ] Flink侧transformation保持非keyed
- [ ] 经`StateBackend::createKeyedStateBackend`公共入口创建（内部由`doCreateKeyedStateBackend`虚函数分派），只走`KeyedStateBackend` typed API（不直接构造Heap或访问物理Key）
- [ ] 按非owning语义使用`StateKeyHandle`：byte view不超出该client下一次probe的有效保证；Heap handle仅可留在KeySelector当批keys、ProbeResult.distinctKeys或经Entry引用计数固定的StateMap Entry中，前两者不越过下一次probe或reclaim，Entry内handle不越过Entry删除后的reclaim或backend生命周期；其他跨批/跨作用域数据保存为序列化Key bytes或extractKeyColumn得到的键列而非handle
- [ ] Aggregating经Descriptor完成Aggregate wiring、独立函数实例与operator columns声明（非Aggregating写"不适用＋理由"）
- [ ] 不支持的rowKind/聚合能力fail loud；accumulate与retract路径及记录数语义符合设计
- [ ] 每批清理退休Entry后依次调用`commit()`/`reclaim()`，view不跨过该边界
- [ ] close()与析构分别调用幂等`releaseKeyedState()`：State→selector→backend close/reset且Aggregate仍存活；仅close()随后调用基类close
- [ ] checkpoint先注册并走beginRestore→逐流restore(source)→completeRestore；walk不嵌套restoreBytes
- [ ] 计划约束钉成CHECK（输出schema、不支持语义）

## 6. 通用自查清单

- [ ] 代码与设计方案一致，无超范围改动
- [ ] diff未触及框架核心文件（算子基类、状态后端与句柄实现、RowContainer、serde基础设施、通用工具）
- [ ] 状态只走设计选定的keyed typed API，无operator state替代keyed state
- [ ] 无安全规范问题（空指针/越界/注入式拼接等）
- [ ] 单元测试齐全且全部通过，测试可独立运行
- [ ] 经flink-velox-format技能check通过（日志：`tmp/<task-name>/logs/cmd-outputs/<文件>`）
- [ ] 无更简单/更高效的明显替代写法

## 7. 对设计的偏差

<无/逐条：偏差内容＋原因＋是否已回写DESIGN.md或需SPEC变更>
