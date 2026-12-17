# DSG-002 — AlgorithmGraph 设计

- **ID**：DSG-002
- **状态**：draft
- **来源需求**：REQ-001
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 概述

`AlgorithmGraph` 是**静态的算法图定义**，以 `BaseData` 子类为泛型参数，但**不持有 Data、不持有 CheckPointer**。最小单位为**单节点算法图**；多节点算法图由算法图作为节点组装而成，本身也是一个完整算法，可继续作为其他算法图的节点嵌套。输入、输出、超参数通过**用户自定义字段 + `Annotated` 标注**声明；`run()` 由运行态 `AlgorithmGraphRuntime` 调用，运行态根据 Data 与标注完成输入绑定、输出写回与超参数解析。

## 来源需求回顾

REQ-001 要求：

1. 算法图最小单位为单节点算法图，也可封装为多节点算法图；每个算法图是一个完整算法；
2. 算法图的 `nodes` 是算法图的集合；
3. 算法图静态、与 Data 解耦，不持有 Data；Data 由运行态 `AlgorithmGraphRuntime` 持有；
4. Checkpoint 从 Data 中移除，由运行态中的 `CheckPointer` 负责；
5. 算法图的输入/输出用用户自定义字段 + `Annotated` 标注声明：输入来自 Data 的哪个字段，输出去往 Data 的哪个字段以及如何合并；输出必须显式赋值；
6. 算法图的超参数同样使用注解声明；
7. 算法图包含 `run()`，由运行态调用；运行态根据 Data 与标注处理输入、输出和超参数。

## 技术方案

### 1. 静态定义与运行态分离

```
AlgorithmGraph[DataT: BaseData]（静态定义）
  ├─ 声明：inputs / outputs / hyperparams（Annotated 字段）
  ├─ 结构：nodes: dict[str, AlgorithmGraph] / edges / conditional_edges
  ├─ run()：算法入口；叶子图实现算法，复合图默认委托运行态调度节点
  └─ 不持有 Data、不持有 CheckPointer、不持有执行状态

AlgorithmGraphRuntime[DataT]（运行态，见 DSG-003）
  ├─ data: DataT
  ├─ checkpointer: CheckPointer
  └─ 负责绑定、调度、输出归并、检查点
```

- `AlgorithmGraph` 是静态定义：创建后可被多个运行态、多个 Data、多个线程复用；
- 算法图不保存任何 Data 或执行状态；运行时在**每次执行的运行视图**中保存绑定值，避免并发执行互相污染；
- 算法图只描述「算法是什么、需要什么、产出什么」，运行态负责「针对哪份 Data、如何执行」。

### 2. 标注（输入 / 输出 / 超参数）

标注以 `Annotated` 元数据的形式声明在用户自定义字段上。Data 字段引用**不使用字符串**，而是通过框架提供的 `data` 引用代理以属性 / 下标方式表达，例如 `data.table_name`、`data.meta.table_name`、`data.extension["pk.threshold"]`。

```python
from dataclasses import dataclass
from typing import Annotated, Any

@dataclass(frozen=True)
class DataRef:
    """Data 字段引用：从 Data 根开始的访问路径，可链式属性/下标访问。"""
    segments: tuple[str, ...] = ()

    def __getattr__(self, name: str) -> "DataRef":
        if name.startswith("_"):
            raise AttributeError(name)
        return DataRef(self.segments + (name,))

    def __getitem__(self, key: str) -> "DataRef":
        return DataRef(self.segments + (key,))

data = DataRef()   # 模块级引用起点，供算法图声明使用

@dataclass(frozen=True)
class InputField:
    ref: DataRef
    required: bool = True
    default: Any = UNSET

@dataclass(frozen=True)
class OutputField:
    ref: DataRef
    merge: Channel | None = None    # 归并通道；None 表示使用 Data 字段默认通道
    required: bool = True

@dataclass(frozen=True)
class HyperParam:
    ref: DataRef                    # 指向 Data 中的超参数值
    default: Any = UNSET
    description: str = ""
```

引用规则：

- `data.a.b` → `DataRef(("a", "b"))`；`data.extension["pk.threshold"]` 可引用字典中的键（含点号的键用下标访问更明确）；
- 运行态按 `segments` 逐段解析：`BaseModel` 用属性访问，`Mapping` 用键访问；
- `DataRef` 是纯声明，不绑定具体 Data 实例；每次执行时针对运行态当前 Data 解析；
- 引用应指向 Data 中真实存在的字段；运行态在绑定前校验引用与类型，尽早报错；
- 引用天然可用于血缘记录：读取哪些 Data 字段、写入哪些 Data 字段都以 `DataRef` 记录。
- 血缘追溯到最小算法图（叶子图）即可：记录叶子图的输入/输出 `DataRef`；算法图内部如何处理 Data 不纳入血缘。

声明示例（单节点算法图）：

```python
from src.core.data import data

class PrimaryKeyGraph(AlgorithmGraph[TableData]):
    table_name: Annotated[str, InputField(data.table_name)]
    rows: Annotated[list[Row], InputField(data.rows)]
    threshold: Annotated[float, HyperParam(data.extension["pk.threshold"], default=0.8)]
    primary_keys: Annotated[list[str], OutputField(data.primary_keys)]

    def run(self) -> None:
        # 输入与超参数已由运行态绑定到 self；输出必须显式赋值
        self.primary_keys = find_primary_keys(self.table_name, self.rows, self.threshold)
```

标注收集规则：

- 通过 `get_type_hints(cls, include_extras=True)` 或等价方式收集类上声明的 `Annotated` 字段；
- 支持继承：子类继承父类的声明；同名字段由子类覆盖；
- 声明同时用于运行态绑定、类型校验、检查点元数据与血缘记录；
- 一个字段最多带一个 `InputField` / `OutputField` / `HyperParam` 标注，重复标注在类定义或校验时报错。

### 3. 输入语义

- 运行态在调用 `run()` 前，按 `InputField.ref` 从 Data 解析值并绑定到运行视图的对应字段；
- 引用无法解析或类型不兼容 → `DataRefError`；
- 缺失且未提供 `default`、且 `required=True` → `InputBindingError`；
- 运行态按字段声明的类型校验绑定值（可借助 Pydantic `TypeAdapter`）；
- 绑定值默认**深拷贝**，算法图修改输入对象不会影响运行态持有的 Data；
- 输入只读语义由拷贝保证；算法图不应假设输入与 Data 共享引用。

### 4. 输出语义

- 运行态在 `run()` 返回后，读取所有已声明输出字段；
- **输出必须显式赋值**：运行态通过「未赋值」哨兵区分「未赋值」与「赋值为 None」；
- 必填输出未赋值 → `OutputNotAssignedError`；`required=False` 的输出未赋值时跳过；
- 输出值经 `OutputField.ref` 写回 Data；`merge` 指定合并方式（如 `LastValueChannel`、`AppendChannel`、`DictMergeChannel`、`SumChannel`），未指定时使用目标 Data 字段的默认 Channel；同一目标多个输出的归并策略必须一致，否则 `OutputMergeConflictError`；
- 运行态只收集**声明过的输出字段**；`run()` 的返回值不参与输出收集（显式约定：`run()` 应返回 `None`）；
- 同一轮多个算法图输出到同一字段时，由运行态按通道归并；框架不检测冲突，结果由使用者负责；
- 输出在全部活跃算法图执行成功后才写回 Data，算法图执行失败不会留下部分输出。

### 5. 超参数语义

- 运行态在调用 `run()` 前解析所有 `HyperParam` 并绑定到运行视图；
- 解析优先级：运行态显式传入的 `hyperparams` 覆盖值（按算法图字段名匹配）> `HyperParam.ref` 指向的 Data 值 > 标注 `default`；
- 无法解析且无默认值 → `HyperParamMissingError`；
- 运行态按字段类型校验超参数值；
- 解析后的超参数记录到检查点元数据中，便于复现与审计；
- 超参数不写回 Data，除非算法图显式将其声明为输出字段。

### 6. 单节点算法图与多节点算法图

#### 6.1 单节点算法图（最小单位）

- 没有子节点（`nodes` 为空），算法逻辑直接实现在 `run()` 中；
- 是框架的最小算法单位，也是一个完整算法；
- 可以声明输入、输出、超参数，由运行态绑定与写回。

#### 6.2 多节点算法图

- `nodes: dict[str, AlgorithmGraph]`，每个节点都是一个完整的算法图（单节点或多节点）；
- 通过 `add_node(name, graph)`、`add_edge(source, target)`、`add_conditional_edges(source, router, path_map)` 组装；
- 多节点算法图本身也是一个完整算法，可作为更上层算法图的节点嵌套；
- 默认 `run()` 由基类实现：委托运行态按图结构调度节点（超级步、并行、循环）；需要自定义编排时可覆写 `run()`；
- 复合图若声明了输出字段，必须在 `run()` 中显式赋值；不声明输出字段时，输出由各节点算法图的输出标注直接写回 Data；
- 节点名在图内唯一，不可为 `START` / `END`。

边与路由：

- `add_edge(source, target)`：`source` 可为节点或 `START`，`target` 可为节点或 `END`；`source` 为列表表示 fan-in，`target` 为列表表示 fan-out；两端均为列表非法；
- `add_conditional_edges(source, router, path_map=None)`：`router(data: BaseData) -> str | list[str]`，由运行态调用；`path_map` 把路由键映射到节点 / `END`；支持回边形成循环；
- 无出边且无动态路由的节点视为分支终点（隐式 `END`）；
- `START` 为虚拟起点，`END` 为虚拟终点；活跃节点集合为空时执行结束；
- 同一超级步触发同一目标只执行一次；不同超级步触发按次数执行（循环语义）。

示例（多节点算法图，嵌套单节点算法图）：

```python
class TableProfileAndPK(AlgorithmGraph[TableData]):
    table_name: Annotated[str, InputField(data.table_name)]
    rows: Annotated[list[Row], InputField(data.rows)]
    threshold: Annotated[float, HyperParam(data.extension["pk.threshold"], default=0.8)]

    def __init__(self) -> None:
        super().__init__()
        self.add_node("profile", ProfileGraph())
        self.add_node("pk", PrimaryKeyGraph())
        self.add_edge(START, "profile")
        self.add_edge("profile", "pk")
        self.add_edge("pk", END)

    # 默认 run() 由基类提供：运行态按 edges 调度节点；
    # 若需要复合图级输出，可覆写 run() 并显式赋值。
```

### 7. run() 契约

- 签名：`run(self) -> None`；由运行态在绑定输入与超参数后调用；
- 叶子图：在 `run()` 中实现算法，读取绑定到 `self` 的输入/超参数，显式赋值输出字段；
- 复合图：默认由基类 `run()` 委托运行态执行节点；可覆写做自定义编排；
- `run()` 的返回值不参与输出收集；所有输出必须通过声明的输出字段显式赋值；
- `run()` 不得依赖 Data 实例；需要的数据必须通过输入/超参数声明获得；
- `run()` 抛出异常时由运行态捕获并包装为 `AlgorithmExecutionError`，该算法图输出不写回 Data；
- `run()` 的调用是同步的；运行态负责并行调度与异步节点支持（见 DSG-003）。

### 8. 与 BaseData 的关系

- 算法图通过泛型 `AlgorithmGraph[DataT]` 声明其操作的 Data 类型；运行态校验 Data 类型匹配；
- 输入/输出/超参数通过 `DataRef` 指向 Data 字段；Data 的类型校验、Channel 默认值与 `apply_updates` 由 BaseData 提供（DSG-001）；
- 算法图不持有 Data、不调用 `checkpoint()`；检查点由运行态的 CheckPointer 负责；
- 算法图不直接修改 Data；所有写回通过输出标注与运行态归并完成。

### 9. 错误语义

| 错误 | 触发场景 |
| --- | --- |
| `GraphValidationError` | 图结构非法：重复节点名、无效边、条件映射缺失、双列表边、无入口等 |
| `DataRefError` | `DataRef` 指向的 Data 字段不存在、类型不兼容或无法解析 |
| `OutputMergeConflictError` | 同一目标字段的多个输出声明了不同的归并通道 |
| `InputBindingError` | 必填输入字段缺失、类型不兼容或未提供默认值 |
| `OutputNotAssignedError` | 必填输出在 `run()` 返回后未显式赋值 |
| `HyperParamMissingError` | 必填超参数无法从覆盖值 / Data / 默认值解析 |
| `AlgorithmExecutionError` | 算法图 `run()` 抛出异常（包装图路径、节点与原因） |
| `GraphRecursionError` | 超过 `max_steps`，疑似死循环 |
| `DataSchemaMismatchError` | 运行态 Data 类型与算法图声明的 Data 类型不匹配 |

### 10. 模块布局（建议）

```
src/core/data/
  base.py          BaseData
  channel.py       Channel 及内置实现
  errors.py        Data 相关错误
src/core/algorithm_graph/
  annotations.py   InputField / OutputField / HyperParam
  graph.py         AlgorithmGraph 基类与图组装
  errors.py        Graph 相关错误
src/core/runtime/
  runtime.py       AlgorithmGraphRuntime
  binding.py       输入 / 输出 / 超参数绑定
  executor.py      超级步执行引擎
  checkpoint.py    Checkpoint / CheckPointer
  errors.py        Runtime 相关错误
```

### 11. 测试要点

- **标注收集**：继承、覆盖、重复标注、`data.xxx.yyy` 引用解析（属性与 `extension` 键访问）；
- **单节点算法图**：输入绑定、超参数解析优先级、输出显式赋值与写回、未赋值报错；
- **输出归并**：`LastValue` / `Append` / `DictMerge` / `Sum` 通道；多输出同字段按通道归并；
- **多节点算法图**：节点为算法图、fan-out / fan-in、条件路由、循环、`max_steps`；
- **嵌套**：多节点算法图作为上层节点；复合图输出显式赋值；
- **静态复用**：同一静态算法图被不同 Data / 不同运行态执行，互不污染；
- **运行视图隔离**：输入深拷贝、输出未提交前 Data 不变；
- **错误**：缺失输入、未赋值输出、缺失超参数、`run()` 异常、类型不匹配；
- **检查点协作**：由运行态保存/恢复，算法图不持有 Data / CheckPointer。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md`、`docs/architecture/algorithm-graph.md`、`docs/architecture/execution-model.md`、`docs/architecture/data-model.md`
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - 算法图静态化、不持有 Data、输入输出与超参数注解、`run()` 由运行态调用，符合本次需求与 ADR-008；
  - 并行/循环/超级步执行语义沿用 ADR-007，Data 归属与检查点归属由 ADR-008 修订；
  - 与 ADR-001（以 Data 为核心）、ADR-002（多级继承 + 字典扩展）、ADR-005（数据契约与血缘）一致；
  - 可视化、低代码、AI 建图、训练不在本期范围。

## 任务拆分计划

- TSK-005：AlgorithmGraph 基类与注解模型（InputField / OutputField / HyperParam、标注收集）
- TSK-006：算法图组装与校验（节点为算法图、边、条件边、嵌套）
- TSK-007：AlgorithmGraphRuntime 与绑定流程（输入/输出/超参数、Data 持有）
- TSK-008：超级步执行引擎（并行、循环、失败原子性）
- TSK-009：CheckPointer 与检查点存储
- TSK-010：恢复 / 重跑 / 重放 API
- TSK-011：单节点 / 多节点 / 嵌套算法图集成测试

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| 注解机制的反射开销 | 每次运行收集字段注解与类型校验 | 类级缓存声明元数据；运行视图轻量绑定 |
| 输出显式赋值的约束 | 未赋值即报错，开发时可能遗漏 | 明确的 `OutputNotAssignedError`；提供声明校验与测试 |
| 深拷贝输入成本 | 大表输入深拷贝可能较慢 | 默认保证隔离；后续提供只读视图 / 引用计数优化 |
| 静态图与运行视图分离 | 需要额外的执行视图创建逻辑 | 结构共享、字段槽独立；测试覆盖并发复用 |
| 复合图输出语义 | 默认节点输出直接写回 Data，复合图级输出需显式赋值 | 文档明确；提供示例与测试 |
| 注解与 Data 字段耦合 | Data 字段改名会破坏 `DataRef` | 运行前校验引用；错误信息包含引用与图路径 |
