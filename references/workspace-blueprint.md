# Workspace Blueprint

Use this reference when creating a new web-novel studio workspace or adapting the workflow to another person's files.

## Minimal Structure

```text
<studio_root>/
  AGENTS.md
  00_总控看板.md
  01_发布日历.md
  02_数据复盘.md
  03_任务队列.md
  04_收入与GPT成本.md
  05_线程交接记录.md
  06_岗位指令模板.md
  归档/YYYY-MM/
  <book_name>/
    AGENTS.md
    00_项目状态.md
    01_章节状态表.md
    02_发布记录.md
    03_质检记录.md
    04_数据抢救记录.md
    正文/
    归档/YYYY-MM/
```

## Root AGENTS.md Must Define

- Files are the source of truth.
- Startup reading order.
- Role responsibilities.
- Allowed chapter/task/status labels.
- Published and scheduled chapters are frozen by default.
- Manager is the entry point for new user tasks.
- Role-to-role transfer is allowed only when the task is verifiable from files.
- Active files stay short; old history goes to monthly archives.
- Thread rollover process and context health report format.
- Revenue and GPT cost policy.

## Dashboard Must Track

In `00_总控看板.md`, keep:

- Current date.
- Studio goal.
- Active books with local progress, platform snapshot, current state, and next action.
- Role threads with title, ID, status, inputs, and outputs.
- Automation/reminder list when used.
- Command-chain and archive rules.
- Today's current tasks and decision posture.

## Task Queue Must Track

In `03_任务队列.md`, keep:

- Allowed task status labels.
- Current tasks with ID, priority, book, task, owner, status, and next step.
- 5-8 recent completed summaries.
- Archive index.

Use stable task IDs. Prefer prefixes such as:

- `BOOK-###` for chapter writing.
- `BOOK-###-QC` for QC.
- `BOOK-###-PUBLISH` for publishing.
- `OPS-DATA-YYYYMMDD` for data sync.
- `STUDIO-###` for workflow/setup tasks.

## Book Project Status Must Track

In each book's `00_项目状态.md`, keep:

- Platform and current title.
- Local draft progress.
- Platform published/scheduled boundary.
- Current strategy.
- Hard constraints and forbidden changes.
- Next 1-3 actions.

In `01_章节状态表.md`, keep local chapter status and platform status separate.
