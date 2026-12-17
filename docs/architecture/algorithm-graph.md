# 算法图体系

> 本文档是[架构设计](README.md)的细节文档，对应「算法图体系」章节。实现设计见 [DSG-002](../designs/DSG-002-algorithm-graph.md)。

## 定位

算法图（`AlgorithmGraph`）是**静态的算法定义**，与 Data 解耦：

- 最小单位是**单节点算法图**，直接实现一个算法；
- 多节点算法图由算法图节点组装而成，本身也是一个完整算法；
- 算法图的 `nodes` 是算法图的集合，可继续作为上层算法图的节点嵌套；
- 算法图不持有 Data、不持有 CheckPointer、不持有执行状态；
- Data 与检查点由运行态 `AlgorithmGraphRuntime` 负责（见[执行模型](execution-model.md)）。

## 核心特性

- **静态与复用**：算法图是静态定义，可被多个运行态应用于不同 Data；
- **注解式输入输出**：使用 `Annotated` 在字段上声明输入来源、输出去向与合并方式；超参数同样用注解声明；
- **输出显式赋值**：算法图必须显式给输出字段赋值，否则运行态无法获取输出；
- **run() 入口**：算法图包含 `run()`，由运行态在绑定输入/超参数后调用；
- **契约先行**：算法图须声明其消费与产出的数据维度（算法能力声明）；连接建立时校验维度匹配；
- **自由组装**：通过向图中添加算法图节点并建立连接，形成数据算法图；
- **多级继承**：框架提供算法图基类并内置默认行为，使用者可派生自定义算法图；
- **可评估性**：算法图应声明其结果质量的评估方式与度量指标，为外层评估器（LLM）提供判断依据。

## 标注模型

| 标注 | 声明内容 |
| --- | --- |
| `InputField` | 输入来自 Data 的哪个字段（`DataRef`）、是否必填、默认值 |
| `OutputField` | 输出去往 Data 的哪个字段（`DataRef`）、如何合并（Channel）、是否必填 |
| `HyperParam` | 从 Data 的哪个字段（`DataRef`）读取超参数、默认值 |

Data 字段引用通过框架提供的 `data` 引用代理以属性/下标形式书写，例如 `data.table_name`、`data.meta.table_name`、`data.extension["pk.threshold"]`；不使用字符串路径。引用在运行态解析为实际 Data 字段，并天然用于血缘记录。

输出合并方式由 `OutputField.merge` 指定；未指定时使用目标 Data 字段的默认 Channel（该字段在 BaseData 中的 `Annotated[..., Channel]` 声明，缺省 `LastValue`）。同一目标多个输出的归并策略必须一致。

## 职责粒度

算法图对应完整算法（例如表主键发掘算法）；归一化、标准化等细粒度的通用操作归入工具类，由算法实现按需调用，不作为算法图。

## 示例

```python
class PrimaryKeyGraph(AlgorithmGraph[TableData]):
    table_name: Annotated[str, InputField(data.table_name)]
    rows: Annotated[list[Row], InputField(data.rows)]
    threshold: Annotated[float, HyperParam(data.extension["pk.threshold"], default=0.8)]
    primary_keys: Annotated[list[str], OutputField(data.primary_keys)]

    def run(self) -> None:
        # 输入与超参数由运行态绑定；输出必须显式赋值
        self.primary_keys = find_primary_keys(self.table_name, self.rows, self.threshold)


class TableProfileAndPK(AlgorithmGraph[TableData]):
    def __init__(self) -> None:
        self.add_node("profile", ProfileGraph())
        self.add_node("pk", PrimaryKeyGraph())
        self.add_edge(START, "profile")
        self.add_edge("profile", "pk")
        self.add_edge("pk", END)
```

归一化等细粒度操作作为工具类在算法图内部调用，例如 `rows = normalize(rows)`，不单独建图。

## 血缘粒度

血缘追溯到**最小算法图**（叶子图）即可：运行态记录每个最小算法图读取/写入的 Data 字段（来自 `InputField` / `OutputField` 的 `DataRef`），算法图内部如何处理 Data 不纳入血缘。

## 相关 ADR

- [ADR-004](../decisions/ADR-004-subgraph-vs-utility.md)：算法图与工具类的职责边界
- [ADR-008](../decisions/ADR-008-static-algorithm-graph-runtime.md)：静态算法图、运行态持有 Data 与注解式输入输出
