# 讨论稿 005 — 以 Data 及处理为核心的框架改进（建议稿）

- **ID**：讨论稿-005
- **状态**：讨论中
- **性质**：讨论稿（中间文件，非正式设计）
- **来源需求**：REQ-003
- **创建时间**：2026-12-22T22:37:49+08:00
- **创建者**：AI

## 概述

本文档记录「以 Data 及处理为核心」的框架改进方向与优先级建议。当前设计（静态算法图 + 运行态 + `DataRef` 注解）已比 LangGraph 更偏向数据，但仍有若干偏「图编排中心」的地方。

本文档是**讨论稿**（位于 `docs/discussions/`，与正式设计 `docs/designs/` 区分），不改变现有 ADR / 设计；每个改进点按「现状与问题 → 改进做法 → 例子 → 收益与代价」组织，便于阅读和讨论。讨论定稿后，由正式设计承接并按 `docs/decisions/` 的 ADR 流程确认后实施。

## 来源需求回顾

REQ-003 要求记录并评估以下改进方向：数据契约驱动组装、DataPatch、Data 版本与缓存、载荷分离、维度一等化、字段级血缘、检查点以 Data 版本为中心、多 Data 支持、DataProcessor 抽象、Data 中心 API。

## 阅读提示：三个核心概念

在进入具体改进点之前，先统一三个概念，后面的改进大多围绕它们展开：

| 概念 | 一句话解释 | 类比 |
| --- | --- | --- |
| **数据契约** | 每个算法图「读哪些 Data 字段、写哪些 Data 字段」的声明（来自 `InputField` / `OutputField` 的 `DataRef`） | 函数的参数类型与返回值类型 |
| **DataPatch** | 一次处理产生的「数据变更集」：哪些字段被改成了什么值、由谁改的 | 数据库的一次事务 / git 的一次 diff |
| **Data 版本** | Data 每次被修改后生成的一个标识，用来区分「第几版数据」 | 文档的历史版本 |

## 技术方案

### 1. 当前仍偏「图中心」的地方

先看几个具体场景，理解为什么要改进。

| 问题 | 现在的做法 | 带来的不便 |
| --- | --- | --- |
| 控制流与数据依赖未分离 | 组装时要手写 `add_edge("profile", "pk")` 控制执行；数据依赖写在 `InputField` / `OutputField` 里，框架却没有维护成数据依赖图 | 数据依赖没有用于血缘追溯；控制流与数据依赖混在一起，容易误把数据依赖当成执行顺序 |
| 执行以节点/超级步为中心 | 运行后能查到「执行到第几步、哪些节点跑了」 | 查不到「这份数据第 3 版是谁算出来的、改了什么」 |
| 检查点以执行位置与全量快照为中心 | 每个超级步保存整份 Data | 表大时慢；恢复后无法回答「哪几个字段变了」 |
| 血缘是执行记录 | 记录「某节点读了 rows、写了 primary_keys」 | 想查「primary_keys 这个字段从哪来」要自己扫描记录 |
| Data 载荷与模型耦合 | `rows` 直接放在 Pydantic 模型里 | 输入绑定要深拷贝、检查点要全量序列化，大数据不友好 |
| 单一 Data 泛型 | Runtime 只持有一个 `DataT` | 同时需要 TableData + TimeData 时没地方放 |
| 处理的产物是「绑定字段」 | 算法把结果赋给输出字段，运行态收集后写回 | 没有一个明确的「变更集」对象，diff / 回滚 / 重放都无从谈起 |

### 2. 改进方向

#### 2.0 控制流与数据依赖分离（基础原则）

控制流和数据依赖是两个**不同的维度**：

| 维度 | 作用 | 由谁维护 | 表现形式 |
| --- | --- | --- | --- |
| **控制流** | 决定**执行顺序**与调度（谁先跑、谁后跑、分支、循环） | **用户显式连接** | `add_edge` / `add_conditional_edges` 等显式边 |
| **数据依赖** | 决定**数据来源与血缘追溯**（谁产出、谁消费） | **框架自动维护** | 从 `InputField` / `OutputField` 的 `DataRef` 自动推导 |

- 用户需要显式连接控制流，用它来表达执行意图；
- 数据依赖不需要用户手写，框架从注解自动维护，用于血缘追溯、组装期校验与可视化；
- 两者互不替代：控制流不决定血缘，数据依赖也不决定执行顺序。

**例子**

```
用户显式连接控制流：
  add_edge("profile", "pk")         # 决定执行顺序：先 profile，后 pk

框架自动维护数据依赖：
  profile  produces data.profile
  pk       consumes data.rows, produces data.primary_keys
  → 数据依赖图：profile ──(data.profile?)──► ... 与 pk 的消费关系
```

#### 2.1 数据契约驱动的组装与校验（最推荐）

**现状与问题**

算法图已经用 `InputField` / `OutputField` 的 `DataRef` 声明了输入输出，但框架没有把这些声明维护成数据依赖图。数据依赖本来已经「写」在代码里了，却没有被用来做血缘追溯与校验。

**改进做法**

1. 把每个算法图的 `InputField.ref` 集合视为 **consumes（消费的字段）**，`OutputField.ref` 集合视为 **produces（产出的字段）**。
2. 框架自动维护**数据依赖图**：如果字段 A 由节点 X 产出、节点 Y 消费字段 A，就自动记录 `X →(A) Y` 的数据依赖关系；该图只用于血缘追溯、校验与可视化。
3. **控制流仍由用户显式连接**：`add_edge` / `add_conditional_edges` 决定执行顺序；控制流与数据依赖互不替代——用户不需要为了血缘去连数据边，框架也不根据数据依赖自动决定执行顺序。
4. 组装期校验（基于数据依赖，而非控制流）：
   - 必填输入字段必须有来源（某个节点的输出，或初始 Data 自带）；
   - 类型匹配（用 Pydantic 字段类型比对）；
   - 同一字段被多个节点声明为输出时给出提示（多个 producer 需要显式合并策略）；
   - 数据依赖关系可用于展示与查询，但不作为执行调度依据。

**例子**

```
控制流（用户显式）：
  add_edge("profile", "pk")        # 执行顺序由控制流决定

数据依赖（框架自动）：
  ProfileGraph    produces: data.profile
  PrimaryKeyGraph consumes: data.rows, produces: data.primary_keys
  → 数据依赖图：用于血缘追溯
```

如果 `data.rows` 没有任何节点产出、初始 Data 也没有，就在**组装期**报错，而不是等到运行到一半才失败；但执行顺序仍以用户连接的控制流为准，不会因为数据依赖而改变。

**收益与代价**

- 收益：控制流与数据依赖职责清晰；数据依赖图自动维护，直接服务血缘追溯、组装期校验；阶段 2 可视化、阶段 3 低代码、阶段 4 AI 建图可以复用这套数据依赖图。
- 代价：用户仍需显式连接控制流；数据依赖与控制流不一致时（例如数据有依赖但用户没连控制边）需要在组装期提示，避免误用。

#### 2.2 `DataPatch` 作为一等数据变更单元

**现状与问题**

算法输出目前是「字段名 → 值」的绑定，运行态收集后直接写回 Data。没有一个对象能回答「这一次处理到底改了什么」。

**改进做法**

- 一次处理产生的变更表示为 `DataPatch`：一组 `(DataRef, value, provenance)` 条目；
- 运行态收集输出后先生成 `DataPatch`，再 apply 到 Data；
- 检查点可以保存「基线版本 + patch 链」；
- 并行节点的多个 patch 合并，就是现有的 Channel 归并。

**例子**

```
pk 节点输出的 DataPatch：
  data.primary_keys = ["id"]   （producer=pk, step=3）
```

**收益与代价**

- 收益：diff、回滚、重放、血缘都可以从 patch 得到；数据演进成为可审计对象。
- 代价：patch 需要版本基线才能重放；patch 合并要复用并统一现有的 Channel 规则。

#### 2.3 Data 版本与增量重算 / 缓存

**现状与问题**

每次运行后 Data 被覆盖，无法判断哪些字段变了，也无法只重跑受影响的部分。

**改进做法**

- 每次 apply 生成新的 Data 版本（version id 或内容 hash），可细化到字段级版本；
- 节点结果缓存键 = `(算法指纹, 各输入字段的版本)`；
- 某个 `DataRef` 变化时，只重算受影响的下游（dirty propagation）；
- 配合 `rerun_from` 实现「只重跑受影响节点」。

**例子**

用户把 `data.extension["pk.threshold"]` 从 0.8 改成 0.6 后重跑：画像节点输入字段没变 → 命中缓存跳过；只有主键发掘及其下游重算。

**收益与代价**

- 收益：数据算法迭代 / 调试成本大幅下降，重复运行可复用。
- 前提：算法确定性；随机或外部 IO 节点需要声明不可缓存。
- 代价：版本存储、缓存失效策略需要设计。

#### 2.4 Data 载荷与模型分离（大数据友好）

**现状与问题**

`TableData.rows` 直接放在 Pydantic 模型里。每次绑定输入要深拷贝，每个检查点要全量序列化，大表场景成本高。

**改进做法**

- Pydantic 只承载元数据和小字段；大表 `rows` 通过 `PayloadRef` 指向可插拔的 `PayloadStore`；
- `DataView` 提供只读、按需访问；
- 输入绑定传 `DataView`（避免深拷贝），检查点只存引用 + 版本；
- 初期可用内存实现，后续接 Arrow / Parquet / 数据库。

**例子**

```python
class TableData(BaseData):
    table_name: str
    columns: list[ColumnMeta]
    rows: PayloadRef          # 指向 PayloadStore 中的表数据
```

算法通过 `DataView` 按需读取行数据，而不是拿到一整份深拷贝。

**收益与代价**

- 收益：符合数据算法真实场景，拷贝与序列化成本可控。
- 代价：`DataView` 生命周期、序列化、与 Pydantic 校验的配合需要设计。

#### 2.5 Data 契约与「维度」一等化

**现状与问题**

架构文档已经写了「数据维度」「算法能力声明」，但设计里只有字段级的 `DataRef` + 类型，没有维度这一层。

**改进做法**

- 在 Data 字段 / 元数据上声明维度标签（结构 / 内容 / 时序 / 统计）；
- 算法声明消费与产出的维度；
- 组装期校验维度一致性；运行后可统计信息利用率（哪些维度没被消费）；
- 可先做 `DataRef + 类型` 的最小契约，维度后置。

**例子**

画像算法产出「结构维度 + 统计维度」；若某算法声明要消费「时序维度」，但 Data 上没有该维度，组装期给出警告。

**收益与代价**

- 收益：把架构承诺落地；为阶段 5 训练提供「消费了哪些维度」的依据。
- 代价：维度标注需要维护，先做最小版即可。

#### 2.6 字段级血缘 / provenance

**现状与问题**

现在的血缘是执行记录：某个最小算法图读了 / 写了哪些 `DataRef`。想查「某个字段从哪来」要自己扫描记录。

**改进做法**

- 以 `(DataRef, data_version)` 为键，记录 producer / consumer / 算法 / 步骤；
- 血缘仍到最小算法图粒度，但查询以字段为中心；
- 与 `DataPatch` 天然结合，直接支撑阶段 2 的可视化与调试。

**例子**

```
query_lineage(data.primary_keys)
  → 由 pk 节点在 step=3 产出
  → pk 节点读取了 data.rows、data.columns
  → data.rows 来自 load 节点 / 初始 Data
```

**收益与代价**

- 收益：可视化、调试、结果校验更直接。
- 代价：字段级查询依赖版本信息，建议与 2.2 / 2.3 一起做。

#### 2.7 检查点以 Data 版本为中心

**现状与问题**

现在检查点 = 执行位置 + 每步全量 Data 快照。存储大，且无法做数据 diff / 时间旅行。

**改进做法**

- `Checkpoint = 执行位置 + Data 版本 / patch 引用`，而不是每步全量 Data；
- 支持 Data diff、时间旅行、从任一版本重跑；
- 与 2.2、2.3 联动。

**例子**

恢复时直接拿到「版本 v3」，需要看当时数据就按版本读取，需要继续执行就从对应位置继续。

**收益与代价**

- 收益：存储小、可回滚、可对比。
- 代价：依赖 DataPatch 与版本能力；版本存储需要保留策略。

#### 2.8 多 Data / 复合 Data 支持（已确认）

**现状与问题**

当前 Runtime 只有一个 `DataT`。真实场景需要同时包含操作 TableData 和 TimeData 的节点。

**已确认决策（2026-12-24）**

1. 采用**方案 A（用户组合）**：框架只定义基础的 Data 类型，由用户自由组合定义复合 Data；
2. 组合定义完成后，复合 Data **当作一个 Data 看待**（单一 `DataT`，不引入 `DataContext`）；
3. 支持一个多节点算法图中**同时包含操作 TableData 和 TimeData 的节点**（各节点通过 `DataRef` 的路径区分，如 `data.table.rows`、`data.time.series`）。

**两个方案的本质区别**

- 方案 A（用户层组合）：仍然只有**一个** Data 模型，只是这个模型里包含多个子 Data 字段；框架的 `DataT` 泛型、`DataRef`、编译、检查点等机制**基本不变**。
- 方案 B（框架层多 Data）：运行态持有**多个**命名 Data（`DataContext`）；`DataRef` 的第一段是 Data 名；框架的绑定、编译、检查点、血缘等都要支持多 Data。

#### 方案 A：复合 `BaseData`

**模型**

用户定义一个复合 Data 类，字段为各领域 Data：

```python
class CompositeData(BaseData):
    table: TableData
    time: TimeData
```

**例子**

```python
class TimeSeriesGraph(AlgorithmGraph[CompositeData]):
    series: Annotated[list[float], InputField(data.time.series)]
    ...
```

`DataRef` 仍从 `data` 根开始，`table` / `time` 是复合模型的字段：`data.table.rows`、`data.time.series`。

**对现有机制的影响**

- Runtime 仍是 `AlgorithmGraphRuntime[CompositeData]`，`data: CompositeData`；
- `compile(graph, data=CompositeData(table=..., time=...))`：动态字段与 EffectiveData 派生**递归到子 Data 模型**（如输出 `data.table.profile`，重建嵌套的 `TableData` 父模型）；2.11 的「嵌套父模型重建」已经覆盖这一点；
- 检查点保存整个 CompositeData 快照；血缘按 `DataRef` 记录，天然带 `table.` / `time.` 前缀；
- `set_data` 替换整个复合 Data。

**收益与代价**

- 收益：不改框架核心机制，实现成本低；第一阶段即可用；静态类型明确（`table: TableData`）。
- 代价：需要为每种组合定义一个复合类；多个 Data 捆绑在一个模型里，生命周期一致（不能只替换其中一个子 Data，除非重新构造复合对象）；子 Data 的类型变化需要改复合类。

**复合 Data 作为「一个 Data」的含义**

- Runtime 仍为 `AlgorithmGraphRuntime[CompositeData]`，`runtime.data` 是 CompositeData 实例；
- 所有算法图（含操作 TableData / TimeData 的节点）都在 CompositeData 上下文下声明，`DataRef` 使用绝对路径（`data.table.rows`、`data.time.series`）；
- 检查点、`set_data`、血缘、编译期 EffectiveData 派生都按「一个 Data」处理；血缘通过路径前缀天然区分来源；
- 2.11 的动态字段 / EffectiveData 派生递归到子 Data 模型，复合 Data 复用同一机制，无需额外支持。

**需要补充的边界（复合 Data 下的单 Data 算法图复用）**

复合 Data 把 TableData / TimeData 变成了子字段，因此原以 `AlgorithmGraph[TableData]` 声明、`DataRef` 为 `data.rows` 的单 Data 算法图**不能直接**作为复合图中的节点（其 `data` 根是 TableData，而复合图的 `data` 根是 CompositeData）。需要明确处理方式：

- 方案 A1：复合图内的节点统一基于 `CompositeData` 声明，`DataRef` 写绝对路径（`data.table.rows`）——最直接，但单 Data 算法图不能直接复用；
- 方案 A2：提供「DataRef 前缀绑定 / 适配」，把单 Data 算法图绑定到复合 Data 的某个子字段（类似把 `data.*` 重写为 `data.table.*`）——可复用单 Data 算法图，但需要额外的绑定 / 适配机制；
- 方案 A3：单 Data 算法图允许通过「视图 / 适配节点」包装后再嵌入（先 `data.table` 取出 TableData，再调用单 Data 算法图）。

建议：第一阶段采用 A1（简单、可预测）；A2 / A3 视复用需求后置。需要项目负责人确认。

#### 讨论补充（2026-12-24）：区分「完整 Data」与「Data 字段」，支持自动组装（已确认）

**用户想法**

在方案 A 基础上进一步细化：

1. 区分**完整的 Data**（可复合）与 **Data 字段**；
2. 创建图或编译图时，可以传入完整的 Data，也可以传入一个 **Data 字段列表**，由框架**自动组装成完整 Data**；
3. 用户可以自定义 Data 字段（继承 Data 字段基类）；
4. 完整 Data 继承 `BaseData`，可以由多个 Data 字段任意组装。

**概念**

| 概念 | 定位 | 说明 |
| --- | --- | --- |
| **Data 字段（DataField）** | 可复用的数据单元 | 独立的基类（不继承 `BaseData`），可自定义；如 TableData、TimeData 可作为 Data 字段 |
| **完整 Data** | 图与运行态操作的数据载体 | 继承 `BaseData`，由多个 Data 字段类任意组合；仍按「一个 Data」看待 |

**已确认决策（2026-12-24）**

1. **`DataField` 是独立基类**：不继承 `BaseData`；与 `BaseData` 共享所需能力（校验、序列化、Channel、DataRef 路径解析）通过公共能力或组合方式复用，而不是继承关系；
2. **字段列表按「类型名.字段名」组装**：传入的 Data 字段列表以字段的类型名 + 字段名定位，自动组装成完整 Data；
3. **完整 Data 的两种定义方式**：
   - 由组装器根据字段类型自动组装：完整 Data 持有多个「字段类型」对应的参数（由组装器推断字段名）；
   - 用户自定义：完整 Data 的字段参数显式声明为对应的 `DataField` 子类；
4. **不存在必填 / 非必填**：字段列表与完整 Data 的字段按类型对应，传入什么就组装什么；不再区分必填字段与非必填字段（因此不需要「缺少必填字段报错」的规则）。
5. **自动组装的字段参数名按 Python 命名规则**：组装器把字段类型名转换为 snake_case 命名完整 Data 中的字段参数（如 `TableField` → `table_field`，`TimeSeriesField` → `time_series_field`）；
6. **同名冲突时报错**：字段类型同名或字段名冲突时，报错提示，不猜测；
7. **用户需要同名字段类时自行组装**：如果用户一定要使用同名的字段类，可以自己定义完整 Data 并显式命名（不依赖自动组装）。

**例子**

```python
class TableField(DataField):       # 用户自定义 Data 字段
    table_name: str
    rows: list[Row]

class TimeField(DataField):
    series: list[float]

class MyData(BaseData):            # 完整 Data：由多个 Data 字段任意组装
    table: TableField
    time: TimeField
```

**传入方式**

- **传入完整 Data**：`compile(graph, data=MyData(table=..., time=...))`——与 2.11 的 `compile(graph, data=...)` 一致；
- **传入 Data 字段列表**：如 `compile(graph, data=[table_field, time_field])`，框架按「类型名.字段名」自动组装成完整 Data；
  - 组装规则：以字段的**类型名**确定它属于完整 Data 的哪个字段参数，以**字段名**确定该参数内的字段；
  - 完整 Data 可由组装器根据字段类型自动组装，也可由用户自定义字段参数为对应字段类型；
  - 组装结果仍是完整 Data（继承 `BaseData`），后续与传入完整 Data 的流程一致。

**例子（按类型名.字段名组装）**

```python
table_field = TableField(table_name="orders", rows=rows)   # 类型名 TableField
time_field = TimeField(series=series)                     # 类型名 TimeField

# 传入字段列表，框架按类型名自动组装成完整 Data
compiled = graph.compile(data=[table_field, time_field])
```

**仍需要注意的边界**

1. **类型名.字段名的唯一性**：组装依赖类型名与字段名；若字段类型同名（不同模块同名类）或字段名冲突，报错提示，不能猜测；用户确实需要同名字段类时，自行定义完整 Data 并显式命名；
2. **`DataField` 与 `BaseData` 的能力复用**：`DataField` 不继承 `BaseData`，但需要校验、序列化、Channel、`DataRef` 路径解析等能力；通过公共能力/组合复用，避免两套实现；
3. **完整 Data 与动态字段（2.11）的关系**：动态字段仍按现有规则派生；`DataField` 内部的字段也可由输出自动扩展（递归），与 2.11 的「嵌套父模型重建」一致；
4. **与 2.8 已确认的「当作一个 Data」一致**：传入字段列表只是组装入口，组装后的完整 Data 仍按一个 Data 看待，不引入多 Data 槽；
5. **不存在必填/非必填**：因此字段列表可以只传入部分字段，完整 Data 中未传入的字段按「未提供」处理（不需要必填校验）；这与 2.11 的「动态字段未产生前视为缺失」一致。

**待确认**

- 无（本讨论补充相关决策已确认）

#### 方案 B：运行态持有 `DataContext`

**模型**

运行态持有一个命名 Data 集合：

```python
class DataContext:
    table: TableData
    time: TimeData
    # 或实现为 dict[str, BaseData]，按名字取
```

`DataRef` 的第一段是 Data 名：`data.table.rows`、`data.time.series`。

**子方案：算法图如何声明自己操作哪个 Data**

- **B1（按槽绑定，保留 `AlgorithmGraph[DataT]`）**：算法图仍声明 `AlgorithmGraph[TableData]`，`DataRef` 相对该 Data 写成 `data.rows`；编译/绑定时由运行态把它映射到某个命名槽（如 `table`）。单 Data 算法图可直接复用；需要额外指定「图 → 槽」的绑定关系。
- **B2（按上下文声明，改算法图类型）**：算法图声明自己依赖多个 Data 槽（如 `AlgorithmGraph[DataContext]`），`DataRef` 写成绝对路径 `data.table.rows`、`data.time.series`。一个多节点算法图可以包含操作不同 Data 的节点，表达力最强，但算法图的类型声明与校验需要重新设计。

**对现有机制的影响**

- `DataRef` 解析要区分「第一段是 Data 名」还是「字段名」；
- 编译：按 Data 槽分别派生 EffectiveData 与动态字段；图指纹包含槽名与各槽 schema；
- 检查点：保存多个 Data 的快照与各自 schema 版本；恢复时逐槽校验；
- 血缘：记录 `(槽名, DataRef)`；
- `set_data`：可以是整体替换 `DataContext`，或按槽替换；
- `runtime.compile(graph, data=...)` 的 `data` 变为 `DataContext` 或槽映射。

**收益与代价**

- 收益：多个 Data 独立定义、独立生命周期，可单独替换某个槽；最贴近多数据源场景。
- 代价：改动面大（`DataRef` 解析、算法图类型、编译、检查点、血缘、set_data）；B1 需要额外的槽绑定；B2 需要重新设计算法图的多 Data 类型声明；与现有 `AlgorithmGraph[DataT]` 泛型不完全兼容。

#### 对比

| 维度 | 方案 A 复合 BaseData | 方案 B DataContext |
| --- | --- | --- |
| 框架改动 | 小（复用现有机制，递归处理子模型） | 大（`DataRef` 根语义、编译、检查点、血缘都要改） |
| 多个 Data 的独立生命周期 | 否（捆绑在一个对象里） | 是（可逐槽替换） |
| 算法图复用 | 直接复用 `AlgorithmGraph[CompositeData]` | B1 复用单 Data 图并绑定槽；B2 需多 Data 图类型 |
| 表达力 | 多 Data 组合够用；子 Data 类型固定 | 更强，可混合不同 Data 类型的节点 |
| 第一阶段成本 | 低，可先做 | 高，建议后置 |

**已确认的取舍**

- 多个子 Data 的生命周期捆绑在复合 Data 内：整体替换（`set_data` 替换 CompositeData），不提供按子 Data 独立替换 / 独立检查点；
- 复合类由用户自行定义（框架只提供基础 Data 类型）；框架不强制统一命名；
- 方案 B（`DataContext` / 多 Data 槽）不采纳，保留记录作为替代方案。

**待确认**

- 复合 Data 下的单 Data 算法图复用方式：A1 / A2 / A3 选哪个（建议 A1，后置 A2/A3）。

#### 2.9 处理单元 `DataProcessor` 的中间抽象（可选，谨慎）

**现状与问题**

目前工具类是「不可见的纯函数」，没有契约声明，缓存 / 血缘 / 训练都挂不上去。

**改进做法**

- 可考虑把「输入 DataView → 输出 DataPatch 的纯处理」抽象为 `DataProcessor`，算法图内部组合；
- 好处：处理可复用、可声明契约、可被缓存 / 血缘 / 训练挂载；
- 注意与 [ADR-004](../decisions/ADR-004-subgraph-vs-utility.md) 的边界：`DataProcessor` 不是完整算法，不建图；
- 是否引入建议后续阶段再权衡，或只做「工具类 + 类型签名」的规范化。

**收益与代价**

- 收益：处理可复用、可观测。
- 代价：新增概念，可能过度设计；建议后置。

#### 2.10 API / 调试以 Data 为中心

**现状与问题**

现在的 API 以 `run` / `resume` 为主，查询也以执行过程为主。

**改进做法**

- 暴露 `get_data(version)`、`diff(v1, v2)`、`query_lineage(ref)`、`get_field_provenance(ref)`；
- `run` 的查询与返回以 Data 版本 / 字段为中心，图只是执行方式之一。

**例子**

```python
runtime.get_data(v2)                  # 取某一版数据
runtime.diff(v1, v2)                  # 对比两版差异
runtime.query_lineage(data.primary_keys)  # 查字段来源
```

**收益与代价**

- 收益：调试与后续可视化更自然。
- 代价：依赖前面的版本与血缘能力。

#### 2.11 数据依赖自动扩展 Data 字段（动态字段）

**现状与问题**

数据的来源可能是之前节点的输出，但用户一开始没有在 Data 中定义该字段。按现有设计，`OutputField.ref` 指向不存在的字段会在写回时解析失败（`DataRefError`），下游 `InputField.ref` 也无法引用它。结果是：想用「节点 A 产出、节点 B 消费」的数据流，必须先在 Data 类里预定义所有中间字段，否则跑不通。

**设计目标**

- 输出声明可以自动向 Data 添加字段；
- 自动添加的字段可被后续节点消费、可校验、可序列化、可追溯；
- 不破坏已有字段，也不让输入侧的拼写错误被悄悄当成新字段。

**已确认决策（2026-12-23）**

1. **数据依赖不决定执行顺序**：执行顺序仍由用户显式连接的控制流决定；
2. **编译期强校验**：控制流顺序必须满足数据依赖顺序，不满足时**显式报错**（如 `DataDependencyOrderError`）；
3. **字段自动添加默认开启**：输出指向未知字段时，默认自动向 Data 添加；
4. **动态字段支持嵌套，但只允许单层创建**：父路径必须已存在，不能一次创建多层字段；
5. **多 Producer 写同一动态字段默认使用 `LastValueChannel`**；
6. **编译时重建 Data**：编译时派生并重建 Data（EffectiveData），与当前图的运行态绑定；用户可在运行态下操作 `runtime.data`。
7. **允许对 `Mapping` / `extension` 自动加 key**：父容器是字典（如 `extension`）时，嵌套动态字段允许自动添加 key；
8. **不同 `merge` 一律报错**：多 Producer 显式指定了不同的 `merge` 通道时，一律报错（`OutputMergeConflictError`）；
9. **严格报错，不提供忽略开关**：控制流顺序校验失败即报错，默认严格，不提供显式忽略开关；
10. **两种编译 API**：`graph.compile()` 产出编译图（不绑定运行态）；`runtime.compile(graph)` 是运行态的前期步骤，产出运行态实例；
11. **嵌套父模型重建的影响范围**：仅限当前编译图与运行态；父模型本来就是共享的，重建后共享生效，不做隔离。
12. **编译图携带 EffectiveData 定义**：`graph.compile()` 产出的编译图携带 EffectiveData 定义（含动态字段声明与 schema），可被运行态复用，避免重复派生；
13. **运行态实例不能编译**：`runtime.compile(graph)` 是产出运行态实例的前期步骤；一旦得到运行态实例，实例上不再提供编译能力（不能换图重新编译），需要新图时再次调用 `compile` 得到新的运行态实例。
14. **`runtime.compile` 接受编译图或算法图**：传入编译图时直接使用编译图中的 EffectiveData 定义；传入未编译的算法图时先触发图编译，再使用其 EffectiveData；
15. **运行态保留 `set_data` 能力**：运行态实例仍可替换 Data；Data 不固定为编译时重建的 EffectiveData。
16. **初始 Data 通过 `compile(graph, data=...)` 传入**：`runtime.compile(graph, data=...)` 时以传入 Data 作为初始数据，再按 EffectiveData 重建并迁移；未传入时使用 EffectiveData 的默认空实例。

**推荐方案：编译期派生并重建 EffectiveData**

核心思路：**动态字段来自输出声明；图编译时把「基础 Data 类 + 动态字段声明」合并成一个有效 Data schema，并据此重建 Data 实例，绑定到当前图的运行态**。

1. **收集**：图编译时，递归收集所有节点（含嵌套算法图）的 `OutputField`。
2. **派生**：以基础 `BaseData` 子类为基类，用 Pydantic `create_model` 派生出有效 Data 子类（EffectiveData）。
   - 字段名：`OutputField.ref` 的字段名；
   - 字段类型：算法图上该输出字段的类型注解（如 `list[str]`）；
   - 默认值：无（未产生前视为缺失，不是必填）；
   - 字段来源：记录 `DynamicFieldSpec(path, type, merge, producers)`。
3. **动态字段规则**：
   - **顶层未知字段**：自动添加为 EffectiveData 的字段（默认开启；可用 `auto_add=False` 关闭）；
   - **嵌套未知字段**（如 `data.meta.profile`）：仅当父路径 `meta` **已存在**（静态字段或已登记动态字段）时，向父容器添加**一层**字段；父路径不存在、或需要同时创建多层（如 `data.a.b.c` 中 `a`/`b` 缺失）→ 编译期报错，**不支持嵌套创建多层字段**；
   - 父容器为 **Pydantic 模型**时，重建父模型类型并添加字段；父容器为 **`Mapping` / `extension`** 时，允许自动添加 key（如 `data.extension["x"]`）；
   - 字段名不能是保留名（如 `extension`、下划线开头、`model_*`）；
   - 同名动态字段被多个输出声明：类型必须一致；未显式指定 `merge` 时默认 `LastValueChannel`；显式 `merge` 不一致 → `OutputMergeConflictError`。
4. **校验**（编译期）：
   - 输出指向**已有静态字段**：类型必须兼容，写入走该字段已有 Channel；
   - **输入 / 超参数**：解析范围是「静态字段 + 动态字段」；找不到且必填、无默认值 → 组装期报错。**输入不会自动创建字段**，避免把拼写错误静默变成新字段；
   - 类型兼容性：输出注解与目标字段类型、输入注解与来源类型做静态校验；运行期再用 `TypeAdapter` 做最终校验；
   - **控制流顺序校验**：见下节，不满足数据依赖顺序 → 显式报错。
5. **运行期**：
   - 编译时重建 EffectiveData 实例并绑定到运行态；用户可在运行态下操作 `runtime.data`（读、写、预置动态字段）；
   - 动态字段未产生前视为「缺失」；输入绑定缺失时用默认值，否则 `InputBindingError`；
   - 输出写回时校验类型，按 `merge` 通道归并；首次写入创建字段；
   - 检查点序列化包含动态字段；恢复时用当前图派生的 EffectiveData 校验；
   - 图指纹包含动态字段声明（路径、类型、producer、merge），图变更后旧检查点不兼容。

**控制流顺序校验口径**

“控制流顺序必须满足数据依赖顺序”需要精确定义，否则分支、并行、循环下会误判：

- 数据依赖 `X → Y`（X 产出、Y 消费）：要求 X 在 Y 之前执行；
- 判定：在控制流图中，从 `START` 到 Y 的**每一条路径**都必须经过 X（即 X must-precede Y）；否则报错；
- 并行/同超级步：X 与 Y 无先后关系，不满足 must-precede → 报错；
- 条件分支：若存在一条到达 Y 的路径不经过 X → 报错；
- 循环：若 Y 可能在 X 执行前进入循环体 → 报错；循环体内 X 在 Y 之前则允许；
- 报错信息需包含：数据依赖 `X → Y`、`DataRef`、违反的控制流路径，便于用户补控制流边；
- 这是**保守**校验：可能拒绝部分“运行时恰好满足”的图，但保证编译期安全；
- **不提供忽略开关**：校验失败即报错，默认严格。

**例子**

```python
class TableData(BaseData):
    table_name: str
    rows: list[Row]
    meta: MetaData
    # 没有 profile 字段

class ProfileGraph(AlgorithmGraph[TableData]):
    profile: Annotated[dict, OutputField(data.meta.profile)]   # 父 meta 存在 → 自动加一层
    ...

class ConsumerGraph(AlgorithmGraph[TableData]):
    profile: Annotated[dict, InputField(data.meta.profile)]    # 编译期可解析到动态字段
    ...
```

编译后，EffectiveData 的 `meta` 模型自动多出 `profile: dict`；下游可绑定 `data.meta.profile`；`runtime.data.meta.profile` 可访问；检查点包含该字段。若写成 `data.a.b.c` 且 `a`/`b` 不存在，则在编译期报错（不支持多层创建）。

**编译时重建 Data 与运行态绑定**

- **两种编译 API**：
  - `graph.compile()`：产出编译图，不绑定运行态；动态字段与校验在编译期完成；编译图**携带 EffectiveData 定义**（动态字段声明、有效 schema、图指纹等），可供运行态直接复用；
  - `runtime.compile(graph, data=...)`：运行态的**前期步骤**，产出运行态实例；
    - 传入**编译图**：直接使用编译图中的 EffectiveData 定义，不重复编译；
    - 传入**未编译的算法图**：先触发图编译（得到编译图），再使用其 EffectiveData 定义；
    - `data` 为初始 Data（可选）；传入时按 EffectiveData 重建并迁移；未传入时使用 EffectiveData 的默认空实例；
    - 两者最终都会重建 `runtime.data` 并绑定对应编译图；
- **运行态实例不能编译**：运行态实例上没有 `compile` 能力；需要切换算法图时，重新调用 `compile` 得到新的运行态实例（编译图可复用，运行态实例不复用）；
- 编译时：派生 EffectiveData → 校验 → 用 EffectiveData 重建 `runtime.data`，并迁移初始数据（原 Data 字段值保留；动态字段缺失则视为未产生）；
- 编译成功后，`runtime.data` 是 EffectiveData 实例，用户可直接操作（如预置动态字段、读取结果）；
- 编译失败（含控制流顺序校验失败）时不替换现有 `runtime.data`，保持原状；
- **运行态保留 `set_data` 能力**：可替换 Data；`set_data` 接受 EffectiveData 或可转换的基础 Data；检查点恢复同样按 EffectiveData 校验。
- **嵌套父模型重建的影响范围**：仅限当前编译图与运行态；父模型本身是共享的，重建后共享生效，不做隔离；重建不改变其他图 / 运行态已持有的实例。

**字段晋升（动态 → 静态）**

如果后续用户把 `profile` 正式定义进 `TableData`：

- 同名同类型：静态字段优先，动态登记合并；旧检查点可迁移；
- 同名不同类型：报错，提示类型不兼容。

**备选方案：BaseData 内框架管理的动态字段容器**

不改 Data 的 Pydantic schema，在 BaseData 中增加框架管理的动态存储（如 `__pydantic_extra__` 或专用字段），`DataRef` 解析时回退到该存储，类型校验用动态字段注册表。

- 优点：实现简单、不改 Data 类型；
- 缺点：字段不在模型 schema 中，序列化、校验与 IDE 支持较弱，且 `extra="allow"` 会弱化拼写错误保护；
- 作为实现兜底，不推荐作为首选。

**收益与代价**

- 收益：用户无需预定义所有中间字段，节点输出即可扩展 Data；数据依赖图与校验仍然完整；下游可消费、可追溯、可序列化。
- 代价：同一个基础 Data 类在不同图中会有不同的有效 schema，需要明确「运行时 Data 是 EffectiveData 子类」；检查点恢复要重建有效 schema；静态类型兼容判断较复杂，运行期校验是最终依据。

**剩余待确认**

- 无（2.11 相关决策已确认）

### 3. 改进点之间的关系

```
                    ┌──────────────────────────┐
                    │ 2.0 控制流/数据依赖分离   │◄── 控制流：用户显式连接
                    │ 2.1 数据契约驱动数据依赖  │◄── 数据依赖：框架自动维护（来自 DataRef）
                    │ 2.5 维度一等化           │
                    └────────────┬─────────────┘
                                 │ 产出 / 消费声明
                                 ▼
                    ┌──────────────────────────┐
                    │  2.2 DataPatch（变更集）   │
                    └──────┬─────────┬─────────┘
                           │         │
              ┌────────────▼───┐  ┌──▼──────────────┐
              │ 2.3 Data 版本  │  │ 2.6 字段级血缘   │
              │  + 缓存/增量   │  │  + provenance   │
              └──────┬─────────┘  └─────────────────┘
                     │
              ┌──────▼─────────────┐
              │ 2.7 检查点以版本为中心│
              └────────────────────┘

  2.4 载荷分离（DataView/PayloadRef）—— 支撑 2.2/2.3/2.7 的大数据场景
  2.8 多 Data、2.9 DataProcessor —— 扩展能力（待确认 / 可选）
  2.10 Data 中心 API —— 对外暴露 2.3/2.6 的能力
```

简单说：**控制流（用户显式连接）决定执行顺序；数据依赖（框架自动维护）来自数据契约（2.1 / 2.5），告诉框架「谁读谁写」→ DataPatch（2.2）记录「这次改了什么」→ 版本（2.3）区分「第几版」→ 血缘（2.6）与检查点（2.7）都建立在版本和 patch 之上**。载荷分离（2.4）解决大数据成本，多 Data / DataProcessor 是扩展，API（2.10）把能力暴露出去。

### 4. 优先级建议

| 阶段 | 改进项 | 原因 |
| --- | --- | --- |
| 阶段 1 先做 | 2.0 控制流与数据依赖分离；2.1 数据依赖自动维护与组装校验；2.2 DataPatch 最小版；2.4 载荷分离最小版（至少为快照/拷贝预留 DataView）；2.5 最小版（`DataRef` 契约）；2.11 动态字段（输出自动扩展 Data 字段） | 这些直接服务于「构建数据算法图、方便算法开发」的目标，且是后续能力的基础 |
| 阶段 2 前补 | 2.3 版本/缓存；2.6 字段级血缘；2.7 检查点以版本为中心 | 直接支撑可视化与过程数据查询 |
| 待项目负责人拍板 | 2.8 多 Data；2.9 DataProcessor | 需求与成本需权衡 |

### 5. 倾向

建议优先把 **「数据契约 + DataPatch + Data 版本」** 三个概念定下来：它们能把图、检查点、血缘、缓存统一到「Data 演进」这条主线上，让图退化为编排 / 控制流的一种表达方式——最贴合「以 Data 及处理为核心」的定位。

## 架构约束核对

- [x] 符合 `docs/architecture/README.md` 及架构细节文档
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - 本文档为建议稿，不改变现有 ADR/设计；
  - 若采纳，相关决策需按 `docs/decisions/` 的 ADR 流程确认后实施；
  - 与 ADR-001（以 Data 为核心）、ADR-004（算法图与工具类边界）、ADR-008（静态算法图与运行态）一致。

## 任务拆分计划

- TSK-018：数据契约驱动的组装与校验（若确认）
- TSK-019：DataPatch 与 Data 版本（若确认）
- TSK-020：Data 载荷分离与 DataView（若确认）
- TSK-021：字段级血缘与 Data 中心 API（若确认）

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| 过度设计 | 引入 DataPatch、版本、缓存、DataProcessor 等多个新概念 | 按优先级分批；先做最小闭环 |
| 兼容性 | 现有 DSG-001~003 需相应调整 | 通过新 ADR 修订，保留旧决策历史 |
| 缓存正确性 | 算法不确定性/外部 IO 会导致缓存失效 | 节点声明确定性/可缓存；缓存键包含版本 |
| 多 Data 复杂度 | DataContext 增加绑定与路径解析复杂度 | 先确认是否第一阶段需要 |
| 实现成本 | 载荷分离、版本管理需基础设施 | 先预留接口，按性能数据决定实现时机 |
