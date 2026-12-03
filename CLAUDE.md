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
- `settings.example.json` — Bash gates as `permissions.deny` rules (`glab` CI/CD variables, docker
  context/host switches, `psql` incl. inside containers, `ssh`/`scp`/`sftp`/`rsync -e`); merged into
  `~/.claude/settings.json`. Rationale table lives in the README's Permissions section — change
  both together. Mirrors the shell bans in the sibling `my-opencode` repo.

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
`spec-write` vs `code`, which disambiguate each other in their own descriptions). The same applies to
command `description` frontmatter — `analyze` and `investigate` exclude each other and `code`.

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

A `code` run with more than two tasks or more than one project also journals: the `code` skill owns
the session directory (`.notes/code/{YYYY}-{MM}-{DD}[-{TICKET}]-{slug}/` holding the same-stem
`-journal.md`, `recon-*`, `evidence-*`, `review-round-*`, `assets/`) and the journal skeleton; the
main thread is the journal's single writer. Archived by one `mv` to `.notes/code/archive/`.
`.notes/` is gitignored — never committed.

**Specs.** The `spec-write` skill (driven explicitly by the `/spec` command, auto-fired by its own
description) writes single-file specs at `specs/{slug}.md` (live); the `spec-archive` skill moves
shipped or abandoned ones to `specs/archives/{YYYY-MM-DD}-{slug}.md`. Each spec carries frontmatter
`status` (`draft` | `in-progress` | `shipped` | `abandoned`), `created`, `updated`, `tags`,
`projects`, `ticket`, `related`, `description` — `tags`/`projects`/`created`/`updated`/`related`/
`description` match the note schema deliberately. `spec-write`'s **Search** job greps these exact
fields and awk-extracts the frontmatter block only, so look-back never reads a spec body. `spec-archive`
finalizes only `status` and `updated` — the rest of the schema must stay intact so Search still
routes. If the spec frontmatter schema changes, those grep recipes and the template's frontmatter block
must change with it.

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
never runs builds, tests, or browsers itself. Verification splits along the builder/QA line: the
implementing agent owns all build and test-script execution (narrow self-check, then the full suite
once per project); the QA agent owns only behavioral verification on the running app and runs once,
last, after the review loop closes. `code`'s Briefing/Verifying/Context discipline sections,
`qa-eng`'s verification and context sections, `defect-report`'s size rules, and the commands' report
contract express one premise — change them together.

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
invoke it instead of restating the format. If the format changes there, both agents' reports
change with it.

**Skill/agent references.** An agent's `skills:` entries and a skill's name must match real
directories under `skills/`; `mcpServers:` entries must match keys in the project's `.mcp.json`
(`.mcp.example.json` is the template). Renaming a skill
or server means grepping the whole repo for the old name.

## Commits

Conventional Commits, scoped by area: `feat(agents):`, `refactor(agents):`, `feat(skills):`, `docs:`.
