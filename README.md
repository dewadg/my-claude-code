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

The OpenSpec `task-graph` schema installs the same way. OpenSpec can't find it inside the
`.openspec/` dot-directory, so copy it out to one project or to every project:

```bash
cp -R .openspec/schemas/task-graph <project>/openspec/schemas/task-graph
cp -R .openspec/schemas/task-graph "${XDG_DATA_HOME:-$HOME/.local/share}/openspec/schemas/task-graph"
```

See [`.openspec/schemas/task-graph/README.md`](.openspec/schemas/task-graph/README.md) for setup
(`schema: task-graph`, evidence `.gitignore` patterns, archive guidance).

`.mcp.example.json` is a sample project-scoped MCP config; copy it into a project as `.mcp.json`
(or merge into `~/.claude.json`) and export the env vars it references: `CONTEXT7_API_KEY`,
`GITLAB_PAT`, `FIGMA_API_KEY`.

## Agents

Subagents Claude delegates to. Each file is frontmatter (name, description, tools, model, allowed
skills, MCP servers) plus a system prompt.

| Agent | Use for |
|---|---|
| `api-documenter` | API docs, OpenAPI specs, doc portals, generated code examples |
| `architect-reviewer` | System design decisions, architectural patterns, technology choices |
| `code-reviewer` | Code quality, security vulnerabilities, best practices |
| `code-diver` | Read-only codebase exploration — trace call flow (call-graph tree), locate symbols (file:line table); spawned by the `analyze` and `investigate` commands for code reading, escalates to a specialist on a stack-semantic gap |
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

User-invoked slash commands. Run as `/analyze` or `/investigate`.

| Command | Use for | Not for |
|---|---|---|
| `analyze` | Scoping a feature or change across projects before building it | Diagnosing a bug (`/investigate`); writing the code (`/code`) |
| `investigate` | Finding the root cause of something broken | Scoping a new feature (`/analyze`); writing the fix (`/code`) |

Both delegate code reading to `code-diver` and, when explaining code flow, render it with the
`call-graph` skill (indented arrow tree, one node per call hop) rather than prose.

## Skills

### Orchestrators

`analyze` and `investigate` (commands, above) and `code` (skill, below) share one shape: plan the
work as tasks, delegate every project-level unit to a subagent, compile the result into a note. They
route to agents by capability rather than by name, so adding an agent to `agents/` makes it usable
without touching the command or skill. For code reading and tracing they spawn `code-diver` by
default, escalating to a language specialist only when `code-diver` flags a stack-semantic gap (`→ needs <specialist>`) — `smart-skip` sends semantic-flavored requests straight
to the specialist, `pass-tree` hands `code-diver`'s output to it so the specialist does only the
semantic step.

### Code reading

| Skill | Use for |
|---|---|
| `call-graph` | Render how code flows as an indented call-graph tree — one node per call hop with `file:line`. Fires on explicit invoke or "explain how X works" |
| `task-graph` | Draw an OpenSpec `task-graph` plan (`tasks.md`) as the standard ASCII layer board — node state, owner, gates, ready set, critical path. Read-only |

| Skill | Use for | Not for |
|---|---|---|
| `code` | Writing or changing code across one or more repos | Diagnosing an unexplained bug (`/investigate`); scoping (`/analyze`); applying an OpenSpec `task-graph` change (`/opsx:apply` runs the schema's own loop) |

### Notes

| Skill | Use for |
|---|---|
| `note-write` | Persist knowledge as a dated, tagged markdown note |
| `note-search` | Retrieve past notes by project, topic, ticket, or date |
| `impl-journal` | One implementation journal per run — decisions, status, findings, outcome, execution times; shared by the `code` skill and a `task-graph` apply |

Notes live in `.notes/` (or wherever the project's `CLAUDE.md` says), named
`{YYYY}-{MM}-{DD}[-{TICKET}]-slug.md`, with `tags` / `projects` / `created` / `updated` / `related` /
`description` frontmatter. The orchestrator skills read and write this format, so `note-write` and
`note-search` must stay in sync. The `impl-journal` skill owns the implementation journal's format
and rules for both the `code` skill and a `task-graph` apply.

### API & testing

| Skill | Use for |
|---|---|
| `golang-unit-test` | Go table-driven tests with before/after hooks |
| `golang-project-structure` | Scaffold, extend, audit, or migrate a Go service onto the fx + cobra + caarlos0/env + goose + OTel + slog layout; ships a runnable scaffold and `scripts/audit.sh` |
| `hurl-write` | Author `.hurl` HTTP test scenario files — chained requests, captures, asserts, variables/secrets |
| `hurl-run` | Execute `.hurl` files or one-off stdin requests with hurl; exit-code verdict, debug + report flags |
| `test-scenario` | Given/When/Then test scenarios as a markdown table — happy, alternate, edge, error paths |
| `defect-report` | Shared severity-tagged findings format (tier table, finding line, totals, `🧪 verify` for claims needing a command run) — `code-reviewer` and `qa-eng` both emit through it |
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

## License

MIT — see [LICENSE](LICENSE).
