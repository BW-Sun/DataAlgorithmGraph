# 子图体系

> 本文档是[架构设计](README.md)的细节文档，对应「子图体系」章节。

- **多级继承**：框架提供子图基类并内置默认行为，使用者可派生自定义子图，按需复用或覆写基类能力。
- **契约先行**：子图须声明其消费与产出的数据维度（算法能力声明）；连接建立时校验维度匹配，使组装期错误尽早暴露。
- **自由组装**：通过向图中添加子图、并在子图之间建立连接，形成满足需求的数据算法图。连接描述数据依赖与传递路径。
- **组合复用**：子图可作为一个整体被调用，也可作为更上层图中的一个节点参与组装，从而支持分层的图构建。
- **职责粒度**：子图对应完整算法（例如表主键发掘算法）；归一化、标准化等细粒度的通用操作归入工具类，由算法实现按需调用，不作为算法子图。
- **可评估性**：子图应声明其结果质量的评估方式与度量指标，为外层评估器（LLM）提供判断依据。

示例（示意）：子图与普通图同构，编译后可作为一个节点加入上层图：

```python
pk_graph = DataGraph[TableData]()
pk_graph.add_node("candidate", candidate_node)
pk_graph.add_node("verify", verify_node)
pk_graph.add_edge(START, "candidate")
pk_graph.add_edge("candidate", "verify")
pk_graph.add_edge("verify", END)

parent = DataGraph[TableData]()
parent.add_subgraph("primary_key", pk_graph.compile())
```

归一化等细粒度操作作为工具类在节点内部调用，例如 `rows = normalize(rows)`，不单独建图。

## 相关 ADR

- [ADR-004](../decisions/ADR-004-subgraph-vs-utility.md)：子图与工具类的职责边界
