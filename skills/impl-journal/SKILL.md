---
name: impl-journal
description: >
  Keep one implementation journal per run — decisions the plan did not make, time each dispatch
  took, findings, and what shipped. Shared by the `code` skill and a `task-graph` apply. Use for
  "journal this run", "start the implementation journal", "record the decisions we made", "how long
  did each task take". Not for generic notes (note-write), searching notes (note-search), review or
  QA findings format (defect-report), or design docs (design-write).
allowed-tools: Read, Write, Bash(date *)
---

An implementation journal is one file per run, written by one writer. It holds the durable record
of decisions the plan did not make, of the time each dispatch took, and of what shipped. The plan
and the design say what is supposed to happen; the journal says what happened when execution met
something the plan left open, in order, with the evidence that it did.

## When a run journals

- A `code` run journals when it has more than two tasks or more than one project.
- A `task-graph` apply journals on every apply, however small.

## Where it lives

| Run | Path | Lifecycle |
|---|---|---|
| `code` run | `.notes/code/{YYYY}-{MM}-{DD}[-{TICKET}]-{slug}/{stem}-journal.md` | Never committed. Archived by the one `mv` that moves the run directory, so the stem travels with it. |
| `task-graph` apply | `<change dir>/journal.md` | Committed with the change and travels through `openspec archive`. |

Both use the note frontmatter from the `note-write` skill: `tags`, `projects`, `created`,
`updated`, `related`, `description`. `related:` entries are sibling-relative, so moving or
archiving the directory keeps them valid.

## One writer

The journal belongs to the run's orchestrator — the main thread that dispatches the work — and to
nobody else.

- A subagent reports a decision in its result and never edits the file; the orchestrator
  transcribes it.
- Review and QA agents report findings in chat; the orchestrator transcribes those too.

One writer per file keeps the numbering and the state columns coherent while subagents run in
parallel.

## What goes in

An entry is a decision execution forced, one of:

- a library or interface choice the design left open;
- a deviation from the design;
- a discovery that changes how a task or node executes.

Nothing else: no narration, no diffs, no restatement of the plan. `design.md` (or the design note)
holds the decisions made before execution; the journal holds the ones execution forced. A gate
verdict is not an entry — its durable record is the marker or summary on the task line — though a
decision that rests on a verdict states the finding itself, never a path to it.

## Execution log

Every run journals time: each dispatch gets one row in `## Execution log` with its id, agent,
start and end timestamps, and minutes spent. A `task-graph` apply logs every node dispatch; a
`code` run logs every task owner, gate and fix round, plus its own plan and close.

- `Node` holds the node id under a `task-graph` apply, and the task id (`T1`) or a phase label
  (`plan`, `review`, `qa`, `fix`, `commit`) under a `code` run.
- Timestamps are the literal output of `date '+%Y-%m-%d %H:%M:%S %Z (%z)'`, run and printed when
  the dispatch starts and again when its report arrives. Never reconstruct one afterwards — not
  from file mtimes, not from memory: a timestamp not captured at the time reads `not captured`.
- Minutes are end minus start, in whole minutes, rounded to the nearest; under half a minute is
  `0`. A row with a `not captured` cell has `—` minutes.
- A fix-round resume is a new dispatch: its own row, same id. Parallel dispatches each keep their
  own row.
- When every task or node is done, append a `Total` row and print `total: <minutes>`. Its
  `Minutes` cell is the sum of every dispatch's minutes; its timestamp cells hold the earliest start
  and the latest end. Parallel rows overlap, so the sum can exceed the wall-clock span.
- The log is not a decision: it carries no `D` id and never replaces the marker on a task line.
  Under a `code` run it shows time spent, never what shipped — that stays in `Applies`.

## Ids

- `D<n>` — a decision, in report order across the run.
- `R<round>.F<n>` — a review finding: `round` is the review round, `n` is in-round.
- `Q<n>` — a QA defect, sequential across every QA pass, in report order.

Numbering never restarts per pass. The journal is append-only: never renumber a row and never
rewrite one. A decision that supersedes an earlier one is a new `D` entry carrying
`Supersedes D<n>`. Only `State` cells, `updated:` and the header `status:` change in place.

## Write boundaries

Write the whole file with the Write tool — never patch single cells — at:

- plan set;
- each change unit closed (a task, a node, a fix round);
- the run's close, or a resume.

Read it at a resume and before the final report. Rows accrue in memory between writes; the write
replaces the file with the accumulated state.

## Skeleton

```markdown
---
tags: [code]
projects: [<project>]
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
related: [recon-<project>.md, evidence-<project>-<agent>.md]
description: <change> — implementation journal
---
# <change title>
<intent, two lines> · status: shipped | partial | blocked
## Status
| Task | Project | Owner | State | Evidence |
|---|---|---|---|---|
| T1 | <project> | <agent> | done | evidence-<project>-<agent>.md |
## Applies
| # | Change unit | Date | Source | Result | Commits |
|---|---|---|---|---|---|
| 1 | <unit> | <date> | <agent ID> / `node <id>` | shipped | `abc1234` |
## Execution log
| Node | Agent | Start | End | Minutes |
|---|---|---|---|---|
| T1 | golang-eng | 2026-11-21 09:12:04 WIB (+0700) | 2026-11-21 09:58:37 WIB (+0700) | 47 |
| Total | — | 2026-11-21 09:12:04 WIB (+0700) | 2026-11-21 09:58:37 WIB (+0700) | 47 |
## Decisions
| # | Decision | Rejected | Why | Effect | Source |
|---|---|---|---|---|---|
| D1 | <choice> | <alternative> | <why it lost> | <path or task id> | <agent ID> / `node <id>` |
## Coordination log
| When | Source | Agent | Project | Task | Brief |
|---|---|---|---|---|---|
| plan | <agent ID> / `node <id>` | <agent> | <project> | T1 | <anchor> |
## Findings ledger
| Round | ID | Tier | Location | Owner | State |
|---|---|---|---|---|---|
| 1 | R1.F1 | 🔴 bug | <path>:<line> | <agent> | fixed |
## Outcome
<what shipped, what was deferred, user follow-ups>
```

In every `Source` cell a `code` run writes the producing subagent's agent ID; a `task-graph` apply
writes `node <id>`. Under a `task-graph` apply, `related:` names `tasks.md` and `design.md` and
omits evidence files (they are scratch), the `Status` and `Coordination log` sections are omitted
(`tasks.md` is the status), and the Findings ledger is omitted (gate verdicts live on the task
line). Omit any section the run has no content for — never leave an empty table.

## Rules

- One writer per file.
- `.notes/` never enters a commit and sits outside review. A change-dir `journal.md` is committed,
  sits outside `apply.tracks`, and is excluded from review like `evidence/`.
- A PR or MR body composes from `Applies`, `Outcome` and the findings ledger.
- The final `status:` is one of `shipped`, `partial` or `blocked`.
