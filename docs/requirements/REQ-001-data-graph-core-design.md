# REQ-001 — BaseData、算法图与运行态核心设计

- **ID**：REQ-001
- **状态**：draft
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 背景

架构文档已明确「以 Data 为核心的图编排框架」，但核心对象尚未落到可实现的设计层面：

- Data 基类的技术形态（Pydantic 模型）、扩展方式（`extension` 字典）、共享 Data 的更新与并发语义均未定义；
- 算法图的静态/运行态边界、输入输出与超参数声明、并行与循环、条件路由、检查点与恢复未定义；
- 现有 ADR-003 规定「不引入图级并发调度」，无法满足算法图需要支持并行、循环，以及从指定节点重跑调试的需求。

## 目标

1. 定义 **BaseData**：基于 Pydantic 的数据建模基类，包含建模字段与 `extension` 扩展字典；在 BaseData 内声明字段通道（Channel）；检查点从 BaseData 移除，由运行态 `CheckPointer` 负责。
2. 定义 **AlgorithmGraph**：静态算法图，最小单位为单节点算法图，多节点算法图由算法图节点组成；`nodes` 是算法图集合；不持有 Data；输入/输出/超参数用用户自定义字段 + `Annotated` 标注声明，字段引用使用 `data.xxx.yyy` 形式；包含由运行态调用的 `run()`。
3. 定义 **AlgorithmGraphRuntime**：运行态调度器，持有 Data 与 CheckPointer；根据 Data 与标注处理输入、输出、超参数；支持并行、循环、条件路由、检查点、恢复与从指定节点重跑。
4. 明确 BaseData、AlgorithmGraph 与 AlgorithmGraphRuntime 的协作边界，使设计可实现、可测试、可扩展。

## 范围

- 包含：BaseData、Channel、AlgorithmGraph（单节点/多节点）、InputField / OutputField / HyperParam 注解、AlgorithmGraphRuntime、超级步执行引擎、Checkpoint / CheckPointer、恢复与重跑语义、接口与数据结构、错误语义。
- 不包含：具体算法实现、可视化前端、低代码编排、AI 自动建图、训练实现；不包含分布式执行与持久化存储的具体选型（仅定义接口）。

## 验收标准

1. 设计文档明确 BaseData 的字段、`extension`、Channel 注册与归并规则，以及检查点归属运行态的边界。
2. 设计文档明确 AlgorithmGraph 的单节点/多节点模型、`data.xxx.yyy` 形式的注解式输入/输出/超参数、`run()` 契约与输出显式赋值语义，以及血缘追溯到最小算法图粒度。
3. 设计文档明确 AlgorithmGraphRuntime 的 Data 持有、节点/边/条件边 API、并行 fan-out / fan-in、循环与终止条件、超级步执行语义。
4. 设计文档明确 Checkpoint 的模型、存储接口、恢复 / 更新 / 从节点重跑流程，以及失败恢复与兼容性校验。
5. 设计与现有架构 / ADR 的关系清晰；与 ADR-003 的冲突及设计调整通过 ADR-007 / ADR-008 处理。
6. 设计可拆分为可执行的 TSK，并覆盖单元测试与集成测试要点。

## 关联设计

- DSG-001 — BaseData 设计
- DSG-002 — AlgorithmGraph 设计
- DSG-003 — AlgorithmGraphRuntime 设计
