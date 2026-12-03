# my-claude-code

My collection of Claude Code subagents, skills, commands, and MCP server config.

Nothing here is an application — it's markdown that Claude Code itself consumes. Copy what you want
into `~/.claude/`.

## Install

```bash
cp agents/*.md ~/.claude/agents/
cp -R skills/* ~/.claude/skills/
cp commands/*.md ~/.claude/commands/
```

`.mcp.example.json` is a sample project-scoped MCP config; copy it into a project as `.mcp.json`
(or merge into `~/.claude.json`) and export the env vars it references: `CONTEXT7_API_KEY`,
`GITLAB_PAT`, `FIGMA_API_KEY`.

`settings.example.json` carries the Bash gates; merge its `permissions.deny` list into
`~/.claude/settings.json` (see [Permissions](#permissions)).

## Agents

Subagents Claude delegates to. Each file is frontmatter (name, description, tools, model, allowed
skills, MCP servers) plus a system prompt.

| Agent | Use for |
|---|---|
| `api-documenter` | API docs, OpenAPI specs, doc portals, generated code examples |
| `architect-reviewer` | System design decisions, architectural patterns, technology choices |
| `code-reviewer` | Code quality, security vulnerabilities, best practices |
| `code-diver` | Read-only codebase exploration — trace call flow (call-graph tree), locate symbols (file:line table); spawned by `analyze`/`investigate`/`spec` for code reading, escalates to a specialist on a stack-semantic gap |
| `compliance-auditor` | GDPR / CCPA obligations, data practices, privacy gaps |
| `db-admin` | Query performance, HA architecture, disaster recovery |
| `docker-eng` | Designing, building, running, optimizing containers |
| `golang-eng` | Go services, concurrency, cloud-native systems |
| `js-eng` | Modern JavaScript — browser, Node.js, Bun, full-stack |
| `qa-eng` | Versatile QA — BE endpoints via hurl (hurl-write / hurl-run), FE/UI via chrome-devtools MCP, plus test strategy, automation, quality metrics |
| `react-eng` | React 18+ performance, state management, component architecture |
| `security-auditor` | Security audits, vulnerability analysis, compliance gaps |
| `vue-eng` | Vue 3 Composition API, reactivity, Nuxt 3 |

These agents are from [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) and modified for my personal use.

## Commands

User-invoked slash commands. Run as `/analyze`, `/investigate`, `/spec`.

| Command | Use for | Not for |
|---|---|---|
| `analyze` | Scoping a feature or change across projects before building it | Diagnosing a bug (`/investigate`); writing the code (`/code`) |
| `investigate` | Finding the root cause of something broken | Scoping a new feature (`/analyze`); writing the fix (`/code`) |
| `spec` | Spec out a change end-to-end into a build-ready `specs/{slug}.md` — orchestrates research + decisions, delegates the file format to the `spec-write` skill | Implementing decided work (`/code`); open-ended impact analysis (`/analyze`) |

All three delegate code reading to `code-diver` and, when explaining code flow, render it with the
`call-graph` skill (indented arrow tree, one node per call hop) rather than prose.

## Skills

### Planning

| Skill | Use for | Not for |
|---|---|---|
| `spec-write` | The spec file FORMAT — frontmatter schema, section template, lean principles, search recipes; auto-fires on spec-writing intent, also driven by the `/spec` command | Implementing decided work (`/code`); diagnosing a bug (`/investigate`); archiving a done spec (`spec-archive`) |
| `spec-archive` | Move a shipped or abandoned spec to `specs/archives/` after finalizing its status — triggered by "archive the spec", "/spec archive", or any shelving intent | Writing/formatting a spec (`spec-write`); implementing the todo (`/code`) |

### Orchestrators

`analyze` and `investigate` (commands, above) and `code` (skill, below) share one shape: plan the
work as tasks, delegate every project-level unit to a subagent, compile the result into a note. They
route to agents by capability rather than by name, so adding an agent to `agents/` makes it usable
without touching the command or skill. `spec` (command, above) shares the same delegation shape but
compiles into a spec file via the `spec-write` skill rather than a note. For code reading and tracing
they spawn `code-diver` by default, escalating to a language specialist only when `code-diver` flags a
stack-semantic gap (`→ needs <specialist>`) — `smart-skip` sends semantic-flavored requests straight
to the specialist, `pass-tree` hands `code-diver`'s output to it so the specialist does only the
semantic step.

### Code reading

| Skill | Use for |
|---|---|
| `call-graph` | Render how code flows as an indented call-graph tree — one node per call hop with `file:line`. Fires on explicit invoke or "explain how X works" |

| Skill | Use for | Not for |
|---|---|---|
| `code` | Writing or changing code across one or more repos | Diagnosing an unexplained bug (`/investigate`); scoping (`/analyze`) |

### Notes

| Skill | Use for |
|---|---|
| `note-write` | Persist knowledge as a dated, tagged markdown note |
| `note-search` | Retrieve past notes by project, topic, ticket, or date |

Notes live in `.notes/` (or wherever the project's `CLAUDE.md` says), named
`{YYYY}-{MM}-{DD}[-{TICKET}]-slug.md`, with `tags` / `projects` / `created` / `updated` / `related` /
`description` frontmatter. The orchestrator skills read and write this format, so the two note skills
must stay in sync.

### API & testing

| Skill | Use for |
|---|---|
| `golang-unit-test` | Go table-driven tests with before/after hooks |
| `golang-project-structure` | Scaffold, extend, audit, or migrate a Go service onto the fx + cobra + caarlos0/env + goose + OTel + slog layout; ships a runnable scaffold and `scripts/audit.sh` |
| `hurl-write` | Author `.hurl` HTTP test scenario files — chained requests, captures, asserts, variables/secrets |
| `hurl-run` | Execute `.hurl` files or one-off stdin requests with hurl; exit-code verdict, debug + report flags |
| `test-scenario` | Given/When/Then test scenarios as a markdown table — happy, alternate, edge, error paths |
| `defect-report` | Shared severity-tagged findings format (tier table, finding line, totals) — `code-reviewer` and `qa-eng` both emit through it |
| `hoppscotch-import` | Generate a Hoppscotch collection JSON from an OpenAPI spec, route code, Postman, HAR, or plain list |

### Writing

| Skill | Use for |
|---|---|
| `ticket-description` | Ticket/issue description bodies in a fixed section structure, any tracker |
| `pr-description` | PR/MR description bodies from the branch diff, emoji-sectioned template |

Both produce description text only — they never create the ticket or open the PR.

### Release & ops

| Skill | Use for |
|---|---|
| `glab-release` | Cut a GitLab release: pick prev tag, build a conventional-commit changelog, tag |
| `gitlab-security-scan` | Add Free-tier security scans to GitLab CI: per-package Semgrep SAST, osv-scanner dependency scan, JUnit scan report in the Tests tab, Renovate MRs |
| `telegram-notify` | Ping me on Telegram when a long-running job or watch condition resolves |

## MCP servers

`.mcp.example.json` wires up:

- **context7** — up-to-date library/framework docs
- **gitlab** — issues, merge requests, pipelines
- **goland** — IDE integration (local, `127.0.0.1:64422`); main conversation only, not wired into agents
- **chrome-devtools** — browser driving for UI testing
- **figma** — Figma design metadata (figma-context-mcp) for design-vs-implementation checks

Agents opt into servers via their `mcpServers:` frontmatter, so a server name here must match the key
in `.mcp.json` (copied from `.mcp.example.json`).

## Permissions

`settings.example.json` denies the shell commands that reach outside the workstation. Put the list in
user settings: a deny at any settings level beats an allow at every other level, so no project can
re-allow these.

| Denied | Why |
|---|---|
| `glab variable *`, `glab var *`, `glab api *variables*` | CI/CD variables carry secrets; the alias and the raw API path reach them too |
| `docker context use/rm/create *`, `docker --context *`, `docker -H *`, `DOCKER_HOST=*` | a context, host flag, or env var points the client at another daemon |
| `psql *`, `docker exec/run/compose * psql*` | no direct database sessions, including one opened inside a container |
| `ssh *`, `scp *`, `sftp *`, `rsync -e *`, `rsync *--rsh*` | no remote shells or shell-backed file transfer |

Claude Code checks each subcommand of a compound command (`&&`, `;`, `|`, subshells, `$(...)`)
against deny rules. A rule ending in ` *` also matches the bare command, so `psql` alone hits
`Bash(psql *)`. A deny rule matches past any leading env assignment, so `PGPASSWORD=x psql` is
still blocked — which also means `Bash(DOCKER_HOST=*)` is best effort: the docs do not say whether a
pattern on the assignment itself matches. The gates are guard rails, not a security boundary: a
shell started inside a container (`docker run -it postgres`) or the same program reached another way
is opaque to the matcher.

## License

MIT — see [LICENSE](LICENSE).
