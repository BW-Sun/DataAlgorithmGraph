# DSG-004 — 第一阶段模块体系与模块关系设计

- **ID**：DSG-004
- **状态**：draft
- **来源需求**：REQ-002
- **创建时间**：2026-12-22T22:26:39+08:00
- **创建者**：AI

## 概述

本设计明确第一阶段（构建数据算法图，方便算法开发）所需的模块清单、模块职责、模块间依赖方向与分层结构，并界定核心层、算法层、工具层与入口层的边界。

## 来源需求回顾

REQ-002 要求：

1. 明确第一阶段需要的模块清单，区分已设计模块与待补模块；
2. 明确模块之间的依赖关系与依赖方向约束；
3. 明确算法层（数据处理算法模块）的定位、边界与组织方式。

## 技术方案

### 1. 模块清单

#### 1.1 核心层（`src/core/`）

| 模块 | 职责 | 状态 |
| --- | --- | --- |
| `data`（BaseData / Channel / DataRef） | 数据模型、字段通道、字段引用 | 已设计（DSG-001） |
| `algorithm_graph`（AlgorithmGraph / 注解） | 静态算法图定义、输入/输出/超参数声明、`run()` | 已设计（DSG-002） |
| `runtime`（AlgorithmGraphRuntime） | 运行态调度、绑定、超级步、输出归并 | 已设计（DSG-003） |
| `checkpoint`（CheckPointer） | 检查点保存 / 恢复 / 历史 | 已设计（DSG-003） |
| `errors`（异常模块） | 统一异常体系、错误码、上下文 | 待补 |
| `logging`（日志模块） | 统一 logger、结构化日志、上下文传播 | 待补 |
| `config`（配置模块） | RuntimeConfig / 日志配置等 | 待补 |
| `validation`（校验模块） | 图校验、DataRef 解析校验、注解/输出校验 | 待补 |
| `serialization`（序列化模块） | Data / Checkpoint / DataRef / 血缘编解码、指纹 | 待补 |
| `lineage`（血缘模块） | 最小算法图粒度的血缘记录 | 待补 |
| `monitoring`（监控/指标模块） | 运行指标采集 | 待补 |
| `lifecycle`（生命周期/资源模块） | 线程池、事件循环、超时与取消 | 待补 |

#### 1.2 算法层（`src/algorithms/`）

| 模块 | 职责 |
| --- | --- |
| 算法元数据 / 注册 | 算法名称、版本、类别、注册与获取 |
| 领域算法基类 | TableAlgorithm / TimeAlgorithm 等公共输入声明 |
| 构建类算法 | 表画像、结构推断等 |
| 消费类算法 | 主键发掘、质量检测等 |
| 复合算法图 | 由算法图节点组装 |

#### 1.3 工具层（`src/utils/`）

| 模块 | 职责 |
| --- | --- |
| 数据处理工具 | 归一化、清洗、统计、采样、类型推断等纯函数 |

#### 1.4 入口层（`src/api/`、`tests/`、`examples/`）

| 模块 | 职责 |
| --- | --- |
| API 入口 | 对外暴露 Runtime / Graph 的调用入口 |
| 测试辅助 | Data fixtures、图构建辅助、断言工具 |
| 示例 | 组装与运行算法图的示例 |

### 2. 模块关系图

```
                       ┌─────────────────────────────┐
                       │        src/algorithms/      │
                       │  算法元数据 / 领域基类       │
                       │  构建类 / 消费类 / 复合算法  │
                       └─────────────┬───────────────┘
                                     │ 依赖
                                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                          src/core/                              │
│                                                                 │
│   ┌──────────────┐      ┌────────────────────┐                 │
│   │   data       │◄─────│  algorithm_graph   │                 │
│   │ BaseData     │      │  AlgorithmGraph    │                 │
│   │ Channel      │      │  InputField/Output │                 │
│   │ DataRef      │      │  HyperParam        │                 │
│   └──────┬───────┘      └─────────┬──────────┘                 │
│          │                        │                            │
│          │       ┌────────────────▼──────────┐                 │
│          └──────►│        runtime            │                 │
│                  │ AlgorithmGraphRuntime     │                 │
│                  │ Binding / Superstep       │                 │
│                  └───────┬─────────┬─────────┘                 │
│                          │         │                           │
│                  ┌───────▼───┐  ┌──▼────────────┐              │
│                  │ checkpoint│  │  校验模块      │              │
│                  │ CheckPointer│ │ DataRef/图校验 │              │
│                  └───────┬───┘  └───────────────┘              │
│                          │                                     │
│   ┌──────────────────────▼──────────────────────────┐         │
│   │  支撑模块（横切）：异常 / 日志 / 配置 / 序列化    │         │
│   │  血缘 / 监控 / 生命周期                          │         │
│   └─────────────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────────────┘
          ▲                                       ▲
          │ 使用                                  │ 使用
┌─────────┴─────────┐                    ┌────────┴────────┐
│    src/utils/     │                    │   src/api/      │
│  数据处理工具     │                    │  对外入口       │
└───────────────────┘                    └─────────────────┘
```

### 3. 依赖方向约束

允许的依赖方向：

```
algorithms ──► core
algorithms ──► utils
api ──► core, algorithms
tests ──► core, algorithms, utils
examples ──► core, algorithms
core ──► utils（仅允许：core 使用纯工具函数）
```

禁止的依赖：

- `core` 不依赖 `algorithms` / `api`；
- `utils` 不依赖 `core`（工具类保持纯函数，不感知 Data / Runtime）；
- `algorithms` 不依赖 `runtime` / `checkpoint` / `api`（算法图不持有 Data、不写检查点）。

### 4. 关键关系说明

| 关系 | 说明 |
| --- | --- |
| `AlgorithmGraph` → `BaseData` | 通过泛型 `AlgorithmGraph[DataT]` 声明操作的 Data 类型；通过 `DataRef` 引用 Data 字段 |
| `Runtime` → `AlgorithmGraph` | 运行态创建运行视图、绑定输入/超参数、调用 `run()`、收集输出 |
| `Runtime` → `BaseData` | 运行态持有 Data；按 Channel 归并输出并写回 |
| `Runtime` → `CheckPointer` | 每个超级步保存/恢复检查点 |
| `Runtime` → 校验 | 执行前校验图、`DataRef`、注解与输出 |
| `Runtime` → 日志/监控/血缘 | 通过 Observer 钩子统一采集 |
| `Runtime` → 异常 | 统一捕获、包装、抛出 |
| `Runtime` → 配置 | `RuntimeConfig` 控制行为 |
| `CheckPointer` → 序列化 | 使用序列化模块生成/恢复 Data 快照 |
| `algorithms` → `utils` | 算法内部调用工具函数，工具不建图 |
| `algorithms` → `algorithm_graph` | 继承算法图基类并声明注解 |
| `api` → `runtime` | 对外暴露运行入口 |
| `api` → `algorithms` | 暴露算法注册/获取（可选） |

### 5. 分层视图

```
┌──────────────────────────────────────────────┐
│ 入口层    src/api  /  examples  /  tests      │
├──────────────────────────────────────────────┤
│ 算法层    src/algorithms                     │
│           （完整算法，依赖 core + utils）      │
├──────────────────────────────────────────────┤
│ 核心层    src/core                           │
│           data / algorithm_graph / runtime    │
│           checkpoint / 校验                    │
│           + 支撑：异常/日志/配置/序列化/血缘/监控 │
├──────────────────────────────────────────────┤
│ 工具层    src/utils                          │
│           （纯函数，无状态）                   │
└──────────────────────────────────────────────┘
```

### 6. 算法层（数据处理算法模块）设计

#### 6.1 定位与边界

- `src/algorithms/` 是**完整算法**的实现层，每个算法图是一个完整算法；
- 算法模块只依赖 `core` 的数据模型、注解与算法图基类，不依赖 Runtime / CheckPointer；
- 算法不直接访问 Data、不持有 Data、不写检查点、不直接写日志或血缘；
- 归一化等细粒度操作放 `utils`，在算法内部调用，不建算法图；
- 依赖方向保持单向：`algorithms → core`、`algorithms → utils`；`core` 不反向依赖 `algorithms`。

#### 6.2 算法分类

按“数据算法本质两步”划分：

| 类别 | 作用 | 示例 |
| --- | --- | --- |
| 构建类（builder） | 构建 Data 的元数据 / 数据维度信息 | 表结构推断、表画像、时序元数据构建 |
| 消费类（consumer） | 消费 Data 得出结果 | 表主键发掘、数据质量检测、异常检测 |
| 复合类（composite） | 由算法图节点组装成更大的完整算法 | 表画像 + 主键发掘组合 |

每个算法图通过类级元数据声明类别、名称、版本、说明，便于后续注册、可视化、低代码与 AI 建图。

#### 6.3 公共抽象

1. **`AlgorithmGraph[DataT]`**：框架已有基类，提供 `nodes`、边、`run()`、注解收集等；
2. **领域算法基类**（如 `TableAlgorithm(AlgorithmGraph[TableData])`）：
   - 声明该领域常用的公共输入字段（`table_name`、`columns`、`rows` 等）；
   - 子类继承后只需补充自己的输入、输出、超参数；
   - 避免每个算法重复写相同注解。

算法元数据：

```python
class AlgorithmMeta:
    name: str                 # 如 "table.primary_key"
    version: str              # 算法版本
    category: Literal["builder", "consumer", "composite"]
    description: str
    tags: tuple[str, ...] = ()
```

#### 6.4 组织方式

**单节点算法图（最小单位）**：

```python
class PrimaryKeyGraph(TableAlgorithm):
    meta = AlgorithmMeta(
        name="table.primary_key",
        version="0.1",
        category="consumer",
        description="表主键发掘",
    )
    threshold: Annotated[float, HyperParam(
        data.extension["algo.primary_key.threshold"], default=0.8
    )]
    primary_keys: Annotated[list[str], OutputField(data.primary_keys)]

    def run(self) -> None:
        self.primary_keys = find_primary_keys(
            self.table_name, self.columns, self.rows, self.threshold
        )
```

**多节点算法图**：`nodes` 是算法图集合，通过边/条件边组合；默认 `run()` 由运行态调度子图，需要自定义编排时覆写。复合图本身也是一个完整算法，可继续作为上层节点。

#### 6.5 `run()` 内部结构

1. 读取运行态绑定的输入与超参数；
2. 调用 `utils` 做数据预处理/计算；
3. 显式赋值输出字段；
4. 不碰 Data 实例、不碰 Runtime。

#### 6.6 算法间的复用与组合

- **算法图复用**：算法图本身静态、无状态，可作为节点嵌入其他算法图；
- **公共算法基类复用**：共享输入声明、公共校验与结果构造；
- **工具类复用**：纯函数，算法内部按需调用；
- **超参数复用**：通过 `DataRef` 指向 `data.extension[...]` 的统一命名空间（建议 `algo.<name>.<param>`），默认值写在 `HyperParam`。

#### 6.7 算法注册与发现（第一阶段轻量）

```python
@register_algorithm("table.primary_key")
class PrimaryKeyGraph(TableAlgorithm):
    ...
```

- 第一阶段只做内存注册 + 显式导入，不做自动扫描 / 插件机制；
- 供运行态 / 示例 / CLI 按名称获取算法图类；
- 后续阶段的可视化、低代码编排、AI 建图都依赖它。

#### 6.8 模块目录建议

```
src/algorithms/
  __init__.py
  meta.py              # AlgorithmMeta / register_algorithm
  base.py              # TableAlgorithm / TimeAlgorithm 等领域基类
  table/
    __init__.py
    profile.py         # 构建类：表画像
    primary_key.py     # 消费类：主键发掘
    quality.py
  time/
    ...
  composite/
    ...
```

#### 6.9 测试要点

- 声明契约测试：`DataRef` 能在目标 Data 类型上解析，类型匹配；
- 输入/输出测试：必填输出必须显式赋值，未赋值报错；
- 功能测试：用 `TableData` fixture 验证算法结果；
- 边界测试：空数据、空字段、缺失值、类型边界；
- 确定性测试：同输入同结果（随机种子作为超参数）；
- 集成测试：通过 `AlgorithmGraphRuntime` 执行，验证绑定、写回、检查点与血缘记录。

### 7. 第一阶段落地顺序

1. 定义 `AlgorithmMeta`、领域算法基类（如 `TableAlgorithm`）；
2. 写 2 个示例算法：1 个构建类（表画像）+ 1 个消费类（主键发掘）；
3. 沉淀公共工具类规范与首批工具；
4. 增加算法注册表（轻量）；
5. 补测试 fixtures 与算法测试模板；
6. 再逐步扩充算法库。

### 8. 待补核心支撑模块优先级

| 优先级 | 模块 | 说明 |
| --- | --- | --- |
| P0 | 异常模块 | 统一异常基类、错误码、上下文、异常链包装 |
| P0 | 日志模块 | 统一 logger、结构化字段、上下文传播、Observer 集成 |
| P0 | 配置模块 | RuntimeConfig、日志配置、配置加载与校验 |
| P0 | 校验模块 | 图结构、DataRef、注解/输出校验 |
| P0 | 数据构建/加载模块 | 领域 Data（TableData / TimeData）、元数据构建、数据加载 |
| P0 | 序列化模块 | Data / Checkpoint / DataRef / 血缘编解码、图指纹 |
| P1 | 血缘模块 | 采集器、记录存储、查询 |
| P1 | 监控/指标模块 | step 数、节点耗时、成功/失败计数 |
| P1 | 测试辅助模块 | Data fixtures、图构建辅助、断言工具 |
| P1 | 注册/发现模块 | 算法图轻量注册表 |
| P1 | 生命周期/资源模块 | 线程池、事件循环、超时、取消 |
| P1 | CheckPointer 持久化实现 | 文件 / SQLite（如需要跨进程恢复） |
| P1 | CLI / 入口模块 | 运行图、加载配置、查看检查点/血缘 |

## 架构约束核对

- [x] 符合 `docs/architecture/README.md` 及架构细节文档
- [x] 符合 `docs/guides/DEVELOPMENT_STANDARDS.md`
- 说明：
  - 模块分层与 `docs/architecture/README.md` 的「分层」章节一致；
  - 算法层与工具层边界与 ADR-004（算法图与工具类的职责边界）一致；
  - 运行态、算法图、Data 的关系与 ADR-008、DSG-001~003 一致；
  - 依赖方向与 `docs/guides/CLEAN_CODE_PYTHON.md` 中「`core` 不依赖 `algorithms` / `api`」一致。

## 任务拆分计划

- TSK-012：核心支撑模块 P0（异常、日志、配置、校验、序列化）设计与实现
- TSK-013：数据构建/加载模块（TableData / TimeData、元数据构建、加载）
- TSK-014：算法元数据、领域算法基类与算法注册表
- TSK-015：首批算法（表画像、主键发掘）与工具类
- TSK-016：血缘、监控、测试辅助模块
- TSK-017：模块依赖约束的静态检查与集成测试

## 风险与取舍

| 风险 / 取舍 | 说明 | 应对 |
| --- | --- | --- |
| 模块数量增加 | 第一阶段引入多个支撑模块，可能过度设计 | 按 P0/P1 分批落地，P0 只做最小实现 |
| 依赖方向失控 | 实现时可能出现 core 反向依赖 algorithms | 用 import-linter 等静态检查固化依赖方向 |
| 算法与工具边界模糊 | 细粒度操作是否建图存在主观判断 | 以 ADR-004「是否构成完整算法」为唯一判据，review 把关 |
| 领域基类约束过强 | 公共输入声明可能不适用于所有算法 | 领域基类可选继承，不强制全量输入 |
| 注册表与后续阶段耦合 | 轻量注册表需兼容可视化/低代码/AI 建图 | 先保留 name/version/category/description 元数据 |
