# CONTRIBUTING.md — 协作约定

本项目采用「AI 和人基于任务协作」的模式：需求经四层框架拆分为任务，AI 和人基于任务开发并提供结果报告，人随时 review 与介入，也支持人工直接提交代码。所有行为必须严格遵循开发准则与架构设计。

## 四层框架（人与 AI 共同遵守）

完整定义见 `docs/framework/OVERVIEW.md`，人与 AI 都在同一框架下工作：

1. **L1 需求规划**（`docs/requirements/`，REQ-NNN）：编写需求。
2. **L2 需求设计**（`docs/designs/`，DSG-NNN）：基于需求做具体设计，引用来源 REQ。
3. **L3 任务拆分**（`docs/tasks/`，TSK-NNN）：将设计拆为多个任务，引用来源 DSG。
4. **L4 任务执行**：每个任务按四阶段执行（意图理解 / 代码开发 / UT 验证回归 / alpha 测试回归），完成后产出报告（`docs/tasks/reports/RPT-TSK-NNN.md`）。

禁止跳层、禁止无来源任务、禁止跳阶段。

## 最高约束

- 开发准则：`docs/guides/DEVELOPMENT_STANDARDS.md`
- 架构设计：`docs/architecture/README.md`（总览，细节见 `docs/architecture/`）

人与 AI 的一切行为都必须遵循；冲突时以约束为准，修订约束走 `docs/decisions/` 的 ADR。

## 人如何提需求

1. 在 `docs/requirements/` 按模板新建 `REQ-NNN-简述.md`。
2. 在 `docs/designs/` 按模板新建 `DSG-NNN-简述.md`（引用 REQ）。
3. 在 `docs/tasks/` 按模板新建各 `TSK-NNN-简述.md`（引用 DSG）。
4. 在 `docs/progress/events.jsonl` 追加 `create` 事件，并更新 `REGISTRY.md`。

## 人如何执行任务

1. 在事件流追加 `claim` 事件登记 owner（同一任务同一时刻只有一个 owner）。
2. 在分支 `tsk/TSK-NNN-简述` 上按四阶段执行。
3. 产出报告，追加 `task_done` 事件，状态→review。

## 人如何 review

- AI 分支以 `ai/` 开头，人工分支以 `tsk/` 开头，提交信息含 `TSK-NNN`。
- review 重点：是否符合来源 REQ/DSG、四阶段是否完整、测试是否充分、报告是否真实、是否违反约束。
- 通过后追加 `approved` 事件，状态→done；有问题追加 `rejected` 事件退回。

## 分支策略

- `master`：稳定主线，只接纳经过 review 的合并。
- `ai/TSK-NNN-简述`：AI 工作分支。
- `tsk/TSK-NNN-简述`：人工工作分支。
- `feature/`、`fix/`：其他开发/修复分支。

## 进度记录

- 所有进度通过 `docs/progress/` 维护：事件流 `events.jsonl`（权威）+ 状态总览 `REGISTRY.md`。
- 先写事件，再改状态；有分歧以事件流为准。
- 详见 `docs/progress/README.md` 与 `docs/framework/WORKFLOW.md`。

## 提交信息格式

`<type>(<scope>): <描述> [TSK-NNN]`，例：`feat(core): 实现图调度 [TSK-003]`。人和 AI 统一遵守。

## 本地环境

- Git 需配置 `user.name` / `user.email`。
- 推送使用 HTTPS + Git Credential Manager（首次浏览器授权一次，之后自动用保存的凭据）。
