# DSG-001 — BaseData 设计

- **ID**：DSG-001
- **状态**：draft
- **来源需求**：REQ-001
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 概述

`BaseData` 是基于 Pydantic v2 的数据建模基类，统一承载**建模字段**、**`extension` 扩展字典**与**字段通道（Channel）注册表**。它是框架的数据地基，由 `AlgorithmGraphRuntime` 持有；算法图（`AlgorithmGraph`）是静态的，不持有 Data。检查点（Checkpoint）不再属于 BaseData，由运行态中的 `CheckPointer` 负责。

## 来源需求回顾

REQ-001 要求：

1. Data 的基类为 `BaseData`，使用 Pydantic 模型，用于数据建模；
2. 除数据自身的建模字段外，提供 `extension` 字典字段，供用户存放自定义内容；
3. Channel 放在 BaseData 内；Checkpoint 从 BaseData 移除，由 `AlgorithmGraphRuntime` 中的 `CheckPointer` 负责；
4. 设计需覆盖字段语义、通道归并、序列化、错误语义，并可拆分为任务。

## 技术方案

### 1. 类结构与职责

```
BaseData (pydantic.BaseModel)
  ├─ 建模字段：子类定义（元数据层 / 数据内容层）
  ├─ extension: dict[str, JsonValue]
  └─ Channel 注册表（类级，随字段声明构建）
```

BaseData 只负责**数据模型、字段校验、序列化与字段通道注册**；不负责图调度、算法执行、执行位置管理，也不负责检查点的保存与恢复。Data 实例由 `AlgorithmGraphRuntime` 持有；算法图通过输入/输出注解与 Data 交互，不直接持有或修改 Data。

### 2. 字段设计

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| 子类建模字段 | 由子类声明 | 由子类声明 | 元数据层、数据内容层的显式字段，享受 Pydantic 校验与序列化 |
| `extension` | `dict[str, JsonValue]` | `{}` | 框架未预定义的自定义参数；承载长尾字段，实现无侵入扩展；值限定为 JSON 可表示类型 |

推荐配置：

```python
class BaseData(BaseModel):
    model_config = ConfigDict(
        extra="forbid",               # 拒绝未声明字段，避免拼写错误静默通过
        validate_assignment=True,     # 赋值时校验
    )
```

`extension` 的键建议使用命名空间（如 `domain.xxx`、`train.xxx`），避免不同模块冲突。值的类型为 `JsonValue`（Pydantic 内置的 JSON 类型联合，等价于 `None | bool | int | float | str | list[JsonValue] | dict[str, JsonValue]`），在模型构造与赋值时即校验，天然满足序列化与跨进程序列化要求。若需要存放非 JSON 类型，应将其提升为显式建模字段并配置 Pydantic 序列化器，而不是放入 `extension`。

设计取舍：相比 `dict[str, Any]`，`JsonValue` 让「可序列化」从约定变为类型约束，避免把任意对象塞进 `extension` 导致检查点失败；代价是 `extension` 不能直接存放自定义对象、`datetime`、`Path` 等，需要提前转为基础类型或提升为显式字段。

### 3. Channel（通道）

#### 3.1 概念

每个 BaseData 字段对应一个 Channel，作为该字段的**默认归并策略**。算法图不直接修改 Data；运行态收集算法图显式赋值的输出后，按 `OutputField.ref` 定位目标，并以该目标的 Channel 将同一超级步内多个输出归并写回 Data。框架不承担并发冲突检测，多个输出写入同一目标的正确性由使用者负责。

- Channel 声明在 BaseData 内：BaseData 维护类级通道注册表；
- 未显式声明 Channel 的字段默认使用 `LastValueChannel`；
- `extension` 字段默认使用 `DictMergeChannel`；
- 子类通过 `Annotated[..., Channel]` 声明字段通道，也可在类级注册表中覆写；
- **归并策略优先级**：`OutputField.merge`（输出显式指定）> 目标 Data 字段声明的 Channel > 默认 `LastValueChannel`（`extension` 整体默认 `DictMergeChannel`）；
- 同一超级步内多个输出指向同一目标时，所有输出解析出的归并策略必须一致；不一致属于声明冲突，抛 `OutputMergeConflictError`（与不检测的并发写冲突是两回事）。

#### 3.2 接口

```python
class Channel(ABC):
    @abstractmethod
    def reduce(self, current: Any, updates: Sequence[Any]) -> Any:
        """将同一超级步内多个输出对同一目标值（字段或嵌套值）的更新归并为新值。"""
```

内置通道：

| 通道 | 归并语义 | 多写入行为 | 典型用途 |
| --- | --- | --- | --- |
| `LastValueChannel` | 0 个更新保持当前值；1 个更新取该值 | 多个更新时取最后一个，框架不报错 | 普通标量字段、表名、阈值 |
| `AppendChannel` | 列表拼接，保留更新顺序 | 不冲突 | 行集合、日志、字段列表 |
| `DictMergeChannel` | 字典浅合并 | 同一 key 后写入覆盖先写入，框架不报错 | `extension`、映射类字段 |
| `SumChannel` | 数值累加 | 不冲突 | 计数、耗时、累计指标 |
| 自定义 Channel | 用户实现 `reduce` | 由实现决定 | 领域特定归并 |

#### 3.3 声明示例

```python
class TableData(BaseData):
    table_name: str
    columns: list[ColumnMeta] = Field(default_factory=list)
    rows: Annotated[list[Row], AppendChannel()] = Field(default_factory=list)
```

BaseData 通过 `__pydantic_init_subclass__`（或等价钩子）扫描字段的 `Annotated` 元数据，构建 `__channels__` 注册表；读取不到 Channel 时回退为 `LastValueChannel`。

`BaseData.channel_for(ref: DataRef) -> Channel` 按路径解析目标字段的通道：逐段解析嵌套路径，目标字段声明了 Channel 则使用之，否则回退 `LastValueChannel`；`extension` 整体目标使用 `DictMergeChannel`。

#### 3.4 路径级更新归并

运行态把算法图输出写回 Data 时，以 `FieldUpdate` 描述每个输出：

```python
@dataclass(frozen=True)
class FieldUpdate:
    ref: DataRef                 # 目标 Data 字段/嵌套值
    value: Any                   # 算法图显式赋值的输出值
    merge: Channel | None = None # OutputField.merge；None 表示使用 Data 字段默认通道
```

`BaseData.apply_updates(updates: Sequence[FieldUpdate])`：

1. 按 `ref` 解析目标路径：`BaseModel` 按属性、`Mapping` 按键逐段访问；路径不存在或类型不兼容 → `DataRefError`；
2. 为每个目标解析归并策略：`merge` > 目标字段声明的 Channel > 默认 `LastValueChannel`（`extension` 整体默认 `DictMergeChannel`）；
3. 同一目标的所有更新必须解析到同一 Channel，否则 `OutputMergeConflictError`；
4. 按目标分组，取当前值，调用 `Channel.reduce(current, updates)` 得到新值；
5. 把新值写回路径并做 Pydantic 校验，构造新的 BaseData 实例；
6. 以新实例替换运行态持有的 Data（不保留旧引用）。

说明：

- Channel 作用于目标路径上的**值**（叶子值），不是整个 Data；
- 对 `data.extension["key"]` 这类单个字典键的写入，叶子是键值，未显式指定时使用默认 `LastValueChannel`；对 `data.extension` 整体写入时使用 `DictMergeChannel`；
- 嵌套路径穿过 BaseData 子类字段时，按其自身字段通道解析；穿过普通 Pydantic 模型 / 字典时，叶子默认 `LastValueChannel`；
- 运行态传入更新时按算法图路径排序，保证归并顺序可复现。

#### 3.5 多输出语义

- 框架**不检测、不阻断**多个输出写入同一字段的冲突；结果按通道语义或写入顺序决定，使用者需自行保证正确性；
- `DictMergeChannel` 对重复 key 采用后写入覆盖先写入，不报错；
- 多个输出对同一目标显式声明了不同的 `merge` 通道 → `OutputMergeConflictError`（声明冲突，运行态在写回前确定性检测）；
- 算法图不直接修改 Data；所有写入都通过输出注解 + 运行态归并完成；
- 同一算法图对同一字段多次输出不视为框架错误，按正常更新处理。

### 4. 与检查点的边界

- **BaseData 不提供 `checkpoint()` / `restore()`**；检查点由 `AlgorithmGraphRuntime` 中的 `CheckPointer` 负责（详见 [DSG-003](DSG-003-algorithm-graph-runtime.md)）；
- 运行态通过 `data.model_dump(mode="json")` 生成数据快照，通过 `schema.model_validate(snapshot.values)` 恢复；
- 数据快照（`DataSnapshot`）是运行态/检查点模块的 DTO，不是 BaseData 的能力；
- 序列化失败或 schema 不匹配时，由运行态抛出 `DataSchemaMismatchError`。

### 5. 生命周期与可变性

1. **构建**：由构建端写入元数据与数据内容，Pydantic 校验；
2. **持有**：Data 由 `AlgorithmGraphRuntime` 持有，供算法图通过输入注解读取；
3. **消费**：算法图读取运行态注入的输入字段；不直接持有或修改 Data；
4. **输出**：算法图显式赋值输出字段，运行态按输出注解与 Channel 写回 Data；
5. **快照**：运行态 CheckPointer 在检查点保存 / 恢复 Data。

### 6. 算法图对 Data 的访问

- 所有算法图共享运行态持有的同一个 Data 实例，但只能通过输入/输出注解访问；
- 运行态按输入注解从 Data 读取字段并注入算法图；按输出注解把算法图显式赋值的输出写回 Data；
- 框架不为每个算法图复制或隔离 Data；算法图不直接修改 Data；
- 多个算法图在同一轮输出同一字段时，按输出通道归并，框架不做冲突检测或加锁；
- 检查点保存的是运行态提交时的 Data 快照，不记录算法图内部修改历史；
- 血缘记录以最小算法图（叶子图）为粒度，只记录其对 Data 的输入/输出 `DataRef`，不追踪 Data 在算法图内部的流转。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md` 与 `docs/architecture/data-model.md`（Data 数据模型、核心概念）
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - BaseData 是架构中「Data 基类」的实现形态，`extension` 对应扩展参数层；
  - Channel 留在 BaseData 内；Checkpoint 已从 BaseData 移除，由运行态 CheckPointer 承接；
  - 与 ADR-002（多级继承 + 字典扩展）、ADR-005（三层结构、数据契约与血缘）一致；
  - 算法图静态化、运行态持有 Data、注解输入输出等由 ADR-008 / DSG-002 承接。

## 任务拆分计划

- TSK-001：BaseData 基类与 Pydantic 配置（字段、`extension`、schema 版本）
- TSK-002：Channel 体系与路径级字段通道解析（内置通道、Annotated 声明、归并策略解析与冲突校验）
- TSK-003：Data 序列化接口（供运行态 CheckPointer 使用）
- TSK-004：BaseData / Channel / 序列化单元测试

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| Pydantic v2 依赖 | 框架核心依赖 Pydantic 版本 | 锁定主版本；在 CI 中覆盖最低支持版本 |
| 字典扩展缺少静态校验 | `extension` 键值不受 Pydantic 字段校验 | 命名空间约定 + review；关键参数成熟后提升为显式字段 |
| Channel 元数据机制 | 依赖 Pydantic `Annotated` 元数据扫描，需与版本行为绑定 | 用单元测试锁定；提供类级显式注册作为回退 |
| 大对象序列化成本 | CheckPointer 全量序列化可能成为性能瓶颈 | 预留外置引用 / 增量策略；实现阶段先测量 |
| schema 演进 | 字段变更导致旧快照无法恢复 | schema_version 校验；后续提供迁移钩子 |
| 多输出冲突 | 并行算法图输出同一字段可能互相覆盖 | 由使用者保证正确性；输出按通道归并，框架不检测冲突 |
| `OutputField.merge` 与 Data 字段 Channel 不一致 | 同一目标多个输出声明不同归并策略，语义不确定 | 同一目标的归并策略必须一致，否则 `OutputMergeConflictError` |
