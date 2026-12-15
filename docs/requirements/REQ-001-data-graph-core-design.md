# REQ-001 — Data 与 DataGraph 核心设计

- **ID**：REQ-001
- **状态**：draft
- **创建时间**：2026-12-15T22:10:40+08:00
- **创建者**：AI

## 背景

架构文档已明确「以 Data 为核心的图编排框架」，但核心对象尚未落到可实现的设计层面：

- Data 基类的技术形态（Pydantic 模型）、扩展方式（`extension` 字典）、共享 Data 的更新与并发语义均未定义；
- 图的执行模型、并行与循环、条件路由、检查点与恢复未定义；
- 现有 ADR-003 规定「不引入图级并发调度」，无法满足 DataGraph 需要支持并行、循环，以及从指定节点重跑调试的需求。

## 目标

1. 定义 **BaseData**：基于 Pydantic 的数据建模基类，包含建模字段与 `extension` 扩展字典；在 BaseData 内声明字段通道（Channel）并提供检查点能力（快照 / 恢复）；节点可直接修改共享 Data，框架不检测并发冲突。
2. 定义 **DataGraph**：参考 LangGraph StateGraph 的图构建与执行模型，以 BaseData 子类为泛型参数并自身持有共享 Data；支持并行、循环、条件路由、检查点、恢复与从指定节点重跑。
3. 明确 BaseData 与 DataGraph 的协作边界，使设计可实现、可测试、可扩展。

## 范围

- 包含：BaseData、Channel、DataSnapshot、DataGraph 构建器、CompiledDataGraph、超级步执行引擎、Checkpoint / CheckpointStore、恢复与重跑语义、接口与数据结构、错误语义。
- 不包含：具体算法实现、可视化前端、低代码编排、AI 自动建图、训练实现；不包含分布式执行与持久化存储的具体选型（仅定义接口）。

## 验收标准

1. 设计文档明确 BaseData 的字段、`extension`、Channel 注册与归并规则、检查点能力及边界。
2. 设计文档明确 DataGraph 的节点 / 边 / 条件边 API、并行 fan-out / fan-in、循环与终止条件、超级步执行语义。
3. 设计文档明确 Checkpoint 的模型、存储接口、恢复 / 更新 / 从节点重跑流程，以及失败恢复与兼容性校验。
4. 设计与现有架构 / ADR 的关系清晰；与 ADR-003 的冲突通过新 ADR 处理。
5. 设计可拆分为可执行的 TSK，并覆盖单元测试与集成测试要点。

## 关联设计

- DSG-001 — BaseData 设计
- DSG-002 — DataGraph 设计
