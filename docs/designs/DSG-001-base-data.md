# DSG-001 — BaseData 设计

- **ID**：DSG-001
- **状态**：draft
- **来源需求**：REQ-001
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 概述

`BaseData` 是基于 Pydantic v2 的数据建模基类，统一承载三类能力：**建模字段**、**`extension` 扩展字典**、**字段通道（Channel）与检查点（Checkpoint）**。它是整个框架的数据地基，也是 DataGraph 持有的共享 Data 与检查点数据快照的基础。

## 来源需求回顾

REQ-001 要求：

1. Data 的基类为 `BaseData`，使用 Pydantic 模型，用于数据建模；
2. 除数据自身的建模字段外，提供 `extension` 字典字段，供用户存放自定义内容；
3. Channel 放在 BaseData 内，Checkpoint 也作为 BaseData 的能力；
4. 设计需覆盖字段语义、并行归并、快照 / 恢复、序列化与错误语义，并可拆分为任务。

## 技术方案

### 1. 类结构与职责

```
BaseData (pydantic.BaseModel)
  ├─ 建模字段：子类定义（元数据层 / 数据内容层）
  ├─ extension: dict[str, JsonValue]
  ├─ Channel 注册表（类级，随字段声明构建）
  └─ 检查点能力：checkpoint() / restore()
```

BaseData 只负责**数据模型、字段更新归并、数据快照与恢复**；不负责图调度、节点执行与执行位置管理。执行位置（next_nodes、step 等）由 DataGraph 的 Checkpoint 承载。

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
        validate_assignment=True,     # 赋值时校验（节点可直接修改 Data）
    )
```

`extension` 的键建议使用命名空间（如 `domain.xxx`、`train.xxx`），避免不同模块冲突。值的类型为 `JsonValue`（Pydantic 内置的 JSON 类型联合，等价于 `None | bool | int | float | str | list[JsonValue] | dict[str, JsonValue]`），在模型构造与赋值时即校验，天然满足检查点持久化与跨进程序列化要求。若需要存放非 JSON 类型，应将其提升为显式建模字段并配置 Pydantic 序列化器，而不是放入 `extension`。

设计取舍：相比 `dict[str, Any]`，`JsonValue` 让「可序列化」从约定变为类型约束，避免把任意对象塞进 `extension` 导致检查点失败；代价是 `extension` 不能直接存放自定义对象、`datetime`、`Path` 等，需要提前转为基础类型或提升为显式字段。

> 说明：`BaseData` 不设置 `frozen=True`，节点可直接修改共享 Data；因此 `extension` 等可变字段的内部修改不会触发 Pydantic 校验，框架不做额外校验或保护。

### 3. Channel（通道）

#### 3.1 概念

每个 BaseData 字段对应一个 Channel。Channel 定义**节点返回的字段更新如何归并**；框架不承担并发冲突检测，并发写入的正确性由使用者负责（见「并发写入语义」）。

- Channel 声明在 BaseData 内：BaseData 维护类级通道注册表；
- 未显式声明 Channel 的字段默认使用 `LastValueChannel`；
- `extension` 字段默认使用 `DictMergeChannel`；
- 子类通过 `Annotated[..., Channel]` 声明字段通道，也可在类级注册表中覆写。

#### 3.2 接口

```python
class Channel(ABC):
    @abstractmethod
    def reduce(self, current: Any, updates: Sequence[Any]) -> Any:
        """将同一超级步内多个节点对同一字段的更新归并为新值。"""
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

#### 3.4 更新归并算法

`BaseData.apply_updates(updates)`：

1. 校验每个更新的字段名均存在于模型中，未知字段直接报错；
2. 按字段分组，得到每个字段的更新列表；
3. 按 Channel 的 `reduce` 计算新值；多个更新按通道语义合并，不检测冲突；
4. 用 Pydantic 校验归并结果，构造新的 BaseData 实例；
5. 以新实例替换图中的共享 Data（不保留旧引用）。

DataGraph 传入更新时按节点 id 排序，保证归并顺序可复现。

#### 3.5 并发写入语义

- 框架**不检测、不阻断**并行写入冲突；同一字段被多个节点写入时，结果按通道语义或写入时序决定，使用者需自行保证并发正确性；
- `DictMergeChannel` 对重复 key 采用后写入覆盖先写入，不报错；
- 节点可直接修改共享 Data；Channel 仅作用于节点返回的字段更新，不用于保护直接修改；
- 同一节点对同一字段重复写入不视为框架错误，按正常更新处理。

### 4. 检查点能力

#### 4.1 DataSnapshot

```python
class DataSnapshot(BaseModel):
    snapshot_id: str
    schema_id: str              # 类路径或显式声明的稳定标识
    schema_version: str         # BaseData.schema_version
    values: dict[str, Any]      # BaseData 全量字段（含 extension）
    created_at: datetime
```

#### 4.2 BaseData 方法

```python
class BaseData(BaseModel):
    schema_version: ClassVar[str] = "1"

    def checkpoint(self, *, snapshot_id: str | None = None) -> DataSnapshot:
        """生成数据快照；不包含执行位置（由 DataGraph Checkpoint 承载）。"""

    @classmethod
    def restore(cls, snapshot: DataSnapshot) -> Self:
        """从快照恢复；校验 schema_id 与 schema_version。"""
```

#### 4.3 序列化与恢复

- 序列化：`model_dump(mode="json")`；对非 JSON 类型使用 Pydantic 字段序列化器；
- 反序列化：`model_validate(snapshot.values)`，恢复后重新执行 Pydantic 校验；
- 校验失败或 schema 不匹配 → `DataSchemaMismatchError`；
- 快照应为深拷贝，恢复产生独立实例，不共享可变对象引用。

#### 4.4 大对象优化（设计预留）

Data 可能包含大表、大数组。检查点每次全量序列化开销较高，预留两种优化：

1. **外置引用**：大字段通过 `PayloadStore` 保存为内容寻址对象，快照中只存 `PayloadRef`；
2. **增量通道**：`AppendChannel` 等可记录增量；全量快照仍用于恢复基线。

本期设计只定义接口，不强制实现；实现阶段可先采用全量快照，后续按性能数据优化。

### 5. 生命周期与不可变性

1. **构建**：由构建端写入元数据与数据内容，Pydantic 校验；
2. **消费**：节点读取共享的 BaseData，并可直接修改其字段；
3. **归并**：节点返回部分更新，由 `apply_updates` 经 Channel 归并；
4. **快照**：`checkpoint()` 生成 `DataSnapshot`；
5. **恢复**：`restore()` 生成新实例，用于断点续跑或重放。

### 6. 节点对 Data 的访问

- 所有节点共享同一个 BaseData 实例（由 DataGraph 持有），节点可直接读取、直接修改；
- 框架不为每个节点复制或隔离 Data；节点修改对后续节点可见；
- 并行节点同时修改同一字段时，框架不做冲突检测或加锁，结果由使用者负责；
- 节点也可返回字段更新，由 `apply_updates` 经 Channel 归并；直接修改与返回更新可以并存；
- 检查点保存的是超级步提交时的 Data 快照，不记录节点级细粒度修改历史。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md` 与 `docs/architecture/data-model.md`（Data 数据模型、核心概念）
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - BaseData 是架构中「Data 基类」的实现形态，`extension` 对应扩展参数层；
  - Channel 与检查点能力放在 BaseData 内，符合本次需求；
  - 与 ADR-002（多级继承 + 字典扩展）、ADR-005（三层结构、契约与血缘）一致；
  - 并行归并的执行语义由 ADR-007 / DSG-002 承接。

## 任务拆分计划

- TSK-001：BaseData 基类与 Pydantic 配置（字段、`extension`、schema 版本）
- TSK-002：Channel 体系与字段通道注册（内置通道、Annotated 声明、更新归并）
- TSK-003：DataSnapshot 与检查点序列化 / 恢复
- TSK-004：BaseData / Channel / Snapshot 单元测试

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| Pydantic v2 依赖 | 框架核心依赖 Pydantic 版本 | 锁定主版本；在 CI 中覆盖最低支持版本 |
| 字典扩展缺少静态校验 | `extension` 键值不受 Pydantic 字段校验 | 命名空间约定 + review；关键参数成熟后提升为显式字段 |
| Channel 元数据机制 | 依赖 Pydantic `Annotated` 元数据扫描，需与版本行为绑定 | 用单元测试锁定；提供类级显式注册作为回退 |
| 大对象快照成本 | 全量序列化可能成为性能瓶颈 | 预留 PayloadStore / 增量通道；实现阶段先测量 |
| schema 演进 | 字段变更导致旧快照无法恢复 | schema_version 校验；后续提供迁移钩子 |
| 节点直接修改共享 Data | 并行节点可能互相覆盖，且字段级赋值可校验、容器内部修改不可校验 | 由使用者保证并发正确性；文档明确直接修改与返回更新并存，必要时用检查点定位 |
