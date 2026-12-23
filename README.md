# DataAlgorithmGraph

## 项目目标

构建一个基于数据算法图的数据算法调用框架，可自由组装算法图，完成数据算法构建。

## AI 开发框架

本项目采用四层 AI + 人协作开发框架：**需求规划 → 具体设计 → 任务拆分 → 任务执行（提供结果报告）**。所有行为（AI 和人）都基于任务展开，所有需求进度通过记录维护，防止冲突与混乱，并严格遵循外部的开发准则与架构设计。

详见 [docs/framework/OVERVIEW.md](docs/framework/OVERVIEW.md) 与 [docs/framework/WORKFLOW.md](docs/framework/WORKFLOW.md)。

| 层 | 产物 | 目录 | ID |
| --- | --- | --- | --- |
| L1 需求规划 | 需求文档 | `docs/requirements/` | REQ-NNN |
| L2 需求设计 | 设计文档 | `docs/designs/` | DSG-NNN |
| L3 任务拆分 | 任务卡 | `docs/tasks/` | TSK-NNN |
| L4 任务执行 | 任务报告 | `docs/tasks/reports/` | RPT-TSK-NNN |

任务执行四阶段：P1 意图理解 → P2 代码开发 → P3 UT 验证回归 → P4 alpha 测试回归。

## 协作与约束

- [CONTRIBUTING.md](CONTRIBUTING.md)：协作约定（提需求、执行、review、分支、进度）
- [AGENTS.md](AGENTS.md)：AI 工作约定
- [开发准则](docs/guides/DEVELOPMENT_STANDARDS.md)：强制约束
- [Python Clean Code 准则](docs/guides/CLEAN_CODE_PYTHON.md)：Python 代码风格与质量要求（AI 强制遵守）
- [架构设计](docs/architecture/README.md)：架构约束（总览；细节见 `docs/architecture/`）
- [架构决策记录](docs/decisions/)：ADR
- [进度记录](docs/progress/)：事件流 + 状态总览（单一事实源）

## 目录结构

```
docs/
  architecture/  架构设计总览 + 架构细节文档
  discussions/   讨论稿（讨论中的中间文档，非正式设计）
  framework/     框架定义（总览、工作流）
  guides/        开发准则（约束）
  requirements/  L1 需求
  designs/       L2 设计
  tasks/         L3 任务卡 + L4 报告
  progress/      进度记录（事件流 + 总览）
  decisions/     架构决策记录（ADR）
  specs/         历史任务规格（兼容旧内容）
src/core/        框架核心：图引擎、调度、依赖解析
src/algorithms/  算法节点实现
src/utils/       通用工具类
src/api/         对外调用接口
tests/           测试
examples/        组装算法图的示例
config/          示例配置
scripts/         开发/校验脚本
.ai/             AI 中间产物（不进 Git）
```
