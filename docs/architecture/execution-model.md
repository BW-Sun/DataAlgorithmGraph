# 执行模型

> 本文档是[架构设计](README.md)的细节文档，对应「执行模型」章节。实现设计见 [DSG-002](../designs/DSG-002-data-graph.md)。

- **超级步（Superstep）**：图执行按超级步推进。每个超级步内，活跃节点共享同一个 Data 实例并行执行，节点可直接修改 Data；节点返回的更新经通道归并，再解析条件路由计算下一批活跃节点。
- **并行**：无依赖的分支可在同一超级步并行执行（fan-out）；同一超级步内多个分支汇聚到同一节点时，该节点只执行一次（fan-in）。并行执行支持同步节点与异步节点。
- **循环**：条件边可指向祖先节点形成循环；动态路由（如 `Command.goto`）支持跳转到指定节点。循环由 `max_steps` 保护，超限抛出递归错误，避免死循环。
- **共享 Data 驱动**：所有节点共享 DataGraph 持有的 Data 实例，可直接修改；节点也可返回部分更新，由 BaseData 的通道归并；前序节点的修改构成后序节点的输入基础。
- **检查点与恢复**：每个超级步成功后写入检查点；失败超级步不写检查点，保留上一检查点。支持从检查点恢复、调整 Data 后继续、从指定节点重跑与重放。
- **并发责任**：框架不检测、不阻断并行写入冲突；节点直接修改共享 Data 时结果依赖写入时序，由使用者保证并发正确性。
- **确定性**：节点返回更新的归并顺序按节点 id 排序；并行直接修改共享 Data 时不保证可复现。
- **失败语义**：节点异常由框架统一捕获并包装节点 id 与步骤信息；失败超级步中节点已直接修改的 Data 不自动回滚，需要恢复到上一检查点后重跑。
- **幂等与可重放**：在 Data 快照与算法确定性前提下，可从检查点重放以复现结果，便于问题定位与结果校验。

示例（示意，具体签名以 [DSG-002](../designs/DSG-002-data-graph.md) 为准）：

```python
graph = DataGraph[TableData]()
graph.data = TableData(table_name="orders")
graph.add_node("load", load_node)
graph.add_node("profile", profile_node)
graph.add_node("pk", pk_node)
graph.add_node("merge", merge_node)

graph.add_edge(START, "load")
graph.add_edge("load", ["profile", "pk"])     # fan-out：并行
graph.add_edge(["profile", "pk"], "merge")    # fan-in：汇聚
graph.add_conditional_edges("merge", router, {"retry": "pk", "done": END})

app = graph.compile(checkpointer=InMemoryCheckpointStore(), max_steps=50)
result = app.invoke(config={"thread_id": "t1"})

# 跑完一轮后调整数据，从指定节点重跑
app.rerun_from("t1", node_id="pk", data_patch={"extension": {"retry": 0}})
```

## 相关 ADR

- [ADR-007](../decisions/ADR-007-parallel-loop-checkpoint.md)：DataGraph 并行、循环与检查点执行模型
- [ADR-003](../decisions/ADR-003-sequential-execution.md)：顺序执行，不引入图级并发调度（已废弃，被 ADR-007 取代）
