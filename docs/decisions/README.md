# 架构决策记录（ADR）

本目录存放架构决策记录（Architecture Decision Records）。

重大技术选型（如核心框架、图引擎实现、依赖解析方式等）应先在此记录，经人确认后再实施。

## 决策清单

| ID | 标题 | 状态 |
| --- | --- | --- |
| [ADR-001](ADR-001-data-centric-graph.md) | 以 Data 为核心的图编排架构 | 提议 |
| [ADR-002](ADR-002-data-inheritance-dict-extension.md) | Data 的多级继承与字典式扩展参数 | 提议 |
| [ADR-003](ADR-003-sequential-execution.md) | 算法图顺序执行，不引入图级并发调度 | 已废弃（被 ADR-007 取代） |
| [ADR-004](ADR-004-subgraph-vs-utility.md) | 算法图与工具类的职责边界 | 提议 |
| [ADR-005](ADR-005-data-contract-and-lineage.md) | Data 三层结构、数据契约与血缘追溯 | 提议 |
| [ADR-006](ADR-006-trainable-graph-bypass.md) | 可训练算法图——绕行策略与双层训练 | 提议 |
| [ADR-007](ADR-007-parallel-loop-checkpoint.md) | 并行、循环与检查点执行模型（DataGraph 为历史名称；归属由 ADR-008 修订） | 提议 |
| [ADR-008](ADR-008-static-algorithm-graph-runtime.md) | 静态算法图、运行态持有 Data 与注解式输入输出 | 提议 |

> 状态取值：`提议` / `已接受` / `已废弃`。ADR-007 为提议，待项目负责人确认；ADR-003 已被 ADR-007 取代并标记废弃。

## 与四层框架的关系

ADR 记录**架构级**决策，不作为 REQ/DSG/TSK 的替代。当 ADR 被接受后，相关实现需求仍按 `REQ → DSG → TSK` 逐层派生；ADR 作为设计与实现时的**约束来源**被引用。

## 模板

新建 ADR 时参照以下结构：

```markdown
# ADR-NNN：决策名称

- **状态**：提议 / 已接受 / 已废弃
- **日期**：YYYY-MM-DD
- **决策者**：
- **关联文档**：

## 背景
面临的上下文与约束。

## 决策
选择什么方案。

## 后果
**好处**：……
**代价**：……

## 替代方案
未采纳的方案及原因。
```

命名约定：`ADR-NNN-简短英文标识.md`，NNN 三位数字顺序递增。
