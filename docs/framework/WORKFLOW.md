# 工作流（端到端）

本文档定义从需求到报告的完整流转，以及状态如何记录。

## 状态机

需求 / 设计 / 任务各有状态，统一取值：

```
draft → planned → in_progress → review → done
                    ↓
                 blocked（阻塞，需记录原因）
```

- `draft`：草稿，尚未确认
- `planned`：已规划，等待执行
- `in_progress`：执行中（任务必须有唯一 owner）
- `review`：已完成，待人 review
- `done`：已验收完成
- `blocked`：阻塞，事件流记录原因与解除条件

## 阶段流转

```
[L1] 编写 REQ（draft→planned）
       │
[L2] 基于 REQ 编写 DSG（draft→planned）
       │
[L3] 基于 DSG 拆分为多个 TSK（draft→planned）
       │
[L4] 对每个 TSK：
       1. 领取任务（写 events：claim，登记 owner）
       2. P1 意图理解 → 写入任务卡 intent 段
       3. P2 代码开发 → 提交 commit（信息含 TSK-NNN）
       4. P3 UT 验证回归 → 记录结果
       5. P4 alpha 测试回归 → 记录结果
       6. 产出报告 RPT-TSK-NNN
       7. 写 events：task_done，状态→review
       │
[review] 人 review → 写 events：approved / rejected
       │
     done
```

## 领取与交接规则（防冲突）

1. **领取**：执行者（人或 AI）在 `events.jsonl` 追加 `claim` 事件，写明 `tsk`、`owner`、`timestamp`。同一 TSK 只允许一个未释放的 claim。
2. **交接**：若要换人，先追加 `release` 事件，再由新执行者追加 `claim` 事件。禁止两人同时持有 claim。
3. **冲突处理**：若发现同一 TSK 有多个有效 claim，任务立即置为 `blocked`，由人裁决。
4. **分支**：每个 TSK 使用独立分支 `tsk/TSK-NNN-简述`（AI 可用 `ai/TSK-NNN-简述`），避免直接改 `master`。

## 事件流格式

`events.jsonl` 每行一条 JSON：

```json
{"ts":"2026-12-13T18:00:00+08:00","actor":"AI|human:<name>","event":"claim|release|stage|status|task_done|approved|rejected","req":"REQ-001","dsg":"DSG-001","tsk":"TSK-001","from":"planned","to":"in_progress","note":"..."}
```

字段说明：

- `ts`：ISO 8601 时间戳（含时区）
- `actor`：执行者，`AI` 或 `human:<姓名>`
- `event`：事件类型
- `req` / `dsg` / `tsk`：关联 ID（按事件粒度填写）
- `from` / `to`：状态变更前后（status 事件必填）
- `note`：说明

## 提交与事件的关系

- 代码 commit 信息中必须包含 TSK-NNN，例如：`feat(core): 实现图调度 [TSK-003]`。
- 状态变更（如 in_progress→review）必须同时体现在 commit（若涉及文件）和事件流中。
- `REGISTRY.md` 是当前状态视图，由人/AI 根据事件流更新；如有分歧，以事件流为准。
