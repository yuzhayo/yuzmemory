# YuzMemory - Skeleton (PROPOSAL)

Status: PROPOSAL, written beside the locked `01-skeleton.md`. Not binding until the commander approves it. On approval it replaces the locked file. Nothing else was changed.

## Design basis: how the commander operates

Agents use yuzmemory: they load it, write it and operate it (save, update, tidy, maintain). The commander does not touch the data. He opens the dashboard to read and review, and steps in when something looks wrong. So:

1. Agents apply what they learn at once. The commander reviews afterward. Every agent action leaves a trace he can read and reverse (undo).
2. The dashboard is a window first: plain words, "what changed". Edit, archive and delete exist only to correct a mistake.
3. Everything the dashboard can do, an agent can do through the tools. The dashboard is one client of the same service.
4. It runs unattended: it backs itself up, checks itself, restarts itself, and explains errors so an agent can act on them.
5. Several agents on several projects and tasks writing at the same time is the normal load, not a special case.
6. Agents may archive. Only the commander hard-deletes.
7. Skills earn trust by results (new, used, proven), not by approval.

Think of it as a building. S1 is the building that keeps itself running. S2 is the front desk where staff file notes. S3 is the security-camera room. S4 is staff who learn from experience. S5 is the cleaner and the moving van.

## Why this order (worked backward from the goal)

The goal: agents get better with use, and the commander can watch it happen. To learn (S4), agents need skills and a trace of what was saved. To watch (S3), the commander needs the dashboard. Both need agents that save and recall (S2). That needs a service that runs by itself and never loses data (S1). Tidy and packaging come last (S5). When the last phase is done, the goal is achieved.

## The ladder

Every phase ends in a demo: a script that proves it, with the result saved where the commander can read it.

| Phase | Name | What exists when it passes | Proof | Depends on |
|---|---|---|---|---|
| S1 | Foundation: a service that keeps itself running | Project, one data layer with numbered migrations, REST service with a health check, start / stop / restart itself, automatic backup and self-check, restore, a plain error format agents can act on, test harness | Kill the service: it comes back and the data is intact. A backup appears by itself. Restore into a scratch copy matches. It starts with the network off | - |
| S2 | Remember | Agents with identities and tokens, projects plus a shared space, save / recall / search / update (new version) / archive, hot context, one handoff per project and task, a trace of every write, secret guard, MCP server (OpenCode), the `yuzmemory` command (web agents through the PC agent) | (a) OpenCode over MCP saves and recalls. (b) A real web agent does the same through the PC agent. (c) 5 agents write at once and no write is lost. (d) Two agents on two projects at the same time stay separate. (e) A secret is rejected. (f) An update keeps history. (g) Restart keeps everything | S1 |
| S3 | Review | Dashboard as a window: a "what changed" feed in plain words, memory browse and search with source and history, agents and projects, health and backups, correction actions (edit, archive, delete) with undo. Every action is also available as a tool | Open the dashboard and read what agents did. Undo one agent change. Revoke an agent: its next call is refused. Press Backup now | S2 |
| S4 | Learn | Skills with outcomes and the trust ladder, end-of-task save of facts and skills (applied at once), duplicate / conflict / secret-like flags in the feed, the playbook delivered three ways, OpenCode nudge | Proof of learning: a mock task is run twice. Run 1 hits a known problem and saves a skill. Run 2, a different agent in a new session, finds the skill in its hot context, uses it and avoids the problem. A failure report creates version 2 and moves the trust state. Every save shows in the feed and one is undone. A secret-like item is refused | S3 |
| S5 | Tidy and ship | Agents tidy (duplicates, stale items go to archive) with undo, Obsidian vault import, one-command setup, docs, the final scenario | The vault is searchable. A long unattended run needs nothing from the commander. On a fresh clone one command sets it up and the final scenario passes | S4 |

Stop-safe: after S2 it saves and recalls. After S3 you can see what agents do. After S4 agents learn.

## Parts of the product

| Part | Job |
|---|---|
| Store | One local database file with full-text search. All access goes through one data layer with numbered migrations |
| Service | REST JSON on `127.0.0.1:6699`. Every function exists here. The dashboard and the tools are clients of it |
| Front doors | MCP server (OpenCode, local) and the `yuzmemory` command (web agents through the PC agent) |
| Dashboard | Server-rendered window for the commander |
| Learning layer | Skills, outcomes, trust ladder, playbook, hot context |
| Keeper | Automatic backup, self-check, restart |

Search sits behind one interface. Keyword search is the permanent fallback.

## Fixed names (decision D7)

Product, command and MCP server: `yuzmemory`. Address: `127.0.0.1`, port `6699`.

## Decisions that shape the phases

- D1 SQLite: not decided. The phases are the same either way.
- D2 server-rendered dashboard: approved. D3 keyword search first: approved.
- Commander answers (2026-12-15): learned items are applied at once and reviewed afterward with undo. The handoff key is project plus task. The build stops at the end of every detailed todo list.
- Growth paths: O2 (meaning-based search, remote only by explicit opt-in) and O11 (PostgreSQL swap).

## Rules for the plan and the build

Three layers, each built on the one above and never contradicting it:
1. This skeleton: the phases, start to finish.
2. `steps\`: per phase, a chain of checkpoints. The last checkpoint of a phase hands over what the first checkpoint of the next phase needs.
3. `steps-detailed\`: several todo lists per checkpoint, as detailed as needed so an agent never guesses.

If a lower layer needs a change above it, it records a proposal for the commander instead of editing.

Rules:
1. The order is fixed. Every phase ends in a demo.
2. The build stops at the end of every detailed todo list and reports. The commander's next instruction starts the next one.
3. Every design choice is made in the plan first. No research, compare or explore tasks. An unknown becomes a probe task with a default and a fallback.
4. Every task has a time limit.
5. Checkable rules that go with D2 and D3: all data access through one layer with numbered migrations; every function exists as REST JSON and the dashboard is only a client; search sits behind one interface.
6. Known probes: (S2) the web-agent route through the PC agent. Default: the `yuzmemory` command through the PC agent's shell tool. Fallback: add-on O1. (S4) the OpenCode plugin hook names. Default: playbook block and MCP instructions only. The plugin is built only if the probe confirms the hooks.

## Optional add-ons (outside v1.0, detail written only when needed)

Each add-on is independent. Build one only when its trigger is true. Each needs its own demo script and a vault decision row before it starts. Dependencies name the phase that must have passed.

| ID | Add-on | Trigger (when to build) | Depends on | Done when |
|---|---|---|---|---|
| O1 | Dedicated remote MCP (streamable HTTP) so Gemini, ChatGPT and Claude Web get native tools instead of `yuzmemory` via the PC agent. Service stays on loopback; Tailscale Serve/Funnel sits in front; per-agent token | The command route proves clumsy for web agents | S4, and O10 first | Each web client lists the tools and completes a save and a search. Auth style per client verified (some web connectors only support OAuth or an unguessable URL) |
| O2 | Meaning-based search: provider adapter (local Ollama-compatible default, OpenAI-compatible only by explicit config), embeddings stored per memory and model, rank fusion with keyword, held-out eval set with frozen thresholds, automatic fallback to keyword | Real data shows keyword search missing things | S2 | Eval thresholds met; provider outage loses nothing; keyword search keeps working |
| O3 | Graph view: entities and links tables, bounded recursive traversal, entity resolution by name and alias, graph screen with a table fallback | You want to explore relationships | S4 | Seeded project returns expected entities, edges and evidence; depth and node limits enforced |
| O4 | Smart recall routing: pick sources by intent (task, history, procedure, entity), pack results into a size budget with reasons | Context bundles feel too big or off-target | S4 (O2 helps) | Each intent picks the expected sources; bundle fits budget; beats plain search on a held-out task set |
| O5 | Skill export and import as `SKILL.md` folders (for example OpenCode's skills folder) | You want proven skills usable without MCP | S4 | A proven skill appears as a valid `SKILL.md` in a chosen folder; import round-trips |
| O6 | Tidy scheduler: per-user Windows Task Scheduler run (no admin) | Manual tidy is forgotten | S5 | Task exists and runs; every action it takes is undoable and shown in the feed |
| O7 | Memory bundle export and import (JSON), restore-to-copy button | You want portable copies | S2 | Export then import into an empty database gives identical counts and checksums |
| O8 | Browser end-to-end tests of the dashboard with Playwright (Chromium or Edge in an isolated profile) | UI regressions start to appear | S3 | Critical flows pass against the real service |
| O9 | Graphiti and Neo4j adapter for the graph | O3 is not enough | O3 | Passes the same graph contract tests; off by default; never uses a cloud model implicitly |
| O10 | Hardening suite: permission fuzzing, injection fixtures (including prompt injection stored in memory and poisoned skills), secret-leak scans of logs and exports, loopback exposure scan, fault injection (db locked, disk full, killed mid-write), upgrade rehearsal with data | Before O1 or any non-PC access, or before relying on it for something important | S4 | All suites green; exposure scan shows loopback only; no secrets in logs, exports or git |
| O11 | PostgreSQL backend swap (pgvector for O2) | Multiple writer processes or very large data | S5 | Contract tests pass on both backends; migration tool moves data |
| O12 | More MCP hosts: Cursor, VS Code, others, each with a smoke test | You start using them | S2 | Each host lists the tools and completes a save and a search |

## Assumptions to confirm (not yet approved)

1. A shared space exists for things true across all projects (for example the commander's preferences).
2. Agents may archive but never hard-delete; only the commander hard-deletes.
3. The trust ladder (new, used, proven) is how skills earn trust. The thresholds belong to a lower layer.
4. Phase ids S1-S5 and their names.
5. D1 SQLite stays the default until decided.

## Text elsewhere that must change when this is approved

- `00-goal.md` still says the commander approves in an Inbox. These parts conflict: the "I command it" sentence, the filing-cabinet bullet about approving, abilities 5 and 6, the learning loop lines "agent proposes" and "Inbox: commander approves", "queues proposals" in the paragraph below the loop, the UI table (Inbox, Skills "approve a new version"), invariant 6, the definition of done, and D4.
- `02-protocol.md` section 4 says to stop after every step and wait for "go". It must become: stop at the end of every detailed todo list.
- The note on `_draft\` in the locked skeleton is dropped with the draft when the draft is removed.
