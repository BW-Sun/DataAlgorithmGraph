# DataAlgorithmGraph

项目初始化。

## 项目目标

当前项目目标为构建一个基于数据算法图的数据算法调用框架，可自由组装算法子图，完成数据算法构建。

## 协作模式

本项目采用「人下指令、AI 执行」的模式：人提出需求与验收标准，AI 负责实现与提交，人随时 review 与介入，也支持人工直接提交代码。

- [CONTRIBUTING.md](CONTRIBUTING.md)：协作约定（提需求、review、分支策略）
- [AGENTS.md](AGENTS.md)：AI 工作约定
- [docs/architecture.md](docs/architecture.md)：架构概览
- `docs/specs/`：任务规格（协作契约）
- `docs/decisions/`：架构决策记录（ADR）

## 目录结构

```
docs/         架构、任务规格、决策记录
src/core/     框架核心：图引擎、调度、依赖解析
src/algorithms/ 算法节点实现
src/api/      对外调用接口
tests/        测试
examples/     组装算法子图的示例
config/       示例配置
scripts/      开发/校验脚本
.ai/          AI 中间产物（不进 Git）
```
