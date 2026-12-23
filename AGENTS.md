# AGENTS.md — AI 工作约定

本文件是 AI agent 在本项目中工作的“入职手册”。所有 AI 参与的开发都应遵守以下约定。

## 项目目标

构建一个基于数据算法图的数据算法调用框架，可自由组装算法图，完成数据算法构建。

## 开发框架（必须遵循）

本项目采用四层 AI 开发框架，完整定义见 `docs/framework/OVERVIEW.md` 与 `docs/framework/WORKFLOW.md`：

- **L1 需求规划**：`docs/requirements/` — REQ-NNN
- **L2 需求设计**：`docs/designs/` — DSG-NNN（引用来源 REQ）
- **L3 任务拆分**：`docs/tasks/` — TSK-NNN（引用来源 DSG）
- **L4 任务执行**：每个任务按四阶段执行并产出报告 `docs/tasks/reports/RPT-TSK-NNN.md`
  - P1 任务意图理解 → P2 代码开发 → P3 UT 验证回归 → P4 alpha 测试回归

**禁止跳层、禁止无来源的任务、禁止跳阶段。**

## 最高约束

所有行为（AI 和人）必须严格遵循：

- 开发准则：`docs/guides/DEVELOPMENT_STANDARDS.md`
- **Python Clean Code 准则：`docs/guides/CLEAN_CODE_PYTHON.md`（编写/审查 Python 代码时必须逐条遵守，含提交前自检清单）**
- 架构设计：`docs/architecture/README.md`（总览）；架构细节见 `docs/architecture/` 下各章节文档

与约束冲突时，以约束为准；需修订约束时走 `docs/decisions/` 的 ADR 流程，不得绕过。

## 目录职责

| 目录 | 职责 | AI 可否修改 |
| --- | --- | --- |
| `docs/requirements/` | 需求文档 | 可（按模板） |
| `docs/designs/` | 设计文档 | 可（按模板，引用 REQ） |
| `docs/tasks/` | 任务卡 | 可（按模板，引用 DSG） |
| `docs/tasks/reports/` | 任务报告 | 可（按模板） |
| `docs/progress/` | 进度记录（事件流 + 状态总览） | 可（按规则追加事件） |
| `docs/guides/` | 开发准则（约束） | 谨慎，改约束需人确认 |
| `docs/framework/` | 框架定义 | 谨慎，改框架需人确认 |
| `docs/decisions/` | 架构决策记录（ADR） | 可新建，需人确认 |
| `docs/architecture/` | 架构设计总览与架构细节文档 | 谨慎，改架构需人确认 |
| `docs/discussions/` | 讨论稿（讨论中的中间文档，非正式设计） | 可（讨论阶段） |
| `src/core/` | 图引擎、调度、依赖解析 | 谨慎，需有对应 TSK |
| `src/algorithms/` | 算法图实现（完整算法，如主键发掘） | 可，需带测试 |
| `src/utils/` | 通用工具类（归一化等细粒度操作，非算法图） | 可，需带测试 |
| `src/api/` | 对外调用接口 | 谨慎，需有对应 TSK |
| `tests/` | 单元测试与集成测试 | 可，改代码必须补测试 |
| `examples/`、`config/`、`scripts/` | 示例、配置、脚本 | 可 |
| `.ai/` | AI 中间产物（不进 Git） | 可，仅本地 |

## 编码规范

- 提交信息格式：`<type>(<scope>): <描述> [TSK-NNN]`
  - type：`feat` / `fix` / `docs` / `refactor` / `test` / `chore`
  - scope：`core` / `algorithms` / `utils` / `api` / `docs` 等
  - 例：`feat(algorithms): 新增归一化节点 [TSK-003]`
- 提交信息必须包含关联的 `TSK-NNN`。
- 每次代码改动必须附带或更新对应测试。
- 公开接口需有文档字符串或注释说明用途。

## 工作流程

1. 在 `docs/tasks/` 找到对应任务卡（TSK）；若没有，先按四层框架补齐需求/设计/任务。
2. 在事件流 `docs/progress/events.jsonl` 追加 `claim` 事件登记 owner，并更新 `REGISTRY.md`。
3. 在分支 `ai/TSK-NNN-简述` 上工作（人工用 `tsk/TSK-NNN-简述`）。
4. 按四阶段执行：P1 意图理解 → P2 代码开发 → P3 UT 验证回归 → P4 alpha 测试回归，每阶段写入任务卡。
5. 产出报告 `docs/tasks/reports/RPT-TSK-NNN.md`，追加 `task_done` 事件，状态→review。
6. 推送分支；合并 `master` 由人 review 通过后执行。

## 边界

- `.ai/plans/`、`.ai/logs/`、`.ai/scratch/` 仅本地，不进 Git。
- 状态变更先写事件流再改总览；同一任务同一时刻只有一个 owner。
- 架构级改动先写 `docs/decisions/` 的 ADR，等人确认再实施。
- 遇到不确定的需求，先问人，不要臆测。

## 讨论约定

与用户讨论设计、方案时（包括对现有设计的改进讨论），必须遵守以下要求：

1. **先完整理解并复述**：确认与用户说的是同一件事，再展开；有歧义先澄清。
2. **补充想法**：把用户未展开的部分落到具体机制、边界、例子和影响范围，不要只重复用户的话。
3. **指出问题**：发现想法不正确或不完善时，要明确指出并说明原因，例如：
   - 概念冲突或与现有设计/ADR 矛盾；
   - 遗漏的场景或边界条件；
   - 潜在成本、复杂度或过度设计；
   同时给出替代方案或改进建议。
4. **记录讨论结论**：讨论过程中的方案建议与结论写入 `docs/discussions/` 下的讨论稿（命名 `discussion-NNN-简述.md`），与正式设计（`docs/designs/`）区分；讨论稿可引用 REQ/DSG，但不修改正式设计。
5. **区分已确认与待拍板**：不替用户做决定；需要决策的点单独列出，等待用户确认。
6. **定稿后再同步正式设计**：讨论全部结束后，再根据讨论稿统一修改正式设计、架构文档与 ADR，并走 ADR 流程。
7. **修改正式设计与开发必须得到明确命令**：只有用户明确给出「修改正式设计 / 开始开发 / 落地实施」等命令时，才允许修改正式设计、架构文档、ADR、需求文档与代码；其余所有交流、讨论、建议一律视为讨论，只能在 `docs/discussions/` 下增删改讨论稿，不得改动正式设计、架构文档、ADR、需求文档、代码或其他正式文件。
