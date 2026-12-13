# 进度记录机制（单一事实源）

为防止多人/多 AI 协作时的冲突与混乱，所有需求进度通过**记录**维护，遵循以下原则：

1. **事件流为准**：`events.jsonl` 是 append-only 事件流，任何状态变更都先追加一条事件。
2. **视图可读**：`REGISTRY.md` 是人可读的当前状态总览，由事件流派生。
3. **先事件后状态**：任何状态改动，先写事件，再更新 REGISTRY；如有分歧，以事件流为准。
4. **唯一 owner**：同一 TSK 同一时刻只能有一个执行者，通过 `claim` / `release` 事件管理。
5. **不删改历史**：事件只追加；纠错通过追加"修正"事件完成，不修改旧行。

## 文件

- `events.jsonl`：事件流（机器可读，权威）
- `REGISTRY.md`：状态总览（人可读，派生视图）

## 事件类型

| 事件 | 含义 |
| --- | --- |
| `create` | 创建 REQ/DSG/TSK |
| `claim` | 领取任务（登记 owner） |
| `release` | 释放任务 |
| `stage` | 阶段推进（P1~P4） |
| `status` | 状态变更（from→to） |
| `task_done` | 任务完成，产出报告 |
| `approved` | review 通过 |
| `rejected` | review 拒绝，退回 |
| `correct` | 修正先前记录（附原因） |

事件格式见 `docs/framework/WORKFLOW.md`。
