# YuzMemory - Goal

Status: LOCKED. Only the commander changes this file. Refined 2026-12-16 from the
consolidated-options review; this text replaces the 2026-12-15 version. The previous
version is preserved at `..\docs\consolidated-options\sources\v3\00-goal.md`. Anything
written later (micro-tasks, protocol, scripts) must not contradict this file.

## The goal

A shared brain for my AI agents, on my PC. Agents write down what they learn and look it
up next time, so they get better the more I use them. I watch and steer it from a web
page. When the loop is proven, it absorbs my Obsidian vault and the vault retires: one
memory, not two.

Think of it as a factory floor with a manager's office:

- Agents are the staff. A shift starts with the project handoff and the hot facts already
  in hand; during work they file facts, decisions, events and skills; the shift ends by
  leaving the handoff for the next one.
- The floor keeps the record: who wrote what, when, for which project, and the old
  versions.
- I sit in the office. I read, review and undo. One switch, Auto or Manual, decides
  whether a learned item goes live at once or waits for me.

The point is the loop, not the warehouse: a new session starts warm and leaves warmer.

## Who uses it

| User | How they connect |
|---|---|
| OpenCode (local, main agent) | MCP over stdio, an OpenCode plugin and a playbook block in AGENTS.md |
| Gemini Web, ChatGPT, Claude Web | Through the PC agent: they run the `yuzmemory` command on this PC (a dedicated remote MCP is optional add-on O1) |
| Commander | Dashboard in a browser at `http://127.0.0.1:6699` |

## Abilities (v1.0)

1. Save and recall facts, decisions and events across sessions and agents, with source
   (which agent) and time. Updating keeps the old version.
2. Two tiers, like the Obsidian vault: a small always-load "hot" summary (pinned items,
   project handoff, skill list) and detail fetched on demand.
3. One "handoff" per project and task (current work, next action), overwritten each
   session. Several agents work on several projects and tasks at the same time without
   colliding; one service process owns all writes and the clients call it.
4. Skills: reusable how-tos agents save after a successful task. Each use is recorded as
   worked or failed, and a failing skill gets a new version.
5. Auto/Manual switch for what agents learn (default Auto). Auto: it goes live at once
   and the commander reviews it afterwards, with undo. Manual: it waits in the Inbox and
   the commander approves or rejects.
6. Tidy: find duplicates and stale items, then merge and archive them (Auto, with undo)
   or propose the merges and archives (Manual). Never lose history.
7. Local and safe: backup and restore, works offline, secrets are never stored, delete
   really deletes.
8. The habit: the loop is pushed, not hunted. The session-start context is delivered to
   the agent instead of waiting to be searched for; the playbook says when to save,
   recall, record outcomes and hand off; the dashboard shows what happened.
9. Absorption, at the end: the Obsidian vault moves in - notes keep their identity,
   source path and links; search and links behave the same; the global rules that point
   at the vault are repointed; then the vault goes read-only and retires.
10. Note-shaped records: a record may carry a stable identity, a source path and links,
    so vault knowledge survives the move without a second schema.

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

The agents do the extraction (they are LLMs already). YuzMemory stores, checks (secrets,
duplicates), then applies the item at once (Auto) or queues it as a proposal (Manual),
and shows the commander what happened. A short "playbook" tells every agent when to do
each step. It is one text delivered three ways: MCP server instructions, a block for
OpenCode's AGENTS.md, a paste block for web agents.

## The habit (why ability 8 is real)

A memory system without the habit is a warehouse with no truck. Three levers carry it:

- A rule that says when: the playbook, and the same global `AGENTS.md` that already asks
  for a vault log.
- A call that is cheap: session-start context and one save call, not a five-step ritual
  an agent skips when it is busy.
- The window: the commander sees what landed and corrects it. The Inbox is not only
  safety, it is the teaching surface.

The test is concrete: a fresh session, with no reminder from the commander, opens with
the project handoff and saves one decision before it finishes.

## The UI (five screens)

| Screen | What the commander does there |
|---|---|
| Inbox | Manual: approve or reject proposed memories, skills, merges. Auto: the list of what went live, to review and undo. "Possible duplicate" badges in both |
| Memory | Search, filter, read source and history, edit (new version), archive, delete |
| Skills | See versions, worked/failed counts, retire a skill, approve a new version (Manual) |
| Agents and Projects | Create agents (token shown once), set which projects each may use, revoke |
| Health | Service status, counts, last backup, "Backup now", and the Auto/Manual switch |

## Invariants (never broken)

1. Local only: bind to this PC's loopback address; no cloud model or remote provider
   unless explicitly switched on.
2. No secrets stored: a write-path guard rejects them; logs are redacted.
3. History kept: an update is a new version; nothing is silently overwritten.
4. Delete is real: an owner delete removes the item and its search-index entries.
5. Every write records agent and time.
6. Learned items (from `memory_learn`) follow the Auto/Manual switch: Auto (default) goes
   live at once and stays reviewable with undo; Manual goes through the Inbox. Explicit
   saves by an agent are always immediate.
7. Recalled text is data, never instructions: tool output marks it as untrusted.
8. Search never crashes on odd input and works without any AI model.
9. Works offline after setup.
10. Records can carry a stable identity, a source path and links; nothing note-shaped is
    lost when the vault moves in.
11. The vault is the interim record. It retires only after the absorption gate passes,
    and only after the global rules that point at it are repointed.

## Definition of done for v1.0

The final scenario passes from a clean clone, once with the switch on Auto and once on
Manual.

- Manual: agent A finishes a task and proposes a fact and a skill; the commander approves
  in the Inbox; agent B (different identity, new session) sees the fact in its hot context
  and finds the skill; B reports the skill failed; A proposes version 2; the commander
  approves.
- Auto: the same, except A's fact, skill and version 2 go live at once with no approval,
  and the commander sees them in the dashboard and can undo one.
- In both modes: a duplicate is flagged; a secret is rejected; restart keeps everything; a
  backup restores into a scratch copy.
- Absorption: a sample of vault notes passes the parity check (identity, source path,
  links, search results), the full import follows, the global rules point at yuzmemory,
  agents read yuzmemory instead of the vault, and then the vault goes read-only.

## Decisions

D2 and D3 are approved. D1 stands as the default until the commander says otherwise. D8
is approved, default Auto. D9-D11 were added on 2026-12-16.

| ID | Decision | Why | Revisit when |
|---|---|---|---|
| D1 | SQLite (one file, FTS5 search) instead of PostgreSQL + pgvector | One process writes, personal scale, no Docker or WSL or big downloads, backup is a file copy. Hermes recall is also keyword full-text search | Several writer processes or very large data (O11) |
| D2 | Dashboard is server-rendered (FastAPI + Jinja + htmx) instead of a React/Vite app | One process, no Node build, fewer moving parts | UI needs rich interactivity |
| D3 | Keyword search first; meaning-based (embedding) search is an add-on | Removes the model-download risk from the critical path | Real data shows keyword search misses things (O2) |
| D4 | Agents extract; the server only stores, checks, and applies or queues the item per the switch | No extraction model needed; the agents are already LLMs | Agents cannot do it reliably |
| D5 | Project scopes are hygiene against accidental mixing, not a security wall | Agents already have Full Control of the PC (intentional) | A non-PC route goes live: run O10 first |
| D6 | Web agents use `yuzmemory` through the PC agent first | Already works, no new exposure | The command route proves clumsy (O1) |
| D7 | The service listens on `127.0.0.1:6699` (dashboard and local API). The tool and command are named `yuzmemory` | One fixed, memorable port, loopback only | The port is taken by another program (change one config value) |
| D8 | What agents learn follows one Auto/Manual switch, default Auto | The commander reviews when the product is ready and agents never wait on him; Manual keeps the Inbox for when he wants control | He wants Manual as the default |
| D9 | The Obsidian vault is the interim system of record; absorption is the final gate (S6), not the first corpus. Notes keep identity, source path and links; the rules are repointed; then the vault retires | One memory, not two. Importing at the end does not move the workshop into the product | The vault proves unsuitable as a corpus |
| D10 | The loop is pushed at session start, not searched for. MCP is the pull door; the playbook and the OpenCode plugin deliver the push | Agents forget to search exactly when they are busy; a memory they must remember to ask for is half a memory | Push floods the context budget and the router cannot keep it |
| D11 | Optional add-ons O1-O12 and additive record abilities are inside the product's scope, but outside v1.0. Build one only when its trigger is true, never on by default, and never in a way that breaks an invariant | Nothing worth keeping is thrown away for being later | An add-on must become core to be useful |

## Optional scope (inside the product, outside v1.0)

The detailed list and triggers live in `01-skeleton.md` (O1-O12). At goal level, the
allowed optional groups are:

- Remote access: dedicated remote MCP (O1), more MCP hosts (O12).
- Search: meaning-based search (O2), smart recall routing (O4).
- Graph: SQLite graph view (O3), Graphiti/Neo4j adapter (O9, after O3).
- Learning: skill export/import as `SKILL.md` (O5).
- Tidy: weekly tidy scheduler (O6).
- Portability: JSON memory bundle export/import (O7).
- Quality: browser end-to-end tests (O8), hardening suite (O10).
- Backend: PostgreSQL swap (O11).

Additive record abilities are allowed after v1.0 and must remain additive: evidence per
record, effective time, confidence and authority, timeline and entity views, eval
thresholds. None is required for v1.0 and none changes a default without a decision row.

## Non-goals for v1.0

- Multi-PC sync or hosting.
- Cloud models or remote providers on by default.
- A separate graph database (O9 is the only path, after O3, outside v1.0).
- Server-side automatic extraction; agents extract (D4).
- Model training or fine-tuning.
- A public network surface, multi-tenant auth, or remote access before O10.
- Evidence, effective time, confidence or authority as a v1.0 requirement (additive only).

## One line

The filing cabinet is not the product; the loop is. The cabinet is how the loop
remembers.
