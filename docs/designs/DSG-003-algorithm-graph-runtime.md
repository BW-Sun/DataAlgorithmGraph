# DSG-003 — AlgorithmGraphRuntime 设计

- **ID**：DSG-003
- **状态**：draft
- **来源需求**：REQ-001
- **创建时间**：2026-12-17T22:34:24+08:00
- **创建者**：AI

## 概述

`AlgorithmGraphRuntime` 是算法图的**运行态调度器**：持有共享 `Data` 与 `CheckPointer`，负责解析算法图的注解、绑定输入/输出/超参数、调用算法图 `run()`、按图结构调度节点（超级步、并行、循环）、写回输出并保存检查点。静态算法图与 Data 解耦，因此同一静态算法图可被不同运行态应用于不同 Data。

## 来源需求回顾

REQ-001 要求：

1. 算法图静态、不持有 Data；Data 由运行态持有；
2. 运行态根据 Data 与算法图标注处理输入、输出和超参数；
3. 运行态支持并行、循环，以及检查点、恢复与从指定节点重跑；
4. Checkpoint 从 Data 中移除，由运行态中的 `CheckPointer` 负责；
5. 不同 Data 可应用到不同的静态算法图（同一算法图可复用于不同 Data）。

## 技术方案

### 1. 总体结构

```
AlgorithmGraphRuntime[DataT: BaseData]
  ├─ data: DataT                    # 运行态持有共享 Data
  ├─ checkpointer: CheckPointer     # 检查点组件
  ├─ config: RuntimeConfig          # max_steps、并发度、是否拷贝输入等
  └─ run(graph, ...)                # 绑定 -> 执行 -> 写回 -> 检查点
```

模块职责：

| 模块 | 职责 |
| --- | --- |
| `AlgorithmGraphRuntime` | 持有 Data / CheckPointer；对外 run / resume / rerun / 状态查询 |
| `BindingResolver` | 按 `Annotated` 声明绑定输入、超参数，收集输出 |
| `SuperstepExecutor` | 按图结构执行节点：超级步、并行、条件路由、循环保护 |
| `CheckPointer` | 检查点保存、加载、历史查询；默认内存实现 |
| `AlgorithmGraph`（DSG-002） | 静态图定义、注解声明、`run()` |
| `BaseData`（DSG-001） | 数据模型、字段通道、序列化 |

### 2. 运行态职责

- **持有 Data**：运行态创建时接收或替换 Data；算法图不持有 Data；
- **绑定**：调用算法图前解析输入/超参数，绑定到运行视图；
- **调度**：复合图按边与条件路由执行节点；支持并行、循环、`max_steps`；
- **写回**：收集算法图显式赋值的输出，按输出标注与 Channel 归并后写回 Data；
- **检查点**：每个超级步成功结束后保存 Checkpoint；失败不提交；
- **恢复**：从检查点恢复 Data 与执行位置，支持 resume / rerun_from / replay；
- **观测**：统一日志、异常包装、监控/血缘钩子（可选 Observer）。

### 3. 与 AlgorithmGraph 的协作流程

```
runtime.run(graph, thread_id="t1")
  │
  ├─ 1. 校验：graph.data_type 与 runtime.data 类型一致
  ├─ 2. 创建运行视图（静态图结构共享，字段槽独立）
  ├─ 3. 绑定输入与超参数（按 Annotated 声明）
  ├─ 4. 调用 graph.run()
  │      ├─ 叶子图：执行算法逻辑
  │      └─ 复合图：默认 run() 委托运行态调度节点（超级步）
  ├─ 5. 校验必填输出已显式赋值，收集输出
  ├─ 6. 按输出标注与 Channel 归并，写回 runtime.data
  ├─ 7. 保存 Checkpoint（data 快照 + 执行位置 + 超参数 + 指纹）
  └─ 8. 返回 runtime.data
```

关键约束：

- 算法图运行在**运行视图**上，静态图对象不被修改；同一静态图可被多个运行态/线程复用；
- 运行态为每次图执行创建运行视图；输入值深拷贝，避免算法图通过输入引用修改 Data；
- 输出只在执行成功后写回；算法图内部不直接修改 Data。

### 4. 超级步执行模型

复合算法图按 LangGraph / Pregel 风格的超级步执行：

```
active = 入口节点集合
step = 0
while active:
    if step >= max_steps: raise GraphRecursionError
    运行态读取当前 Data 作为本轮只读输入快照
    并行执行 active 中的算法图：
        - 为每个节点创建运行视图
        - 绑定输入/超参数
        - 调用 node.run()
        - 收集显式赋值输出
    若任一节点失败：丢弃本轮全部输出，不写检查点，Data 保持上一提交状态
    将本轮全部输出按节点路径排序、经 Channel 归并写回 Data（构造新 Data）
    active = 根据静态边 / 条件路由 / 动态路由计算下一批节点
    保存 Checkpoint
    step += 1
```

#### 4.1 并行

- 同一超级步内，多个活跃节点读取同一份 Data 快照并行执行；
- 同步节点由线程池执行，异步节点由事件循环执行；
- 输出在超级步结束时统一归并；框架不做冲突检测或加锁，多节点写同一字段由使用者负责；
- 归并顺序按节点路径排序，保证同一实现下可复现。

#### 4.2 fan-out / fan-in

- fan-out：一个节点的出边指向多个节点 → 多个节点在同一超级步并行；
- fan-in：多个上游在同一超级步完成后，汇聚节点在下一超级步执行一次；
- 上游在不同超级步完成时，汇聚节点按触发次数执行；需要「等待全部」语义时由条件边 / 计数器实现。

#### 4.3 循环与终止

- 条件边可指向祖先节点形成循环；支持动态路由（如 `Command.goto`）；
- `max_steps` 保护，超限抛 `GraphRecursionError`；
- 终止：活跃节点集合为空，或所有分支到达 `END`；
- 循环计数、重试次数等由算法图通过输出写回 Data，路由器从 Data 读取。

#### 4.4 失败语义

- 任一节点 / 路由 / 绑定失败 → 抛出带图路径、节点与步骤的异常；
- 本轮已产生的输出全部丢弃，不写回 Data、不写检查点；
- 由于算法图不直接修改 Data，运行态可将 Data 保持为上一超级步提交的状态，实现超级步级原子性；
- 用户可修正后从上一检查点恢复，或从指定节点重跑。

### 5. 绑定算法

#### 5.1 输入

1. 读取节点声明的 `InputField`；
2. 按 `InputField.ref`（`data.xxx.yyy` 生成的 `DataRef`）从当前 Data 解析值：`BaseModel` 字段按属性、`Mapping` 按 key 逐段访问；
3. 引用无法解析或类型不兼容 → `DataRefError`；
4. 缺失时使用 `default`，否则 `required=True` 抛 `InputBindingError`；
5. 按声明类型校验并深拷贝绑定到运行视图。

#### 5.2 超参数

1. 读取 `HyperParam` 声明；
2. 解析优先级：`run(hyperparams=...)` 覆盖值（按算法图字段名匹配）> `HyperParam.ref` 指向的 Data 值 > `default`；
3. 无法解析且无默认值 → `HyperParamMissingError`；
4. 按声明类型校验并绑定；解析结果记录到 Checkpoint 元数据。

#### 5.3 输出

1. `run()` 返回后，逐个检查声明的 `OutputField`；
2. 未赋值且 `required=True` → `OutputNotAssignedError`；未赋值且非必填则跳过；
3. 收集 `(ref, value, merge)` 为 `FieldUpdate`，按 `DataRef` 分组；
4. 在超级步结束时解析每个目标的归并策略（`merge` > 目标字段 Channel > 默认 `LastValueChannel`；`extension` 整体默认 `DictMergeChannel`）；同一目标多个输出的策略不一致 → `OutputMergeConflictError`；
5. 用 Pydantic 校验并构造新 Data，替换运行态的 Data。

#### 5.4 血缘记录（最小算法图粒度）

- 血缘记录以**最小算法图**（叶子节点，没有子节点、在 `run()` 中直接实现算法的算法图）为粒度；
- 每次叶子算法图执行，运行态记录一条血缘记录：

```python
class LineageRecord(BaseModel):
    thread_id: str
    step: int
    graph_path: str                      # 如 "profile/pk"
    graph_type: str                      # 最小算法图类型
    inputs: list[DataRef]                # 按 InputField.ref 记录
    outputs: list[DataRef]               # 按 OutputField.ref 记录
    hyperparams: list[DataRef] = []      # 按 HyperParam.ref 记录（可选）
    status: Literal["success", "failed"]
```

- 血缘**只记录最小算法图对 Data 的读取与写入关系**；算法图 `run()` 内部如何处理 Data、中间产生什么，不纳入血缘；
- 复合算法图不单独产生血缘节点，其血缘由其最小算法图节点的记录组成；通过 `graph_path` 可还原嵌套层级；
- 血缘来自 `Annotated` 声明（`DataRef`），不依赖运行时对 Data 字段的读写插桩；
- 血缘记录可随 Checkpoint 保存，供查询、审计与后续可视化使用；最小算法图粒度之外不做细粒度追踪。

### 6. 检查点（CheckPointer）

#### 6.1 Checkpoint 模型

```python
class ExecutionFrame(BaseModel):
    graph_path: str                     # 当前图路径，如 "root/profile"
    next_nodes: list[str] = []          # 下一步待执行节点
    step: int = 0

class Checkpoint(BaseModel):
    checkpoint_id: str
    thread_id: str
    parent_checkpoint_id: str | None = None
    step: int
    created_at: datetime
    graph_fingerprint: str
    data_schema_id: str
    data_schema_version: str
    data: dict[str, JsonValue]          # Data 序列化快照
    position: list[ExecutionFrame] = [] # 嵌套图的执行位置
    hyperparams: dict[str, JsonValue] = {}
    source: Literal["step", "update", "rerun", "replay"] = "step"
    metadata: dict[str, JsonValue] = {}
```

- `data` 为 `runtime.data.model_dump(mode="json")` 的结果；恢复时 `data_type.model_validate(data)`；
- `position` 记录嵌套图的执行位置，支持从指定图路径/节点继续；
- `graph_fingerprint` 由图结构、算法图类、Data 类型与版本计算，恢复时校验；
- Checkpoint 属于运行态，不属于 BaseData。

#### 6.2 CheckPointer 接口

```python
class CheckPointer(Protocol):
    def save(self, checkpoint: Checkpoint) -> None: ...
    def load(self, thread_id: str, checkpoint_id: str | None = None) -> Checkpoint | None: ...
    def latest(self, thread_id: str) -> Checkpoint | None: ...
    def history(self, thread_id: str) -> list[Checkpoint]: ...
```

- 默认 `InMemoryCheckPointer`；文件 / SQLite / 数据库实现留作后续扩展；
- 每个超级步成功结束后保存一次检查点；
- 支持保留策略（最近 N 个）与线程隔离；
- 恢复时校验 Data schema 与图指纹，不匹配抛 `CheckpointIncompatibleError` / `DataSchemaMismatchError`。

### 7. 运行态对外 API

```python
class AlgorithmGraphRuntime(Generic[DataT]):
    def __init__(
        self,
        data: DataT,
        *,
        checkpointer: CheckPointer | None = None,
        max_steps: int = 25,
    ) -> None: ...

    @property
    def data(self) -> DataT: ...

    def set_data(self, data: DataT) -> None:
        """替换运行态持有的 Data；静态算法图可复用于新的 Data。"""

    def run(
        self,
        graph: AlgorithmGraph[DataT],
        *,
        thread_id: str | None = None,
        hyperparams: Mapping[str, Any] | None = None,
    ) -> DataT: ...

    async def arun(
        self,
        graph: AlgorithmGraph[DataT],
        *,
        thread_id: str | None = None,
        hyperparams: Mapping[str, Any] | None = None,
    ) -> DataT: ...

    def resume(
        self,
        graph: AlgorithmGraph[DataT],
        *,
        thread_id: str,
        checkpoint_id: str | None = None,
    ) -> DataT: ...

    def rerun_from(
        self,
        graph: AlgorithmGraph[DataT],
        *,
        thread_id: str,
        node_path: str,
        checkpoint_id: str | None = None,
        data_patch: Mapping[str, Any] | None = None,
        new_thread: bool = False,
    ) -> DataT: ...

    def replay(self, graph: AlgorithmGraph[DataT], *, thread_id: str, checkpoint_id: str) -> DataT: ...
    def get_checkpoint(self, thread_id: str, checkpoint_id: str | None = None) -> Checkpoint | None: ...
    def history(self, thread_id: str) -> list[Checkpoint]: ...
```

示例：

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
```

### 8. 恢复、调整与重跑

| 操作 | 语义 |
| --- | --- |
| `get_checkpoint` / `history` | 查询当前线程最新/历史检查点 |
| `resume(graph, thread_id, checkpoint_id=None)` | 恢复 Data 与执行位置，从检查点的 `next_nodes` 继续 |
| `set_data` + `run` | 用新 Data 重新运行静态算法图 |
| `rerun_from(graph, thread_id, node_path, ...)` | 找到目标节点执行前的检查点，恢复 Data，应用可选 `data_patch`，将活跃节点设为该节点后重跑；`new_thread=True` 时 fork 新线程保留原历史 |
| `replay(graph, thread_id, checkpoint_id)` | 从指定检查点重放，生成新的检查点分支 |

说明：

- `node_path` 使用图路径，例如 `"pk"` 或 `"profile/pk"`；
- 默认重跑整个超级步（避免并行兄弟节点输出丢失）；节点级重跑需显式选项并在文档/API 中标注风险；
- `data_patch` 通过 BaseData 的 `apply_updates` 归并，不检测冲突；
- 恢复/重跑前校验 `graph_fingerprint`、Data schema 与版本。

### 9. 并发与静态图复用

- 静态 `AlgorithmGraph` 是不可变定义，可被多个运行态/线程共享；
- 每个运行态持有自己的 Data 与 CheckPointer；同一运行态的 `data` 为可变状态，**不保证并发调用 `run` 的线程安全**；
- 同一份 Data 需要并发执行时，应为每个执行上下文创建独立运行态（或由使用者同步）；
- 运行视图隔离各次执行的字段绑定；输入深拷贝避免算法图修改 Data。

### 10. 观测与扩展点（设计预留）

运行态提供可选 `RuntimeObserver`：

- `on_graph_start / on_graph_end`
- `on_superstep_start / on_superstep_end`
- `on_checkpoint`
- `on_error`

用于统一日志、监控、血缘与后续可视化查询；不改变执行语义。

### 11. 错误语义

| 错误 | 触发场景 |
| --- | --- |
| `GraphValidationError` | 图结构非法 |
| `DataRefError` | `DataRef` 指向的 Data 字段不存在、类型不兼容或无法解析 |
| `OutputMergeConflictError` | 同一目标字段的多个输出声明了不同的归并通道 |
| `InputBindingError` | 输入字段/路径缺失 |
| `OutputNotAssignedError` | 必填输出未显式赋值 |
| `HyperParamMissingError` | 超参数缺失 |
| `AlgorithmExecutionError` | 算法图 `run()` 抛出异常 |
| `GraphRecursionError` | 超过 `max_steps` |
| `CheckpointNotFoundError` | 指定 thread / checkpoint 不存在 |
| `CheckpointIncompatibleError` | 图指纹不匹配 |
| `DataSchemaMismatchError` | Data 类型 / schema / 版本不匹配 |

### 12. 模块布局（建议）

```
src/core/runtime/
  runtime.py        AlgorithmGraphRuntime
  binding.py        BindingResolver（输入/输出/超参数）
  executor.py       SuperstepExecutor（并行/路由/循环）
  checkpoint.py     Checkpoint / CheckPointer / InMemoryCheckPointer
  observer.py       RuntimeObserver
  errors.py         Runtime 相关错误
```

### 13. 测试要点

- **运行态持有 Data**：构造、替换 Data、静态图跨 Data 复用；
- **绑定**：输入路径解析、默认值、深拷贝、超参数优先级、输出未赋值报错；
- **超级步**：并行 fan-out、fan-in、条件路由、循环、`max_steps`；
- **原子性**：节点失败时本轮输出不写回、Data 保持上一提交状态；
- **检查点**：每步保存、恢复、历史查询；
- **重跑**：`rerun_from`、`replay`、fork 新线程、`data_patch`；
- **静态图复用**：同一图多个运行态互不污染；
- **兼容性**：图指纹 / Data schema 不匹配报错；
- **异步**：同步 / 异步节点混用、`arun`。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md`、`docs/architecture/execution-model.md`、`docs/architecture/algorithm-graph.md`、`docs/architecture/data-model.md`
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - 运行态持有 Data 与 CheckPointer，算法图静态解耦，符合本次需求与 ADR-008；
  - 并行/循环/超级步执行模型沿用 ADR-007，Data 归属与检查点归属由 ADR-008 修订；
  - 与 ADR-001、ADR-002、ADR-005 一致。

## 任务拆分计划

- TSK-007：AlgorithmGraphRuntime 与绑定流程（输入/输出/超参数、Data 持有）
- TSK-008：超级步执行引擎（并行、循环、失败原子性）
- TSK-009：CheckPointer 与检查点存储
- TSK-010：恢复 / 重跑 / 重放 API
- TSK-011：集成测试（静态图复用、跨 Data 执行、观测钩子）

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| 运行态并发安全 | 同一运行态持有可变 Data，不保证并发 run 安全 | 每个执行上下文一个运行态；文档明确 |
| 输入深拷贝开销 | 大表深拷贝成本 | 默认保证隔离；后续只读视图 / 引用计数优化 |
| 检查点体积 | 每步全量 Data 快照 | 大字段外置引用；保留策略；后续增量快照 |
| 静态图变更 | 旧检查点可能不兼容 | graph_fingerprint + schema_version 校验 |
| 嵌套执行位置 | 复合图嵌套时位置记录复杂 | 使用图路径 + 执行帧；测试覆盖嵌套恢复 |
| 并行输出归并 | 多节点写同一字段可能覆盖 | 按通道归并、按路径排序；不做冲突检测，由使用者负责 |
