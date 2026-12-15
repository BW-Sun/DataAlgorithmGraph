# Python Clean Code 准则（AI 开发强制遵守）

本准则适用于本仓库所有 Python 代码（`src/`、`tests/`、`scripts/`、`examples/`），对 **AI 和人的代码产出具有强制约束力**。它是 `DEVELOPMENT_STANDARDS.md` 中「编码规范」的细化，AI 在 P2 代码开发阶段必须逐条遵守，并在任务报告的约束核对中声明。

> 原则：代码首先是写给人读的，其次才是让机器执行。AI 生成的代码必须以「可被人类轻松 review 和维护」为标准。

---

## 1. 命名

- 变量、函数、模块用 `snake_case`；类名用 `PascalCase`；常量用 `UPPER_SNAKE_CASE`。
- 名字要表达意图，禁止 `a` / `tmp` / `data1` / `foo` 等无意义命名（循环下标 `i` / `j` 除外）。
- 布尔值/谓词函数用 `is_` / `has_` / `can_` / `should_` 开头。
- 集合用复数，单个元素用单数（如 `nodes` / `node`）。
- 禁止用拼音缩写或难以理解的简写，除非是领域通用术语。

```python
# 不好
def calc(d, t): ...

# 好
def calculate_execution_time(graph: Graph) -> float: ...
```

---

## 2. 函数设计

- 一个函数只做一件事（单一职责）；函数名应能概括其全部行为。
- 函数尽量短小；超过 ~40 行应考虑拆分。
- 参数数量控制在 3~4 个以内；过多参数应改用数据类或配置对象。
- 避免布尔标志参数（`flag=True`）控制不同行为——拆成两个函数。
- 无副作用的纯函数优先；函数是否修改入参必须在文档字符串中写明。
- 早返回（early return）减少嵌套，避免深层 `if` 金字塔。

```python
# 不好：布尔标志改变行为
def get_node(graph, name, raise_if_missing=True): ...

# 好：拆分为两个明确函数
def get_node(graph, name) -> Node | None: ...
def require_node(graph, name) -> Node: ...
```

---

## 3. 类型注解

- 所有公开函数（模块级 API、类公开方法）**必须**有参数和返回值类型注解。
- 内部辅助函数鼓励添加类型注解。
- 复杂结构用 `typing` 的 `TypeAlias` / `TypedDict` / `dataclass` 表达，避免裸 `dict` / `Any` 泛滥。
- 可选返回用 `T | None`（Python 3.10+）或 `Optional[T]`。

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class NodeSpec:
    name: str
    inputs: tuple[str, ...]
    outputs: tuple[str, ...]

def build_subgraph(specs: tuple[NodeSpec, ...]) -> Subgraph: ...
```

---

## 4. 注释与文档字符串

- 公开模块、类、函数必须有 docstring，说明**用途、参数、返回值、副作用/异常**。
- docstring 说「为什么」和「契约」，不逐行复述代码「做了什么」。
- 行内注释仅用于解释非显而易见的意图或算法；不再使用的代码直接删除，不注释保留。
- 禁止无意义注释（`# 循环` / `# 到这里`）。
- 禁止提交 `TODO` / `FIXME` / `XXX` 而不带任务号；若必须留，写成 `# TODO(TSK-003): ...`。

---

## 5. 错误处理

- 禁止裸 `except:` 或 `except Exception:` 吞噬所有异常；只捕获能处理的异常类型。
- 异常信息要具体、可诊断，包含上下文（如节点名、输入值摘要）。
- 用自定义异常表达领域错误，不滥用 `ValueError` / `RuntimeError` 传递领域语义。
- 不要返回 `None` 表示错误又让调用方静默失败；明确抛异常或返回明确的结果类型。
- `finally` 用于资源清理；优先用 `with` 上下文管理器。

```python
# 不好
try:
    execute(node)
except Exception:
    return None

# 好
try:
    execute(node)
except NodeExecutionError as exc:
    raise SubgraphExecutionFailed(f"节点 {node.name} 执行失败") from exc
```

---

## 6. 代码结构与模块

- 模块职责单一，避免「大而全」的工具文件（`utils.py` 堆满无关函数）。
- 导入顺序：标准库 → 第三方库 → 本项目，组间空行；禁止通配符导入 `from x import *`。
- 常量集中定义，禁止魔法数字/魔法字符串散落各处。
- 类优先组合而非继承；继承层次保持在 2 层以内。
- 依赖方向清晰：`core` 不依赖 `algorithms` / `api`（参照 `docs/architecture/README.md`）。

---

## 7. 测试相关

- 每个公开行为都要有对应 UT；测试命名表达场景：`test_<行为>_<条件>_<预期>`。
- 测试遵循 AAA：Arrange（准备）→ Act（执行）→ Assert（断言）。
- 一个测试只验证一个行为，避免一个测试里堆多个 `assert`。
- 不测试私有实现细节，测试公开契约。
- 测试数据尽量自包含，不依赖外部环境/网络。

---

## 8. 工具化（如后续引入，按此配置执行）

- 格式化：Black（行宽 88）
- 导入排序：isort
- Lint：Ruff / Flake8
- 类型检查：mypy（公开 API 必须通过）
- 测试：pytest

AI 提交前应运行项目已配置的格式化/lint/类型检查/测试命令，全部通过后再产出报告；未配置的工具不作为强制项，但代码风格须与上述约定一致。

---

## 9. AI 常见反模式（禁止）

1. 生成能跑但无 docstring、无类型注解的“胶水代码”。
2. 为通过测试而写死结果（hard-code）或过度 mock。
3. 复制粘贴大段重复逻辑，而不抽取公共函数。
4. 静默吞异常、用 `print` 代替日志。
5. 引入与任务无关的“顺手重构”。
6. 生成超出任务范围的文件或依赖。
7. 使用已废弃 API 或不存在的库函数（不确定时先查证，不要编造）。
8. 提交 `.ai/` 中间产物、缓存、临时脚本到 Git。

---

## 10. 提交前自检清单（AI 必须逐项确认）

- [ ] 命名清晰、无无意义缩写
- [ ] 函数单一职责、参数合理、无布尔标志
- [ ] 公开函数有类型注解和 docstring
- [ ] 异常处理具体、有上下文、无裸 `except`
- [ ] 无魔法数字、无通配符导入、无调试代码
- [ ] 有对应 UT，测试通过
- [ ] 格式化/lint/类型检查（如已配置）通过
- [ ] 未超出任务范围、未违反架构设计
- [ ] 提交信息含 `[TSK-NNN]`

任一项未通过，不得进入 P3/P4 阶段，不得产出完成报告。
