# Data 数据模型

> 本文档是[架构设计](README.md)的细节文档，对应「Data 数据模型」章节。实现设计见 [DSG-001](../designs/DSG-001-base-data.md)。

## 结构分层

| 层次 | 承载内容 | 语义 |
| --- | --- | --- |
| 元数据层 | 表名、表头、字段描述、数据类型、量纲与精度、统计概要 | 描述数据「是什么」，是元数据消费型算法的输入 |
| 数据内容层 | 实际采样值、观测值或记录集合 | 描述数据「是什么样」，是内容消费型算法的输入 |
| 扩展参数层 | 字典形式的自定义参数容器 | 承载框架未预定义的自定义参数，实现无侵入扩展 |

## 继承体系

BaseData（Pydantic 模型基类）→ 领域子类（TableData、TimeData 等）→ 业务自定义 Data 类。框架仅约束公共结构、契约与生命周期，领域语义由子类定义。

- **BaseData**：基于 Pydantic 的建模基类，提供字段校验与序列化；除子类定义的建模字段外，内置 `extension` 字段（`dict[str, JsonValue]`），供用户存放自定义内容；维护类级字段通道注册表，并提供数据快照 / 恢复能力。
- **extension**：扩展参数层。框架未预定义的参数以字典形式存放，键建议使用命名空间避免冲突；新字段无需修改基类。
- **TableData**：面向关系型表格数据。元数据部分包含表名、表头、字段描述等，数据内容部分包含记录集合。
- **TimeData**：面向时序数据。元数据部分包含时间粒度、时区、采样周期等，数据内容部分包含按时间排列的观测序列。

示例（示意，具体签名以 [DSG-001](../designs/DSG-001-base-data.md) 为准）：

```python
from typing import Annotated
from pydantic import BaseModel, ConfigDict, Field, JsonValue
from src.core.data import AppendChannel

class BaseData(BaseModel):
    """数据建模基类：建模字段由子类声明，extension 承载自定义参数。"""
    model_config = ConfigDict(extra="forbid", validate_assignment=True)
    extension: dict[str, JsonValue] = Field(default_factory=dict)

    def checkpoint(self) -> "DataSnapshot":
        """生成数据快照（数据部分，不含执行位置）。"""
        ...

    @classmethod
    def restore(cls, snapshot: "DataSnapshot") -> "BaseData":
        """从快照恢复，校验 schema 与版本。"""
        ...


class TableData(BaseData):
    table_name: str
    columns: list[str] = Field(default_factory=list)
    rows: Annotated[list[dict], AppendChannel()] = Field(default_factory=list)


data = TableData(
    table_name="orders",
    extension={"domain.owner": "sales"},   # 自定义参数，无需改基类
)
snapshot = data.checkpoint()                # 数据快照
restored = TableData.restore(snapshot)      # 恢复为独立实例
```

## 契约与约束

- **元数据完备性**：构建端产出的 Data 须具备算法可依赖的最小元数据集合，缺失时在构建阶段即暴露。
- **维度一致性**：连接两端的数据维度须匹配，不匹配在组装期报错，而非推迟到运行期失败。
- **共享可写**：所有节点共享同一个 Data 实例，节点可直接读取、直接修改 Data；框架不做冲突检测，并发写入的正确性由使用者负责。

## 生命周期与可变性

- **构建端写入**：Data 的元信息与数据内容由构建阶段产生，二者都需要被构建。
- **节点可修改**：消费阶段节点直接修改共享 Data，修改对后续节点可见；节点也可返回字段更新，由 Channel 归并。
- **无隔离**：框架不为节点复制或隔离 Data；并行节点同时修改同一字段时，结果由使用者负责。
- **版本与血缘**：Data 支持版本标识以区分不同构建轮次；每次消费记录血缘关系，形成可追溯的数据链路。

## 通道与并行写入

- 每个 BaseData 字段对应一个 Channel，定义同一超级步内多个节点写入该字段时的归并策略（如 `LastValue`、`Append`、`DictMerge`、`Sum` 等）；
- 未显式声明的字段默认使用 `LastValue` 通道；`extension` 默认使用 `DictMerge`；
- 框架不检测、不阻断并行写入冲突；`LastValue` 多写入取最后值，`DictMerge` 重复 key 后写覆盖先写；
- 节点返回更新的归并顺序按节点 id 排序；直接修改按实际写入时序。

## 检查点能力

- BaseData 提供数据快照（`checkpoint`）与恢复（`restore`）能力，生成 / 消费数据快照；
- 执行位置（下一批活跃节点、步骤序号等）由 DataGraph 的 Checkpoint 承载；
- 检查点使「调整 Data 后从指定节点重跑」成为可能：恢复数据快照、应用调整、将活跃节点设为目标节点即可继续执行；
- 恢复前校验 schema 与图指纹，避免用不兼容的数据或图继续执行。

```python
# 从检查点恢复数据，修改自定义参数后交给图从指定节点重跑
snapshot = checkpoint.data
data = TableData.restore(snapshot)
data.extension["threshold"] = 0.8
app.rerun_from(thread_id, node_id="pk", data_patch={"extension": data.extension})
```

## 相关 ADR

- [ADR-002](../decisions/ADR-002-data-inheritance-dict-extension.md)：Data 的多级继承与字典式扩展参数
- [ADR-005](../decisions/ADR-005-data-contract-and-lineage.md)：Data 三层结构、数据契约与血缘追溯
- [ADR-007](../decisions/ADR-007-parallel-loop-checkpoint.md)：DataGraph 并行、循环与检查点执行模型
