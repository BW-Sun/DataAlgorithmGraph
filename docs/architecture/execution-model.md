# 执行模型

> 本文档是[架构设计](README.md)的细节文档，对应「执行模型」章节。实现设计见 [DSG-003](../designs/DSG-003-algorithm-graph-runtime.md)。

## 运行态与静态算法图

- **算法图**：静态算法定义，不持有 Data，不持有 CheckPointer；
- **运行态**：`AlgorithmGraphRuntime` 持有共享 Data 与 `CheckPointer`，负责运行期的输入/输出/超参数绑定、调度、输出归并、检查点与恢复；
- **复用**：同一静态算法图可被不同运行态应用于不同 Data；运行态为每次执行创建运行视图，静态图对象不被修改。

## 执行语义

- **绑定输入与超参数**：运行态按算法图字段上的 `Annotated` 声明，从 Data 解析输入与超参数并绑定到运行视图；
- **字段引用**：输入/输出/超参数通过 `data.xxx.yyy` 形式的 `DataRef` 指向 Data 字段；运行态按引用解析、校验并记录血缘；
- **调用 run()**：运行态调用算法图 `run()`；叶子算法图执行算法逻辑，复合算法图默认委托运行态调度节点；
- **输出显式赋值与写回**：算法图必须显式赋值输出字段；运行态在算法图执行成功后，按 `OutputField` 的 `DataRef` 定位目标，以 `OutputField.merge` > 目标字段 Channel > 默认 `LastValue` 的优先级确定归并策略，将输出经 Channel 归并写回 Data；
- **超级步（Superstep）**：复合算法图按超级步推进。每个超级步内，活跃节点读取同一份 Data 快照并行执行；结束后归并本轮输出、写回 Data，再解析条件路由计算下一批活跃节点；
- **并行**：无依赖的分支可在同一超级步并行执行（fan-out）；同一超级步内多个分支汇聚到同一节点时，该节点只执行一次（fan-in）。支持同步节点与异步节点；
- **循环**：条件边可指向祖先节点形成循环；动态路由支持跳转到指定节点。循环由 `max_steps` 保护，超限抛出递归错误；
- **检查点与恢复**：每个超级步成功后由运行态的 `CheckPointer` 保存检查点（Data 快照 + 执行位置 + 超参数 + 指纹）；失败超级步不提交。支持从检查点恢复、调整 Data 后继续、从指定节点重跑与重放；
- **并发责任**：框架不检测、不阻断多个输出写入同一字段的冲突；结果按通道语义或写入顺序决定，由使用者保证正确性；
- **确定性**：输出归并顺序按节点路径排序；同一输入、同一图与同一算法版本下执行结果可复现；
- **失败语义**：算法图异常由运行态捕获并包装图路径、节点与步骤信息；本轮输出不写回，Data 保持上一提交状态；
- **血缘粒度**：血缘记录到最小算法图（叶子图）为止，只记录其对 Data 的读取与写入关系，不追踪算法图内部处理过程；
- **幂等与可重放**：在 Data 快照与算法确定性前提下，可从检查点重放以复现结果。

## 示例

```python
graph = TableProfileAndPK()          # 静态算法图，不持有 Data

runtime = AlgorithmGraphRuntime(
    data=TableData(table_name="orders", rows=rows),
    checkpointer=InMemoryCheckPointer(),
)
result = runtime.run(graph, thread_id="t1")

# 同一静态算法图应用于另一份 Data
other = AlgorithmGraphRuntime(data=TableData(table_name="users", rows=users))
other.run(graph, thread_id="t2")

# 从检查点恢复，或从指定节点重跑
runtime.resume(graph, thread_id="t1")
runtime.rerun_from(graph, thread_id="t1", node_path="pk")
```

## 相关 ADR

- [ADR-007](../decisions/ADR-007-parallel-loop-checkpoint.md)：并行、循环与检查点执行模型
- [ADR-008](../decisions/ADR-008-static-algorithm-graph-runtime.md)：静态算法图、运行态持有 Data 与注解式输入输出
- [ADR-003](../decisions/ADR-003-sequential-execution.md)：顺序执行，不引入图级并发调度（已废弃，被 ADR-007 取代）
