# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A personal collection of Claude Code **configuration artifacts** — subagent definitions, skills, and
an MCP server config. It is not an application: there is nothing to build, lint, or test, and no
package manager. The "code" here is markdown that Claude Code itself consumes.

Artifacts are used by copying them into `~/.claude/agents/` and `~/.claude/skills/` (they are plain
copies, not symlinks, and there is no install script). `~/.claude/` may also hold agents/skills that
are not tracked here — this repo is a curated subset, not a mirror.

## Layout

- `agents/*.md` — one subagent per file. Frontmatter + system prompt.
- `skills/<name>/SKILL.md` — one skill per directory. Supporting scripts live alongside
  (e.g. `skills/telegram-notify/scripts/send_telegram.sh`).
- `commands/*.md` — one user-invoked slash command per file. Frontmatter (`description`,
  `argument-hint`, `allowed-tools`) + prompt body; `$ARGUMENTS` expands to what the user typed after
  the command name. The body is the prompt sent on `/name`, so it reads as instructions to Claude.
- `.mcp.example.json` — example MCP servers config (`context7`, `gitlab`, `goland`,
  `chrome-devtools`, `figma`, `mobile-device`); copy to a project's `.mcp.json`. Secrets are
  `${ENV_VAR}` references, never literals. `goland` is main-conversation-only — no agent carries it
  in `mcpServers:`.
- `.openspec/schemas/task-graph/` — the OpenSpec `task-graph` workflow schema (`schema.yaml`,
  `README.md`, `templates/`). It is a staging copy: OpenSpec does not discover dot-directories, so it
  is installed by copying it to `<project>/openspec/schemas/` or
  `${XDG_DATA_HOME:-~/.local/share}/openspec/schemas/`. `.openspec/examples/` holds a worked change.

## Agent frontmatter

```yaml
---
name: golang-eng              # must equal the filename stem
description: "Use this agent when ..."   # third person, trigger-oriented; this is what routes work here
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet                 # opus | sonnet | haiku | inherit
effort: medium                # low | medium | high
color: blue
skills:                       # skills the agent may invoke
  - golang-unit-test
  - note-write
  - note-search
mcpServers:                   # names MUST exist in the active .mcp.json (see .mcp.example.json)
  - chrome-devtools
---
```

Two costs per agent: `description` loads into every session, the body on each invocation. Body
convention: a role paragraph, then phased workflow sections — no standalone "When invoked" list,
which belongs inside the workflow. Each rule is stated once; restatements are cut. Follow the shape
of an existing agent when adding a new one. Quote `description` — an unquoted value containing `: `
is invalid YAML.

## Skill frontmatter

```yaml
---
name: code
description: >                # what it does + explicit "use when" examples + explicit "not for" cases
  ...
allowed-tools: Read, Grep, Glob, Bash, Task, ...   # optional; may be scoped, e.g. Bash(curl *) Bash(jq *)
effort: medium                # optional
---
```

Descriptions carry the routing burden — they are how Claude decides to fire the skill — and every
skill's description is advertised in every session, so keep them short. Write them
with concrete trigger phrases and, where a sibling skill overlaps, an explicit exclusion (see
`note-write` vs `note-search`, which disambiguate each other in their own descriptions). The same
applies to command `description` frontmatter — `analyze` and `investigate` exclude each other and
`code`.

## Cross-cutting contracts

These span multiple files; changing one means changing the others.

**Notes.** `note-write` and `note-search` define a shared note format that the `analyze` and
`investigate` commands and the `code` skill all depend on: files at `.notes/` (or wherever
`CLAUDE.md` says), named
`{YYYY}-{MM}-{DD}[-{TICKET}]-descriptive-slug.md`, with frontmatter `tags`, `projects`, `created`,
`updated`, `related`, `description`. `note-search` greps those exact fields — if the frontmatter
schema changes in `note-write`, `note-search`'s grep recipes must change with it. The `rca-write`
skill owns the RCA note BODY section template (root-cause sections) on top of `note-write`'s
frontmatter/filename format; the `investigate` command invokes `rca-write` to compile the RCA note.
The `design-write` skill owns the design-doc note BODY section template (analysis sections) the same
way; the `analyze` command invokes `design-write` to compile the design-doc note. If either skill's
section template changes, the command that references those sections must change with it.

The `code` skill owns the session directory (`.notes/code/{YYYY}-{MM}-{DD}[-{TICKET}]-{slug}/`
holding the same-stem `-journal.md`, `recon-*`, `evidence-*`, `review-round-*`, `fix-round-*`,
`assets/`), archived by one `mv` to `.notes/code/archive/`; `.notes/` is gitignored — never
committed. The `impl-journal`
skill owns the implementation journal's format, ids, skeleton, execution log and write boundaries:
a `code` run with more than two tasks or more than one project writes `{stem}-journal.md` in its
session directory, and every `task-graph` apply writes `<change>/journal.md`, committed with the
change. The main thread is the single writer and times every dispatch. A journal format change
touches `impl-journal`, `code`, the schema's `apply.instruction` and README, and the example
journal together.

**Orchestrators.** The `analyze` and `investigate` commands and the `code` skill share one
architecture: plan with TaskCreate/TaskUpdate, delegate every project-level unit of work to a
subagent, compile into a note (`investigate` compiles into an RCA note whose format `rca-write`
owns; `analyze` compiles into a design-doc note whose format `design-write` owns; both still depend
on `note-write`/`note-search` for file mechanics). They deliberately do **not** hardcode an agent
roster — they route by
capability ("a service backend → the engineering agent for that language") so that adding an agent to
`agents/` makes it usable without editing any command or skill. Preserve that indirection; do not
introduce agent-name lists into commands or skills. `analyze` and `investigate` also share a code-flow
contract: when they explain how code flows, they render it with the `call-graph` skill (indented
arrow tree), never prose — so changes to the `call-graph` output format affect what those commands
emit.

**Delegation.** Briefs carry scope, not payload (paths and symbols, never pasted diffs or file
bodies); reports are capped at ~15 lines and point at evidence paths; a thin report means resuming
the same subagent with the gap, never redoing its work. The orchestrator verifies by reading and
never runs builds, tests, or browsers itself. Verification runs in three stages, the same in the
`code` skill and the `task-graph` schema's apply loop:
- **Build**: the implementing agent compiles only what it touched, tests included.
- **Verify**: that agent, resumed, runs the project's build, lint, typecheck and suite once per
  project.
- **QA and review**: QA proves behavior on the running app after verify. Review is a static read
  that may run alongside QA.

Review and QA launch as one batch; nothing goes back to a builder until every gate has reported,
then findings from both gates go back, merged per project, in one fix round. Builder agents carry
no stage doctrine of their own. Each has a `## Checks` section that runs exactly the checks its
brief or `task-graph` node (`Gate:`, `Check:`) names. `code`'s steps 4b–4h and its Briefing, Verifying and
Context discipline sections, the `task-graph` schema's `apply.instruction`, the builders'
`## Checks`, `qa-eng`'s verification and context sections, `defect-report`'s size rules, and the
commands' report contract express one premise — change them together. The schema's apply loop
carries its own copy of the briefing, report contract, fix round and checking rules, because
`/opsx:apply` loads only the schema; it never invokes `code`, and `code` refuses `task-graph`
changes. The two differ in scale and record only: `code` plans with tasks and journals in
`.notes/code/`; apply follows `tasks.md`, records gate verdicts in it and journals in
`<change>/journal.md`. Both journal through `impl-journal`.

**Edits.** Builder agents (`js-eng`, `react-eng`, `vue-eng`, `golang-eng`, `docker-eng`, `db-admin`,
`qa-eng`, `api-documenter`) each carry the edit rule in their own prompt, because a subagent loads
only its own file: targeted changes through the Edit tool; `sed -i`/`awk` only for a uniform
mechanical change across many files, followed by `git diff --stat`; never a Python script or heredoc
to patch files. Read-only agents (`code-reviewer`, `code-diver`, `security-auditor`,
`compliance-auditor`) stay read-only.

**Breakdown.** The `breakdown` skill orchestrates in the main thread (it must — it spawns a
read-only code-mapping subagent, and subagents cannot spawn subagents): requirements `R1…Rn` → `business-impact` skill →
code map → tickets per seam → estimate → prioritize → bodies via `ticket-description` → tracker via
`glab`/`gh`. `business-impact` owns the framing block and the per-requirement value tags
(`Core` / `Supporting` / `Speculative`); `breakdown/references/prioritization.md` maps those tags to
its Value score — renaming a tag means changing both.

**Design shots.** The `design-shot` skill renders Claude Design canvas boards (`project/*.dc.html`,
indexed by `project/canvas.json`) locally with the canvas's own `artifact-type/dc-runtime.js` and
screenshots them via `scripts/shot.mjs` (puppeteer-core in `~/.cache/design-shot`, checked by
`scripts/check.sh`). `ticket-description` owns the ticket's **Design** section table
(`# | Screen · state | Preview | Direction | AC`); design-shot's **Hand off** section emits draft rows
in that shape (first three cells + Source line) — change the columns in both together. GitLab image upload
(`scripts/gitlab-upload.sh`) happens only inside their confirmed tracker writes. If the Design
artifact format changes (runtime path, `canvas.json` keys, `<dc-import>` prop passing), `shot.mjs`
changes with it.

**Findings.** The `defect-report` skill owns the severity-tagged finding-report format (tier table,
finding-line shape, totals line, rules) shared by the `code-reviewer` and `qa-eng` agents; both
invoke it instead of restating the format. Its tier table also carries `🧪 verify` — a claim that
needs a command run to confirm, written with that command. It is not a severity, and the reviewer
never fixes it. `code` and the `task-graph` apply loop route it to the owning builder's fix round;
the review stays a static read.
If the format changes there, both agents' reports change with it.

**Task-graph.** The `.openspec/schemas/task-graph/` schema and the `task-graph` skill share one
`tasks.md` grammar: the `<!-- openspec-graph: 2 -->` marker (v1 read-only), `### <id>. <title> —
<agent>` nodes, and `Depends on:` / `Owns:` / `Resource:` / `Gate:` / `Evidence:` lines. The `Gate:`
values are `build | verify | qa | review | human | none`, default `build`. The stage order is build,
then verify (with `qa`), then review. `qa` and `review` both depend only on `verify` and run
concurrently. The ready set is conflict-only, with no numeric cap. The skill only renders the board,
and the schema README owns the grammar. The schema's `apply` loop relies on `code-reviewer` being a
static read and on `defect-report`'s `🧪 verify` tier. A grammar or stage-model change touches
`schema.yaml` (artifacts and `apply.instruction`), its `README.md` and templates, the `task-graph`
skill, `code` (step 4), the builders' `## Checks`, `code-reviewer`, `defect-report` and this file.
`schema.yaml` takes only the keys OpenSpec's loader accepts; unknown keys are silently stripped.

`design.md` leads with a required Surfaces section (`Project | Surface | Kind | Entry point | Change
| Proves`, or `none — <reason>`), which `code-reviewer` checks in its review order (step 2) and the
`code` and apply build briefs carry as a review standard. Its columns live in `schema.yaml`'s design
instruction, the README's Design artifact section and `templates/design.md`; change them together
with `code-reviewer`.

**Skill/agent references.** An agent's `skills:` entries and a skill's name must match real
directories under `skills/`; `mcpServers:` entries must match keys in the project's `.mcp.json`
(`.mcp.example.json` is the template). Renaming a skill
or server means grepping the whole repo for the old name.

## Commits

Conventional Commits, scoped by area: `feat(agents):`, `refactor(agents):`, `feat(skills):`, `docs:`.
