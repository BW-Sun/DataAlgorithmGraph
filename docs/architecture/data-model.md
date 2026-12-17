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

- **BaseData**：基于 Pydantic 的建模基类，提供字段校验与序列化；除子类定义的建模字段外，内置 `extension` 字段（`dict[str, JsonValue]`），供用户存放自定义内容；维护类级字段通道注册表。检查点能力不属于 BaseData，由运行态 `CheckPointer` 负责。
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

class TableData(BaseData):
    table_name: str
    columns: list[str] = Field(default_factory=list)
    rows: Annotated[list[dict], AppendChannel()] = Field(default_factory=list)


data = TableData(
    table_name="orders",
    extension={"domain.owner": "sales"},   # 自定义参数，无需改基类
)
# 运行态通过 data.model_dump(mode="json") 生成快照，
# 通过 TableData.model_validate(values) 恢复
```

## 契约与约束

- **元数据完备性**：构建端产出的 Data 须具备算法可依赖的最小元数据集合，缺失时在构建阶段即暴露。
- **维度一致性**：连接两端的数据维度须匹配，不匹配在组装期报错，而非推迟到运行期失败。
- **运行态持有**：Data 由 `AlgorithmGraphRuntime` 持有；算法图通过输入/输出注解读取与写入 Data，不直接持有 Data；框架不做并发冲突检测，由使用者负责。

## 生命周期与可变性

- **构建端写入**：Data 的元信息与数据内容由构建阶段产生，二者都需要被构建。
- **注解式读写**：运行态按输入注解从 Data 取值并绑定给算法图；按输出注解把算法图显式赋值的输出写回 Data；算法图不直接修改 Data。
- **输入隔离**：绑定给算法图的输入值默认深拷贝，算法图修改输入对象不影响 Data。
- **版本与血缘**：Data 支持版本标识以区分不同构建轮次；运行态按最小算法图的输入/输出 `DataRef` 记录血缘关系，形成可追溯的数据链路（不追踪算法图内部处理）。

## 通道与输出归并

- 每个 BaseData 字段对应一个 Channel，作为该字段的**默认归并策略**（如 `LastValue`、`Append`、`DictMerge`、`Sum` 等）；
- 未显式声明的字段默认使用 `LastValue` 通道；`extension` 整体默认使用 `DictMerge`；
- 运行态按 `OutputField.ref` 定位目标，归并策略优先级：`OutputField.merge` > 目标 Data 字段声明的 Channel > 默认 `LastValue`；
- 同一目标多个输出的归并策略必须一致，否则 `OutputMergeConflictError`；
- Channel 作用于目标路径上的值（字段或嵌套值）；对 `data.extension["key"]` 单个键写入默认 `LastValue`，对 `data.extension` 整体写入使用 `DictMerge`；
- 框架不检测、不阻断多输出并发写入冲突；`LastValue` 多写入取最后值，`DictMerge` 重复 key 后写覆盖先写；
- 输出归并顺序按算法图路径排序。

## 检查点归属

- 检查点不再属于 BaseData；由运行态 `AlgorithmGraphRuntime` 中的 `CheckPointer` 负责保存、加载、历史查询；
- 检查点包含 Data 的序列化快照（`data.model_dump(mode="json")`）、执行位置、超参数与图指纹；
- 恢复时由运行态按 Data 类型 `model_validate` 恢复，并校验 schema 与图指纹；
- 检查点使「调整 Data 后从指定节点重跑」成为可能：恢复 Data、应用调整、将活跃节点设为目标节点后继续执行；
- 详细设计见 [DSG-003](../designs/DSG-003-algorithm-graph-runtime.md)。

## 相关 ADR

- [ADR-002](../decisions/ADR-002-data-inheritance-dict-extension.md)：Data 的多级继承与字典式扩展参数
- [ADR-005](../decisions/ADR-005-data-contract-and-lineage.md)：Data 三层结构、数据契约与血缘追溯
- [ADR-007](../decisions/ADR-007-parallel-loop-checkpoint.md)：DataGraph 并行、循环与检查点执行模型（历史名称；Data/检查点归属已由 ADR-008 修订）
- [ADR-008](../decisions/ADR-008-static-algorithm-graph-runtime.md)：静态算法图、运行态持有 Data 与注解式输入输出
