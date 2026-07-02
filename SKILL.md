---
name: web-novel-studio-workflow
description: "Manage a reusable Chinese web-novel studio workflow for multi-role Codex teams: manager dispatch, writer drafting, quality control, publishing operations, data review, finance/GPT cost recovery, task queue hygiene, handoff/rollover, archive rules, and chapter/status gates. Use when setting up or operating a novel production workspace, creating AGENTS.md and status-file conventions, coordinating role threads, auditing source-of-truth files, or deciding publish/rescue/stop-loss actions."
---

# Web Novel Studio Workflow

## Overview

Use this skill to run a web-novel workspace like a small production studio. Treat files as the source of truth; chat is temporary coordination.

Make the workflow portable: first identify the studio root path and target book path from the user's workspace. Do not assume `F:\小说` unless the files say so.

## Startup Order

For any studio task, set:

- `studio_root`: the workspace root that contains the studio control files.
- `book_root`: the target book directory, when the task concerns one book.
- `role`: manager, writer, QC, publishing/data, or finance.

Read current files before acting:

1. `${studio_root}/AGENTS.md`
2. `${studio_root}/00_总控看板.md`
3. `${studio_root}/03_任务队列.md`
4. `${studio_root}/06_岗位指令模板.md` when dispatching or messaging role threads
5. `${book_root}/AGENTS.md` when a target book is involved
6. `${book_root}/00_项目状态.md`
7. `${book_root}/01_章节状态表.md`

When writing or revising prose, also read the book outline/rules, the nearest 2-3 chapters, and the latest QC record.

If the workspace has no control files yet, read `references/workspace-blueprint.md` and create the minimal ledger before doing production work.

## Source Of Truth

Use workspace files as the ledger. Do not rely on thread memory for durable facts.

Common root files:

- `AGENTS.md`
- `00_总控看板.md`
- `01_发布日历.md`
- `02_数据复盘.md`
- `03_任务队列.md`
- `04_收入与GPT成本.md`
- `05_线程交接记录.md`
- `06_岗位指令模板.md`

Common book files:

- `AGENTS.md`
- `00_项目状态.md`
- `01_章节状态表.md`
- `02_发布记录.md`
- `03_质检记录.md`
- `04_数据抢救记录.md`
- `正文/`
- `归档/YYYY-MM/`

If a task changes chapter status, publishing status, data judgment, cost judgment, thread handoff, or priority, update the corresponding file in the same task round.

## Command Chain

The manager thread is the user entry point and accountability owner. New user tasks should be registered by the manager in the task queue before role threads execute them.

If a user gives a new task directly to a role thread, the role thread must not execute it. Reply exactly:

```text
请通过总控线程下发任务。
```

Role threads may coordinate with each other to complete registered work: hand off context, request QC, request small revisions, or pass status. The receiver must verify the request against the task queue, chapter status table, project status, publishing record, or QC record. If it maps to registered or pending work, execute it.

Route back to the manager when the request cannot be verified, expands beyond the registered scope, or involves publication decisions, published-chapter edits, rescue/stop-loss decisions, or budget decisions.

## Role Workflow

Manager:

1. Read the dashboard and task queue.
2. Register new tasks with priority, owner, scope, and next action.
3. Dispatch using the instruction template when available.
4. Update priorities after QC, publishing, data, or budget changes.
5. Keep active files short and archive completed history.

Writer:

1. Verify the task is registered or already reflected in chapter status.
2. Read book status, outline/rules, recent chapters, and latest QC.
3. Write only the assigned new chapter or authorized revision.
4. Update `01_章节状态表.md`.
5. Notify QC when the chapter is ready.

QC:

1. Verify the target chapter and freeze/published boundary.
2. Check continuity, word count, typos, platform fit, content risk, payoff, and hook.
3. Write a position-specific issue list and a publishability verdict.
4. Update `03_质检记录.md` and chapter status.

Publishing/Data:

1. Read release calendar, book publishing record, and backend screenshots/data supplied by the user.
2. Keep local draft progress separate from platform published/scheduled progress.
3. Update release records after confirmed publication or scheduling.
4. Record daily data snapshots and next judgment.

Finance:

1. Record income, GPT cost, and refill decisions.
2. Tie spend to current revenue band and stop-loss rules.
3. Avoid large rewrites during low-revenue validation unless the manager explicitly approves.

## Status Gates

Chapter status labels must be limited to:

- `待写`
- `起稿中`
- `已写`
- `待质检`
- `需小修`
- `可发布`
- `已发布`
- `数据观察`
- `抢救中`
- `暂停`
- `止损`

Task status labels must be limited to:

- `待办`
- `进行中`
- `待确认`
- `已完成`
- `阻塞`
- `取消`

Structure-sync status labels must be limited to:

- `未同步`
- `部分同步`
- `已同步`
- `不需要同步`

Do not mark a chapter `可发布` until QC passes. Do not mark it `已发布` until platform publication or scheduling is confirmed. Already published or scheduled chapters are frozen by default unless the user explicitly authorizes revision.

Read `references/roles-and-gates.md` when defining/auditing worker roles, QC gates, publishing cadence, data-review thresholds, or GPT cost recovery.

## Archive And Rollover

Current files are not operation logs. Keep final facts, current tasks, recent summaries, and archive indexes in active files. Move old task, QC, publishing, data, and handoff records to `归档/YYYY-MM/`.

When a role thread grows long, starts missing state, or is about to enter a large new task:

1. Update responsible status files.
2. Append a handoff entry to `05_线程交接记录.md`.
3. Include current facts, unfinished tasks, next reading order, and forbidden actions.
4. Ask the manager to create or designate a successor thread.

Every completed role-thread task must end with:

```text
上下文汇报：
- 估算余量：XX%
- 风险等级：充足 / 中等 / 偏低 / 需换班
- 是否申请总控换班：是/否
- 下一次任务是否适合继续在本线程执行：是/否
```

Use `70%-100%` as sufficient, `40%-70%` as medium, `20%-40%` as low, and below `20%` as rollover-needed.
