# DSG-002 — DataGraph 设计

- **ID**：DSG-002
- **状态**：draft
- **来源需求**：REQ-001
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 概述

`DataGraph` 参考 LangGraph `StateGraph` 的构建与执行模型，泛型参数为 `BaseData` 子类，图本身持有共享的 Data 实例；通过「添加节点 / 添加边 / 添加条件边」构建图，编译后执行。支持并行扇出与汇聚、条件路由与循环、超级步检查点、断点续跑、从指定节点重跑与调试。

## 来源需求回顾

REQ-001 要求：

1. DataGraph 参考 LangGraph StateGraph 结构；
2. 支持并行、循环；
3. 支持 Checkpoint：用户跑过一轮算法后调整数据，从某个节点重新跑、调试；
4. Channel 在 BaseData 内，Checkpoint 是 BaseData 的能力；
5. 设计需覆盖图模型、执行语义、检查点、接口、错误与测试要点。

## 技术方案

### 1. 总体结构

```
DataGraph[DataT: BaseData]（构建器，泛型参数为 Data 类型）
  ├─ data: DataT                  # 图自身持有共享 Data 实例
  ├─ nodes / edges / conditional_edges
  ├─ add_node / add_subgraph / add_edge / add_conditional_edges
  └─ compile(checkpointer, max_steps) ──► CompiledDataGraph
                                             ├─ GraphEngine（超级步调度）
                                             ├─ BaseData.apply_updates（通道归并）
                                             └─ CheckpointStore（检查点存储）
```

模块职责：

| 模块 | 职责 |
| --- | --- |
| `DataGraph[DataT]` | 图构建、静态校验、编译；持有共享的 `DataT` 实例 |
| `CompiledDataGraph` | 对外执行入口：invoke / ainvoke / stream / 状态查询 / 恢复 / 重跑 |
| `GraphEngine` | 超级步调度、并行执行、路由解析、循环保护 |
| `CheckpointStore` | 检查点读写接口，默认内存实现 |
| `BaseData`（DSG-001） | 数据模型、字段通道、数据快照 / 恢复 |

### 2. 图模型

#### 2.1 节点

- 节点名在图中唯一，不可为 `START` / `END`；
- 节点为同步或异步函数，签名：

```python
NodeFunc = Callable[[BaseData, NodeContext], NodeResult | Awaitable[NodeResult]]
NodeResult = Mapping[str, Any] | Command | None
```

- 节点接收**共享 Data 实例**，可直接读取、直接修改 Data；
- 节点也可通过返回值提交部分更新；直接修改与返回更新可以并存；
- 框架不检测、不阻断并行写入冲突，由使用者负责并发正确性；
- `None` 表示无更新、无动态路由；
- `Command(update=..., goto=...)` 表示更新数据并动态指定下一节点。

```python
class Command(BaseModel):
    update: dict[str, Any] = Field(default_factory=dict)
    goto: str | list[str] | None = None
```

`NodeContext` 提供 `node_id`、`step`、`thread_id`、`checkpoint_id`、日志与配置等运行时信息；其中 `checkpoint_id` 为本次运行开始时最近一次检查点的标识（节点执行前新检查点尚未生成）。

#### 2.2 边

- `add_edge(source, target)`：
  - `source` 为节点 / `START`，`target` 为节点 / `END`；
  - `source` 为列表、`target` 为单节点：**fan-in**，目标在多个上游于同一超级步完成后执行一次；
  - `source` 为单节点、`target` 为列表：**fan-out**，多个目标在同一超级步并行执行；
  - 两端均为列表：非法（避免语义歧义），编译期报错；
  - 同一节点可有多条出边，等价于 fan-out。
- `add_conditional_edges(source, router, path_map=None)`：
  - `router(data: BaseData) -> str | list[str]`，返回路由键或目标节点名；
  - `path_map` 将路由键映射到目标节点 / `END`；未提供时路由键须为节点名或 `END`；
  - 支持回边，即循环。
- 无出边且无动态路由的节点视为分支终点（隐式 `END`）。
- 多条入边在同一超级步触发同一目标时，目标只执行一次；不同超级步触发则按触发次数执行（循环语义）。

#### 2.3 入口与结束

- `START` 为虚拟起点；`add_edge(START, node)` 或 `set_entry_point(node)`；
- 多个 `START` 出边 → 并行入口；
- `END` 为虚拟终点；当活跃节点集合为空时执行结束，而非某个分支先到 `END` 就全局结束。

### 3. 节点契约

1. **共享 Data**：节点接收 DataGraph 持有的 Data 实例，可直接修改；
2. **返回更新**：也可返回字段名到值的映射，由 BaseData 的 Channel 归并；
3. **类型校验**：更新值必须通过 Pydantic 校验；
4. **异常**：节点异常向上抛出，由引擎包装为 `NodeExecutionError(node_id, step, cause)`；
5. **确定性**：同一输入、同一节点实现应产生相同输出；随机性由节点自行记录种子；
6. **异步**：支持同步函数与协程函数；异步节点通过 `ainvoke` / 事件循环执行。

### 4. 超级步执行模型

参考 LangGraph 的 Pregel / 超级步（superstep）模型：

```
初始化 data（输入数据或检查点）
step = 0
next_nodes = 入口节点集合
while next_nodes:
    if step >= max_steps: raise GraphRecursionError
    并行执行 next_nodes 中的活跃节点（节点直接读写 graph.data）
    收集结果（更新 / Command / None）
    graph.data = graph.data.apply_updates(按节点 id 排序的更新)   # 通道归并
    next_nodes = resolve_next(已完成节点的静态边 / 条件边 / Command.goto)
    保存 Checkpoint(data=graph.data 的快照, next_nodes, step, thread_id)
    step += 1
返回 graph.data
```

#### 4.1 并行

- 同一超级步内，所有活跃节点共享同一个 Data 实例并并行执行；节点可直接修改 Data；
- 同步节点使用线程池（`max_workers` 可配置），异步节点使用事件循环；
- 节点返回的更新经 BaseData 的 Channel 归并；直接修改不经过 Channel；
- 框架不做冲突检测或加锁；并行节点同时写同一字段时结果由使用者负责；
- 归并顺序按节点 id 排序，保证同一实现下可复现。

#### 4.2 fan-out / fan-in

- **fan-out**：一个节点出边指向多个目标 → 目标在同一超级步并行；
- **fan-in**：多个上游在同一超级步完成后，汇聚节点在下一超级步执行一次；
- 若上游在不同超级步完成，汇聚节点按触发次数执行；需要「等待全部」语义时，由条件边 / 计数器实现。

#### 4.3 循环与终止

- 条件边可指向祖先节点，形成循环；
- `Command.goto` 支持动态跳转（如重试到指定节点）；
- 循环保护：`max_steps`（默认 25，可全局或单次运行配置）；超过即抛 `GraphRecursionError`；
- 终止：活跃节点集合为空，或所有分支到达 `END`；
- 循环计数、重试次数等由算法写入 Data（显式字段或 `extension`），由路由器读取。

#### 4.4 失败语义

- 一个超级步内任一节点 / 路由 / 通道归并失败 → 抛出带节点 id 与 step 的异常，不写本次检查点；
- 保留上一成功超级步的检查点；
- **节点直接修改共享 Data 不会自动回滚**：失败的超级步中，节点已做的修改可能仍留在 Data 中；需要恢复到上一检查点时，由调用方用 `restore()` 恢复快照后重跑；
- 节点应尽量以「先读快照、最后写 Data」的方式组织，减少失败时的半成品状态。

### 5. 检查点

#### 5.1 Checkpoint 模型

```python
class Checkpoint(BaseModel):
    checkpoint_id: str
    thread_id: str
    parent_checkpoint_id: str | None = None
    step: int
    created_at: datetime
    data: DataSnapshot
    next_nodes: list[str] = Field(default_factory=list)
    source: Literal["step", "update", "rerun"] = "step"
    metadata: dict[str, Any] = Field(default_factory=dict)
    graph_fingerprint: str
```

- `data` 由 BaseData 的 `checkpoint()` 生成；
- `next_nodes` 记录下一步待执行的活跃节点；
- `graph_fingerprint` 由图结构、Data 类型与通道定义计算，用于恢复时校验兼容性。

#### 5.2 CheckpointStore 接口

```python
class CheckpointStore(Protocol):
    def put(self, checkpoint: Checkpoint) -> None: ...
    def get(self, thread_id: str, checkpoint_id: str) -> Checkpoint | None: ...
    def latest(self, thread_id: str) -> Checkpoint | None: ...
    def history(self, thread_id: str) -> list[Checkpoint]: ...
```

- 默认 `InMemoryCheckpointStore`；
- 文件 / SQLite / 数据库实现留作后续扩展；
- `thread_id` 标识一条执行线程（会话），`checkpoint_id` 标识某一步快照；
- 检查点默认每个超级步写入一次；可配置保留策略。

#### 5.3 恢复、调整与从节点重跑

| 操作 | 语义 |
| --- | --- |
| `get_state(config)` | 返回当前线程最新检查点（含 Data 快照、next_nodes、step） |
| `get_state_history(thread_id)` | 返回检查点历史，用于调试 / 回放 |
| `resume(thread_id, checkpoint_id)` | 从检查点的 `next_nodes` 继续执行；`invoke` 默认从图当前 Data 开始执行 |
| `update_state(config, values, as_node=None)` | 用 Channel 归并修改检查点数据（不检测冲突）；指定 `as_node` 时按该节点的出边重新计算 `next_nodes`；生成新检查点但不执行 |
| `rerun_from(thread_id, node_id, checkpoint_id=None, data_patch=None, new_thread=False)` | 找到目标节点执行前的检查点，应用可选数据补丁，将 `next_nodes` 设为 `[node_id]`，从该节点重跑；`new_thread=True` 时 fork 新线程，保留原历史 |
| `replay(thread_id, checkpoint_id)` | 从指定检查点重放，不改数据，生成新的检查点分支 |

典型调试流程：

```
1. result = app.invoke(config={"thread_id": "t1"})
2. state = app.get_state({"thread_id": "t1"})
3. app.update_state({"thread_id": "t1"}, {"extension": {"threshold": 0.8}},
                    as_node="load")
4. app.resume("t1")                                  # 从调整后的检查点继续
   或 app.rerun_from("t1", node_id="pk", data_patch={"extension": {"retry": 0}})
```

#### 5.4 兼容性校验

- 恢复 / 重跑前比较 `graph_fingerprint` 与当前编译图；不一致抛 `CheckpointIncompatibleError`；
- 比较 `DataSnapshot.schema_id` / `schema_version`；不一致抛 `DataSchemaMismatchError`；
- 需要放宽兼容性时，由调用方显式传入 `allow_incompatible=True`（仅用于调试，默认关闭）。

#### 5.5 检查点成本控制

- 默认每个超级步保存一次，确保任意节点可重跑；
- 大对象通过 DSG-001 的 `PayloadStore` 外置引用；
- 可配置保留最近 N 个检查点或按线程清理；
- 并行节点共享同一超级步检查点，不额外拆分。

### 6. 子图

- `add_subgraph(name, compiled_subgraph)` 将编译后的 DataGraph 作为节点；
- 本期要求子图与父图使用**相同的 Data 类型**，直接共享 Data；不同类型通过适配节点包装；
- 子图内部执行视为父图的一个超级步；子图内部检查点使用 `checkpoint_ns = f"{thread_id}/{node_id}"` 命名空间，外层检查点记录其引用；
- 子图异常按节点异常处理，不自动回滚已做的 Data 修改；可从上一检查点恢复。

### 7. 对外 API

```python
graph = DataGraph[TableData]()
graph.data = TableData(table_name="orders")     # 图自身持有共享 Data
graph.add_node("load", load_node)
graph.add_node("profile", profile_node)
graph.add_node("pk", pk_node)
graph.add_node("merge", merge_node)

graph.add_edge(START, "load")
graph.add_edge("load", ["profile", "pk"])     # fan-out：并行
graph.add_edge(["profile", "pk"], "merge")    # fan-in：汇聚
graph.add_edge("merge", END)
graph.add_conditional_edges("merge", retry_router, {"retry": "pk", "done": END})

app = graph.compile(
    checkpointer=InMemoryCheckpointStore(),
    max_steps=50,
)

result = app.invoke(config={"thread_id": "demo"})
```

`CompiledDataGraph` 主要方法：

```python
def invoke(self, *, config: RunConfig | None = None) -> BaseData: ...
async def ainvoke(self, *, config: RunConfig | None = None) -> BaseData: ...
def stream(self, *, config: RunConfig | None = None) -> Iterator[StreamEvent]: ...
def get_state(self, config: RunConfig) -> Checkpoint: ...
def get_state_history(self, thread_id: str) -> list[Checkpoint]: ...
def update_state(self, config: RunConfig, values: Mapping[str, Any], *, as_node: str | None = None) -> Checkpoint: ...
def resume(self, thread_id: str, checkpoint_id: str | None = None) -> BaseData: ...
def rerun_from(self, thread_id: str, node_id: str, *, checkpoint_id: str | None = None,
               data_patch: Mapping[str, Any] | None = None, new_thread: bool = False) -> BaseData: ...
def replay(self, thread_id: str, checkpoint_id: str) -> BaseData: ...
```

### 8. 错误语义

| 错误 | 触发场景 |
| --- | --- |
| `GraphValidationError` | 图结构非法：重复节点、无效边、条件路由映射缺失、无入口等 |
| `NodeExecutionError` | 节点抛出异常（包装节点 id、step、原因） |
| `GraphRecursionError` | 超过 `max_steps`，疑似死循环 |
| `CheckpointNotFoundError` | 指定的 thread / checkpoint 不存在 |
| `CheckpointIncompatibleError` | 图指纹不匹配 |
| `DataSchemaMismatchError` | 数据 schema / 版本不匹配 |

### 9. 模块布局（建议）

```
src/core/data/
  base.py          BaseData
  channel.py       Channel 及内置实现
  snapshot.py      DataSnapshot
  errors.py        Data 相关错误
src/core/graph/
  graph.py         DataGraph 构建器
  compiled.py      CompiledDataGraph
  runtime.py       超级步执行引擎
  routing.py       条件路由与下一节点解析
  command.py       Command / NodeContext
  errors.py        Graph 相关错误
src/core/checkpoint/
  model.py         Checkpoint
  store.py         CheckpointStore / InMemoryCheckpointStore
```

### 10. 测试要点

- **BaseData / Channel**：见 DSG-001；
- **图构建校验**：重复节点、无效边、空入口、条件映射缺失、双列表边；
- **线性执行**：单链节点按序执行、Data 更新可见；
- **并行**：fan-out 多节点同超级步执行；fan-in 目标只执行一次；节点直接修改共享 Data 时可见性符合预期；框架不检测并发冲突；
- **循环**：条件回边、`Command.goto`、`max_steps` 保护；
- **检查点**：每步保存、恢复、历史查询；
- **调整与重跑**：`update_state`、`rerun_from`、`replay`、fork 新线程；
- **失败恢复**：节点异常后上一检查点仍可恢复；失败超级步中节点直接修改的 Data 不自动回滚，需 restore 后重跑；
- **异步**：同步 / 异步节点混用、`ainvoke`；
- **子图**：同 schema 子图嵌套、异常回滚；
- **兼容性**：图指纹 / schema 版本不匹配报错。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md`、`docs/architecture/execution-model.md`、`docs/architecture/data-model.md`（执行模型、核心概念、Data 数据模型）
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - 本设计支持图级并行与循环，取代 ADR-003 的「不引入图级并发调度」，由 ADR-007 记录；
  - 通道与数据快照由 BaseData 提供（DSG-001），DataGraph 只负责调度与执行位置；
  - 与 ADR-001（Data 为核心）、ADR-002（多级继承 + 字典扩展）、ADR-005（数据契约与血缘）一致；
  - 可视化、低代码、AI 建图、训练不在本期范围。

## 任务拆分计划

- TSK-005：DataGraph 构建器与图校验（节点、边、条件边、入口）
- TSK-006：超级步执行引擎与并行调度（fan-out / fan-in、通道归并）
- TSK-007：条件路由、循环与 Command（max_steps 保护）
- TSK-008：Checkpoint 模型与 CheckpointStore（内存实现）
- TSK-009：恢复 / 调整 / 从节点重跑 / 重放 API
- TSK-010：子图支持与集成测试

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| 并行复杂度 | 并发执行、循环终止增加实现与测试成本；并行写冲突由使用者负责 | 超级步模型 + 文档明确并发责任；框架不检测冲突 |
| 合并顺序 | 并行更新与直接修改的合并顺序影响结果 | 返回更新按节点 id 排序；直接修改按实际写入时序 |
| 循环死锁 / 死循环 | 条件路由错误导致无法终止 | `max_steps` 硬保护；检查点保留现场 |
| 检查点体积 | 每步全量快照可能较大 | 大对象外置引用；保留策略；后续增量快照 |
| schema / 图变更 | 旧检查点无法恢复 | graph_fingerprint + schema_version 校验 |
| 子图类型差异 | 不同 Data 类型无法直接共享 Data | 本期要求同类型，差异用适配节点 |
| 线程安全 | 节点共享 Data 与外部资源，并行修改可能互相覆盖 | 由使用者保证并发正确性；框架不加锁、不检测冲突 |
