# 架构设计

本文档是「基于数据算法图的数据算法调用框架」的架构设计总览。框架借鉴 LangGraph 的图编排思想，以 **Data（数据）为核心**组织计算：Data 是运行态持有的共享数据载体，算法图通过「添加 + 连接」自由组装为完整的数据算法图。算法图是静态的，与 Data 解耦；运行态 `AlgorithmGraphRuntime` 负责把 Data 应用于算法图。

本文档保持精简，架构细节按章节拆分到同目录下的细节文档，见[架构文档索引](#架构文档索引)。具体技术选型与关键决策记录在 [`docs/decisions/`](../decisions/)。

## 目标

让使用者能像搭积木一样自由组装算法图，完成数据算法构建，同时保证可测试、可追溯、可扩展。

## 设计思想

- **以 Data 为核心**：共享 Data 置于中心，算法图通过输入/输出注解与 Data 交互，而非各自维护独立的输入/输出状态。
- **借鉴 LangGraph**：采用「图（Graph）+ 节点（Node）+ 连接（Connection）」的编排范式；状态组织方式以本框架的 Data 体系为准。
- **静态算法图 + 运行态**：算法图是静态的算法定义，不持有 Data；`AlgorithmGraphRuntime` 持有 Data 与 `CheckPointer`，负责输入/输出/超参数绑定、调度与检查点。同一静态算法图可应用于不同 Data。
- **超级步执行**：图按超级步推进，无依赖分支可并行，条件边可形成循环；每个超级步写入检查点，支持从指定节点恢复与重跑。
- **自由组装**：通过「添加算法图节点」与「连接」搭建数据算法图；最小单位为单节点算法图，多节点算法图由算法图节点组成。
- **两级扩展**：Data 与算法图均采用多级继承，框架提供基类与默认实现，使用者可派生自定义 Data 类与自定义算法图。
- **职责边界**：完整算法以算法图形式承载；归一化等细粒度通用操作归入工具类，由算法实现按需调用。
- **构建与消费两步**：数据算法的本质分为「构建数据维度信息」与「消费数据获取最终结果」两步；框架围绕这两步组织 Data 与算法图，并支持追溯数据从产生到消费的全过程。

## 核心概念速览

| 概念 | 说明 |
| --- | --- |
| Data | 共享数据载体，基类为 BaseData（Pydantic）；分为元数据层、数据内容层、扩展参数层；由运行态持有 |
| Channel | 字段写入归并策略；框架不检测并发写入冲突，结果由使用者负责 |
| Checkpoint | 超级步结束后由运行态 CheckPointer 保存的执行快照，用于恢复、调整后继续执行与从指定节点重跑 |
| AlgorithmGraph | 静态算法定义，最小单位为单节点算法图；多节点算法图的节点是算法图集合；不持有 Data |
| InputField / OutputField / HyperParam | 算法图字段上的 `Annotated` 标注，声明输入来源、输出去向与合并方式、超参数来源 |
| AlgorithmGraphRuntime | 运行态调度器，持有 Data 与 CheckPointer，负责绑定、执行、输出归并、检查点 |
| Utility | 归一化等细粒度通用操作，不构成算法图 |
| Connection | 算法图节点间的依赖与数据通路，并承担两端数据维度的匹配校验 |
| Graph Engine | 运行态中的调度组件：驱动超级步、并行调度、通道归并、条件路由与检查点管理 |
| API | 对外提供「组装算法图 → 运行态执行」的入口 |

各概念的完整定义与约束见对应细节文档。

## 分层

```
src/core/        图引擎、调度、依赖解析
src/algorithms/  算法图实现（完整算法）
src/utils/       通用工具类（归一化等细粒度操作，非算法图）
src/api/         对外调用接口
```

第一阶段模块清单、模块间依赖关系与算法层边界详见 [DSG-004](../designs/DSG-004-first-stage-modules.md)。

## 架构文档索引

| 章节 | 细节文档 | 主要内容 |
| --- | --- | --- |
| Data 数据模型 | [data-model.md](data-model.md) | BaseData、结构分层、继承体系、契约、生命周期、通道与检查点归属 |
| 数据算法的本质与 Data 细分 | [data-algorithm.md](data-algorithm.md) | 构建端、消费端、Data 细分与全过程可追溯 |
| 数据维度与算法语义 | [data-dimensions.md](data-dimensions.md) | 数据维度分类、算法消费谱系 |
| 算法图体系 | [algorithm-graph.md](algorithm-graph.md) | 静态算法图、单节点/多节点、注解式输入输出与超参数、`run()`、职责粒度 |
| 执行模型 | [execution-model.md](execution-model.md) | 运行态、超级步、并行、循环、共享 Data、检查点与失败语义 |
| 框架统一能力 | [runtime-capabilities.md](runtime-capabilities.md) | 异步/多线程、日志、异常、监控、血缘与审计 |
| 可训练算法图 | [trainable-graph.md](trainable-graph.md) | 训练本质、三种方法、梯度路径、双层训练、收敛与复用 |

## 未来规划

框架按以下五个阶段逐步演进：

1. **构建数据算法图，方便算法开发**（当前阶段）：提供 Data 与算法图的多级继承体系、图的组装与执行能力，让算法开发聚焦于算法本身。
2. **算法图可视化，提供过程数据与结果查询**：在执行能力之上增加可视化展示，支持查看执行过程数据与最终结果。
3. **低代码编排，快速开发验证**：在可视化基础上提供低代码方式编排算法图，快速开发并验证算法可行性。
4. **AI 自动构建数据算法图**：利用 AI 自动生成 / 组装算法图，降低图构建门槛。
5. **算法图可训练优化**：支持对算法图进行训练与优化，完善算法图对 Data 中全部相关信息（元数据与数据内容）的消费能力，具体技术思路见[可训练算法图](trainable-graph.md)。

## 附录：架构决策映射

关键设计取向均已在 `docs/decisions/` 中记录为 ADR，便于追溯决策依据与取舍理由：

| ADR | 对应架构章节 |
| --- | --- |
| [ADR-001](../decisions/ADR-001-data-centric-graph.md) 以 Data 为核心的图编排架构 | 设计思想、核心概念 |
| [ADR-002](../decisions/ADR-002-data-inheritance-dict-extension.md) Data 的多级继承与字典式扩展参数 | [Data 数据模型](data-model.md) |
| [ADR-003](../decisions/ADR-003-sequential-execution.md) 顺序执行，不引入图级并发调度（已废弃，被 ADR-007 取代） | 历史决策 |
| [ADR-004](../decisions/ADR-004-subgraph-vs-utility.md) 算法图与工具类的职责边界 | [算法图体系](algorithm-graph.md) |
| [ADR-005](../decisions/ADR-005-data-contract-and-lineage.md) Data 三层结构、数据契约与血缘追溯 | [Data 数据模型](data-model.md)、[数据维度与算法语义](data-dimensions.md) |
| [ADR-006](../decisions/ADR-006-trainable-graph-bypass.md) 可训练算法图：绕行策略与双层训练 | [可训练算法图](trainable-graph.md) |
| [ADR-007](../decisions/ADR-007-parallel-loop-checkpoint.md) 并行、循环与检查点执行模型（DataGraph 为历史名称；Data/检查点归属由 ADR-008 修订） | [执行模型](execution-model.md)、[Data 数据模型](data-model.md) |
| [ADR-008](../decisions/ADR-008-static-algorithm-graph-runtime.md) 静态算法图、运行态持有 Data 与注解式输入输出 | [算法图体系](algorithm-graph.md)、[执行模型](execution-model.md)、[Data 数据模型](data-model.md) |

> ADR 除 ADR-003 已废弃外，当前均为「提议」，需经项目负责人确认后方可作为强制约束。
