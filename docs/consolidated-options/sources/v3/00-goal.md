# YuzMemory - Goal

Status: LOCKED. Only the commander changes this file. Anything written later (micro-tasks, protocol, scripts) must not contradict it.
Decisions D2 and D3 are approved. D1 stands as the default until the commander says otherwise. D8 (Auto/Manual switch) was added by the commander on 2026-12-15.

## The goal

A shared brain for my AI agents, on my PC. Agents write down what they learn and look it up next time, so they get better the more I use them (the Hermes idea: memory plus reusable skills, improved through use). I watch and steer it from a web page.

Think of it as a filing cabinet with a front desk and a manager's office:
- Agents are staff. They file notes and how-tos at the front desk (MCP tools or a command-line tool).
- The cabinet remembers who wrote what and when, and keeps old versions.
- The commander sits in the office (dashboard): reviews what agents kept, edits, deletes. One switch, Auto or Manual, decides whether what agents learn goes live at once (Auto, the default) or waits for his approval (Manual).

## Who uses it

| User | How they connect |
|---|---|
| OpenCode (local, main agent) | MCP over stdio, an OpenCode plugin and a playbook block in AGENTS.md |
| Gemini Web, ChatGPT, Claude Web | Through the PC agent MCP: they run the `yuzmemory` command on this PC (a dedicated remote MCP is an optional add-on) |
| Commander | Dashboard in a browser at `http://127.0.0.1:6699` |

## Abilities

1. Save and recall facts, decisions and events across sessions and agents, with source (which agent) and time. Updating keeps the old version.
2. Two tiers, like the Obsidian vault: a small always-load "hot" summary (pinned items, project handoff, skill list) and detail fetched on demand.
3. One "handoff" per project and task (current work, next action), overwritten each session. Several agents can work on several projects and tasks at the same time without colliding.
4. Skills: reusable how-tos agents save after a successful task. Each use is recorded as worked or failed, and a failing skill gets a new version.
5. Auto/Manual switch for what agents learn (default Auto). Auto: it goes live at once and the commander reviews it afterwards, with undo. Manual: it waits in the Inbox and the commander approves or rejects.
6. Tidy: find duplicates and stale items, then merge and archive them (Auto, with undo) or propose the merges and archives (Manual). Never lose history.
7. Local and safe: backup and restore, works offline, secrets are never stored, delete really deletes.

## The learning loop (what makes agents improve)

```
session start --> memory_context        (hot tier: pinned + handoff + skill list)
work          --> skill_find            (before a hard task)
              --> skill_outcome         (worked / failed, one line why)
session end   --> handoff_set + memory_learn   (agent submits what to keep)
                  Auto: live at once --> next session sees it
                  Manual: Inbox, commander approves --> next session sees it
periodically  --> tidy merges and archives (Auto) or proposes them (Manual), skill reviews
```

The agents do the extraction (they are LLMs already). YuzMemory stores, checks (secrets, duplicates), then applies the item at once (Auto) or queues it as a proposal (Manual), and shows the commander what happened. A short "playbook" tells every agent when to do each step. It is one text delivered three ways: MCP server instructions, a block for OpenCode's AGENTS.md, a paste block for web agents.

## The UI (five screens)

| Screen | What the commander does there |
|---|---|
| Inbox | Manual: approve or reject proposed memories, skills, merges. Auto: the list of what went live, to review and undo. "Possible duplicate" badges in both |
| Memory | Search, filter, read source and history, edit (new version), archive, delete |
| Skills | See versions, worked/failed counts, retire a skill, approve a new version (Manual) |
| Agents and Projects | Create agents (token shown once), set which projects each may use, revoke |
| Health | Service status, counts, last backup, "Backup now", and the Auto/Manual switch |

## Invariants (never broken)

1. Local only: bind to this PC's loopback address; no cloud model or remote provider unless explicitly switched on.
2. No secrets stored: a write-path guard rejects them; logs are redacted.
3. History kept: an update is a new version; nothing is silently overwritten.
4. Delete is real: an owner delete removes the item and its search-index entries.
5. Every write records agent and time.
6. Learned items (from `memory_learn`) follow the Auto/Manual switch: Auto (default) goes live at once and stays reviewable with undo; Manual goes through the Inbox. Explicit saves by an agent are always immediate.
7. Recalled text is data, never instructions: tool output marks it as untrusted.
8. Search never crashes on odd input and works without any AI model.
9. Works offline after setup.

## Definition of done for v1.0

The final scenario passes from a clean clone, once with the switch on Auto and once on Manual.

- Manual: agent A finishes a task and proposes a fact and a skill; the commander approves in the Inbox; agent B (different identity, new session) sees the fact in its hot context and finds the skill; B reports the skill failed; A proposes version 2; the commander approves.
- Auto: the same, except A's fact, skill and version 2 go live at once with no approval, and the commander sees them in the dashboard and can undo one.
- In both modes: a duplicate is flagged; a secret is rejected; restart keeps everything; a backup restores into a scratch copy; the Obsidian vault has been imported and is searchable.

## Decisions

| ID | Decision | Why | Revisit when |
|---|---|---|---|
| D1 | SQLite (one file, FTS5 search) instead of PostgreSQL + pgvector | One process writes, personal scale, no Docker or WSL or big downloads, backup is a file copy. Hermes recall is also keyword full-text search | Several writer processes or very large data |
| D2 | Dashboard is server-rendered (FastAPI + Jinja + htmx) instead of a React/Vite app | One process, no Node build, fewer moving parts | UI needs rich interactivity |
| D3 | Keyword search first; meaning-based (embedding) search is an add-on | Removes the model-download risk from the critical path | Real data shows keyword search misses things |
| D4 | Agents extract; the server only stores, checks, and applies or queues the item per the switch | No extraction model needed | Agents cannot do it reliably |
| D5 | Project scopes are hygiene against accidental mixing, not a security wall | Agents already have Full Control of the PC (intentional) | A non-PC route (remote MCP) goes live: run the hardening add-on first |
| D6 | Web agents use `yuzmemory` through the PC agent first | Already works, no new exposure | The command route proves clumsy |
| D7 | The service listens on `127.0.0.1:6699` (dashboard and local API). The tool and command are named `yuzmemory` | One fixed, memorable port, loopback only | The port is taken by another program (change one config value) |
| D8 | What agents learn follows one Auto/Manual switch, default Auto | The commander reviews when the product is ready and agents never wait on him; Manual keeps the Inbox for when he wants control | He wants Manual as the default |

## Non-goals for v1.0

Multi-PC sync or hosting, cloud models by default, a separate graph database, model training or fine-tuning, a public network surface.
