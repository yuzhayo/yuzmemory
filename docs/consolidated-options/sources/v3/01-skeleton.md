# YuzMemory - Skeleton

Status: LOCKED together with `00-goal.md`. Only the commander changes this file. Expansion must not contradict it.

Goal (from `00-goal.md`): agents learn across sessions through a shared local memory that the commander controls.

## Why this order (worked backward from the goal)

To learn, agents need skills and an Inbox (S4). To review those, the commander needs a dashboard (S3). To have anything to review, agents must save and recall (S2). To save anything safely, there must be a database that starts, stops, backs up and restores (S1). Tidy and packaging come last (S5).

## The ladder

| Step | Name | What exists when it passes | Commander demo (about 5 min) | Depends on |
|---|---|---|---|---|
| S1 | Foundation | Project, local database, start and stop, backup and restore, test harness | Start and see health; stop and start, data still there; backup then restore into a scratch copy; start with the network off | - |
| S2 | Remember | Agents with tokens, projects, save / recall / search / update, hot context, handoff, MCP server, `yuzmemory` command | Agent A saves a fact, a decision, an event. Agent B (other token) finds them with source. An update keeps the old version. Cross-project is refused. A secret is rejected | S1 |
| S3 | Command | Owner dashboard: Memory, Agents and Projects, Health | Log in, search, edit, delete (gone from search), create and revoke an agent, press Backup now | S2 |
| S4 | Learn | Skills with outcomes, Inbox, duplicate flags, playbook, OpenCode plugin, Inbox and Skills screens | Agent finishes a task and proposes a fact and a skill. Approve in the Inbox. A new session sees them. A failure report leads to a version 2 skill | S3 |
| S5 | Tidy and ship | Tidy proposals with undo, Obsidian vault import, one-command setup, docs, final scenario | Vault notes are searchable. Fresh clone: one command, then the final scenario passes | S4 |

Stop-safe: after S2 the product already saves and recalls; after S3 you can see and control it; after S4 agents learn.

## Parts of the product

| Part | Job |
|---|---|
| Store | One local database file with full-text search, backup and restore |
| Front doors | MCP server (OpenCode, local) and the `yuzmemory` command (web agents through the PC agent) |
| Dashboard | Five screens for the commander, served on `127.0.0.1:6699` |
| Learning layer | Skills, outcomes, Inbox, playbook, hot context |

## Rules for the steps

1. The order is fixed and each step ends in its demo.
2. The build stops after each step and waits for the commander's "go" (unless told "run to the end").
3. Every step is expanded into micro-tasks: one row each with a check that a command can verify. The expansion is written separately and must not change the goal or this skeleton. If it needs a change, it records a proposal for the commander instead of editing.

## Optional add-ons (outside v1.0, detail written only when needed)

Each add-on is independent. Build one only when its trigger is true. Each needs its own demo script and a vault decision row before it starts. Dependencies name the step that must have passed.

| ID | Add-on | Trigger (when to build) | Depends on | Done when |
|---|---|---|---|---|
| O1 | Dedicated remote MCP (streamable HTTP) so Gemini, ChatGPT and Claude Web get native tools instead of `yuzmemory` via the PC agent. Service stays on loopback; Tailscale Serve/Funnel sits in front; per-agent token | The CLI route proves clumsy for web agents | S4, and O10 first | Each web client lists the tools and completes a save and a search. Auth style per client verified (some web connectors only support OAuth or an unguessable URL) |
| O2 | Meaning-based search: provider adapter (local Ollama-compatible default, OpenAI-compatible only by explicit config), embeddings stored per memory and model, rank fusion with keyword, held-out eval set with frozen thresholds, automatic fallback to keyword | Real data shows keyword search missing things | S2 | Eval thresholds met; provider outage loses nothing; keyword search keeps working |
| O3 | Graph view: entities and links tables, bounded recursive traversal in SQLite, entity resolution by name and alias, Graph screen with a table fallback | You want to explore relationships | S4 | Seeded project returns expected entities, edges and evidence; depth and node limits enforced |
| O4 | Smart recall routing: pick sources by intent (task, history, procedure, entity), pack results into a size budget with reasons | Context bundles feel too big or off-target | S4 (O2 helps) | Each intent picks the expected sources; bundle fits budget; beats plain search on a held-out task set |
| O5 | Skill export and import as `SKILL.md` folders (for example OpenCode's skills folder) | You want approved skills usable without MCP | S4 | Approved skill appears as a valid `SKILL.md` in a chosen folder; import round-trips |
| O6 | Tidy scheduler: per-user Windows Task Scheduler weekly run (no admin) | Manual tidy is forgotten | S5 | Task exists, runs, and only creates proposals |
| O7 | Memory bundle export and import (JSON), restore-to-copy button | You want portable copies | S2 | Export then import into an empty database gives identical counts and checksums |
| O8 | Browser end-to-end tests of the dashboard with Playwright (Chromium or Edge in an isolated profile) | UI regressions start to appear | S3 | Critical flows pass against the real backend |
| O9 | Graphiti and Neo4j adapter for the graph | O3 is not enough | O3 | Passes the same graph contract tests; off by default; never uses a cloud model implicitly |
| O10 | Hardening suite: permission fuzzing, injection fixtures (including prompt injection stored in memory), secret-leak scans of logs and exports, loopback exposure scan, fault injection (db locked, disk full, killed mid-write), upgrade rehearsal with data | Before O1 or any non-PC access, or before relying on it for something important | S4 | All suites green; exposure scan shows loopback only; no secrets in logs, exports or git |
| O11 | PostgreSQL backend swap (pgvector for O2) | Multiple writer processes or very large data | S5 | Contract tests pass on both backends; migration tool moves data |
| O12 | More MCP hosts: Cursor, VS Code, others, each with a smoke test | You start using them | S2 | Each host lists the tools and completes a save and a search |

## Note on `_draft\`

`_draft\steps\` is an early, non-binding draft of micro-task rows (58 rows, S1-S5) written before this skeleton was locked. It is NOT part of the plan. Reference only: the expander may reuse or discard it. It makes choices the commander has not made (folder layout, tool names, SQLite details), so do not treat them as decided. Binding files: `00-goal.md` and `01-skeleton.md` (locked), and `02-protocol.md` (build rules).
