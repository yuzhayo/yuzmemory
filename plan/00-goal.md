# YuzMemory - Goal

Status: UNDER REVIEW (unlocked while the commander is still adjusting; only the commander
changes or re-locks this file). Refined 2026-12-16 from the consolidated-options review;
this text replaces the 2026-12-15 version. Updated 2026-12-18 (commander-approved during
review) with four Hermes-inspired additions (hot-tier cap + fullness meter, lightweight
skill index, commander lock, Inbox learning timeline), bounded per-turn keyword
auto-recall for OpenCode (adopting the proven `obsidian-bridge` pattern), contradiction
resolutions (shared scope, handoff history, hard-delete vs. undo, commander-lock reach,
web-agent S8 repointing), v1.0 usability/proof additions (real client wiring proof, Memory
"Test recall" preview, auto-recall pause toggle, S8 vault import exclusions), and optional
add-ons O13-O14, plus a real-use check after v1.0. Updated 2026-12-19 (commander-approved
after Superpowers builder review): Manual holds all agent saves/learned items except
handoffs (always live, versioned); vault stays writable and `obsidian-bridge` disabled
(not deleted) until the 7-day real-use check passes; project handoffs load in full with
optional named task handoffs listed by name only; hot context includes a pinned shared
operator-rules digest and an auto-built cross-project latest-work list (so project-less
sessions start warm); recall logging and ID citations added so the real-use check is
objectively measurable. The previous version is preserved in
git tag `plan-archive-2026-12-18` at
`docs/consolidated-options/sources/v3/00-goal.md`. Anything written later (micro-tasks,
protocol, scripts) must not contradict this file.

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
| OpenCode (local, main agent) | MCP over stdio, an OpenCode V2 plugin (hot context + per-turn auto-recall) and a playbook block in AGENTS.md |
| Gemini Web, ChatGPT, Claude Web | Through the PC agent: they run the `yuzmemory` command on this PC (dedicated remote MCP is optional add-on O1; native PC-agent bootstrap injection is optional add-on O14) |
| Commander | Dashboard in a browser at `http://127.0.0.1:6699` |

## Abilities (v1.0)

1. Save and recall facts, decisions and events across sessions and agents, with source
   (which agent) and time. Updating keeps the old version. Memory is organized into
   isolated project scopes plus one built-in **shared scope** (readable by all projects)
   for global rules, operator preferences, and machine facts.
2. Two tiers, like the Obsidian vault: a small always-load "hot" summary (shared pinned
   items including a short operator-rules digest, an auto-built cross-project latest-work
   list from active project handoffs, the active project handoff plus any open task
   handoff names, project pinned items, and a lightweight skill index) and detail fetched
   on demand. A session with no project specified still starts warm with the shared
   operator-rules digest and the cross-project latest-work list. The hot tier enforces a
   hard size cap and reports a fullness meter so agents unpin stale items out of the hot
   tier (back to normal detail memory or archive) instead of bloating sessions, never
   silently erasing history.
3. One active default "handoff" per project (current work, next action) loaded in full at
   session start, plus optional named task handoffs shown as a name-only list in hot
   context and loaded on demand. Replacing any handoff keeps prior versions in history.
   Several agents work on several projects and tasks at the same time without colliding;
   one service process owns all writes and the clients call it.
4. Skills: reusable how-tos agents save after a successful task. Hot context carries only
   skill names and one-line triggers (full steps load on demand). Each use is recorded as
   worked or failed, and a failing skill gets a new version. The commander can lock
   curated skills or memory rules/items so no agent action (Auto, tidy, or explicit agent
   edit/archive) can overwrite or archive them; only the commander can edit, unlock,
   archive, or delete locked items.
5. Auto/Manual switch for what agents add and learn (default Auto). Auto: items go live at
   once and the commander reviews them afterwards, with undo. Manual: everything agents
   add or learn waits in the Inbox for commander approval or rejection, except handoffs,
   which always go live immediately (versioned) so fresh sessions never start cold.
6. Tidy: find duplicates and stale items, then merge and archive them (Auto, with undo)
   or propose the merges and archives (Manual). Tidy respects commander locks on both
   skills and memories, unpins stale hot items when hot-tier space runs low, and never
   loses history.
7. Local and safe: backup and restore, works offline, secrets are never stored on any
   write path (memories, handoffs, skills, proposals, dashboard edits, or imports).
   Non-delete corrections (edits, archives, merges, unpins, Auto writes) are undoable;
   owner hard-delete is permanent (with confirmation) and really deletes the record and
   its search entries.
8. The habit: the loop is pushed, not hunted. Hot context is delivered automatically
   instead of waiting to be searched for; for local agents (OpenCode), the plugin also
   runs bounded per-turn keyword auto-recall against deeper memory across the active
   project and shared scope (capped, silent on small talk, fail-open with a one-line
   offline notice, framed as untrusted reference data that cannot be closed from inside
   recalled text, logged for real-use evaluation, with a quick global and per-project
   auto-recall pause toggle) - following the behavior `obsidian-bridge` already proved
   live, through yuzmemory's own plugin and search, so retiring the bridge at S8 loses
   nothing; the playbook says when to save, recall, pin (only what every session needs),
   cite recalled item IDs when used, record outcomes and hand off, and tells web agents,
   which have no per-turn push before O14, to run a recall when a new topic starts; the
   dashboard shows what happened.
9. Absorption, at the end: the Obsidian vault moves in - notes keep their identity,
   source path and links, global vault rules and machine facts land in the shared scope
   (with a short operator-rules digest from `01-law/06-operator.md` pinned in shared
   scope), and noisy/excluded paths (`08-sessions/`, `01-law/21-AGENTS.md`, folder
   `README.md` stubs, `.obsidian/`, `.trash/`) are skipped on import so transcripts and
   mirrors never pollute recall; search, links, and auto-recall behave the same; both
   OpenCode global rules and web-agent PC-agent bootstrap pointers (`agent_bootstrap` /
   `memory.md`) are repointed and `obsidian-bridge` is switched off (not deleted yet)
   while the vault stays writable through the 7-day real-use check; only after the
   real-use check passes is `obsidian-bridge` removed and the vault set read-only and
   retired.
10. Note-shaped records: a record may carry a stable identity, a source path and links,
    so vault knowledge survives the move without a second schema.

## The learning loop (what makes agents improve)

```
session start --> memory_context        (hot tier: shared operator digest + latest-work list + project handoff + open task names + pinned + skill index, capped)
every turn    --> auto_recall           (OpenCode plugin: hot tier + top bounded keyword hits across project + shared scope, silent on small talk, pausable, logged)
work          --> skill_find            (before a hard task)
              --> skill_outcome         (worked / failed, one line why)
session end   --> handoff_set           (always live immediately, versioned; replaces active handoff while keeping history)
              --> memory_learn / saves  (agent submits memories or skills; follows Auto/Manual switch)
                  Auto: live at once --> next session sees it
                  Manual: Inbox, commander approves --> next session sees it
periodically  --> tidy merges and archives (Auto) or proposes them (Manual), skill reviews
```

The agents do the extraction (they are LLMs already). YuzMemory stores, checks (secrets,
duplicates, commander locks), then applies the item at once (Auto) or queues it as a
proposal (Manual), and shows the commander what happened. A short "playbook" tells every
agent when to do each step. It is one text delivered three ways: MCP server instructions,
a block for OpenCode's AGENTS.md, a paste block for web agents.

## The habit (why ability 8 is real)

A memory system without the habit is a warehouse with no truck. Three levers carry it:

- A rule that says when: the playbook, and the same global `AGENTS.md` that already asks
  for a vault log.
- A call that is cheap: session-start context and one save call, not a five-step ritual
  an agent skips when it is busy.
- The window: the commander sees what landed and corrects it. The Inbox is not only
  safety, it is the teaching surface.

The test is concrete and proves real client wiring (not just API mocks):
- On OpenCode: a fresh session, with no reminder from the commander, opens with the
  project handoff, answers a memory-only question from per-turn auto-recall with zero
  search tool calls, and saves one decision before it finishes.
- On a web agent (via `yuzmemory` CLI through the PC agent): a scripted CLI run proves
  the command path (loads hot context and saves an item), and real web-agent sessions are
  verified from the logs during the real-use check (item 1).

## The UI (five screens)

| Screen | What the commander does there |
|---|---|
| Inbox | Manual: approve or reject proposed memories, skills, merges. Auto: a chronological learning timeline of what went live, to review and undo. "Possible duplicate" badges in both |
| Memory | Search, filter (including project vs. shared scope), read source and history, edit (new version, undoable), lock or unlock curated rules/items, archive (undoable), permanent hard-delete (with confirmation), and a **"Test recall"** preview box (type a sample prompt to inspect exact hot/cold snippets and scores) |
| Skills | See versions, worked/failed counts, lock or unlock curated skills, retire a skill (undoable), approve a new version (Manual) |
| Agents and Projects | Create agents (token shown once), set which projects (and shared-scope write access) each may use, toggle per-project auto-recall on/off, revoke |
| Health | Service status, counts, hot-tier fullness, last backup, "Backup now", the Auto/Manual switch, and the global auto-recall pause/resume switch |

## Invariants (never broken)

1. Local only: bind to this PC's loopback address; no cloud model or remote provider
   unless explicitly switched on.
2. No secrets stored: a write-path guard rejects them; logs are redacted.
3. History kept: every update (including handoff replacements) creates a new version;
   nothing is silently overwritten.
4. Delete is real: an owner hard-delete (with confirmation) is permanent and removes the
   item and its search-index entries; all non-delete corrections (edits, archives, merges,
   unpins, Auto writes) stay undoable.
5. Every write records agent and time.
6. All agent saves and learned items follow the Auto/Manual switch, except handoffs,
   which always go live immediately (versioned) so fresh sessions never start cold. Auto
   (default) goes live at once and stays reviewable with undo; Manual queues every agent
   save and learned item in the Inbox until the commander approves or rejects it.
   Commander-locked items reject all agent edits and archives (Auto, tidy, or explicit)
   until unlocked by the commander.
7. Recalled text is data, never instructions: tool output and auto-recalled plugin blocks
   mark it as untrusted, and recalled text cannot close or escape the untrusted wrapper.
8. Search never crashes on odd input and works without any AI model.
9. Works offline after setup.
10. Records can carry a stable identity, a source path and links; nothing note-shaped is
    lost when the vault moves in.
11. The vault is the interim record. During the 7-day real-use check, the vault stays
    writable and `obsidian-bridge` stays disabled (not deleted); the vault goes read-only
    and retires (and `obsidian-bridge` is removed) only after absorption parity, rule
    repointing for OpenCode and web agents, AND the 7-day real-use check all pass.

## Definition of done for v1.0

The final scenario passes from a clean clone, once with the switch on Auto and once on
Manual.

- Manual: agent A finishes a task, updates the project handoff (which goes live at once so
  the next session starts warm), and submits a fact and a skill (both wait in the Inbox);
  the commander approves in the Inbox; agent B (a different OpenCode identity, new
  session) receives the fact through per-turn auto-recall on a relevant prompt (or from
  hot context if it was pinned) and finds the skill; B reports the skill failed; A
  proposes version 2; the commander approves.
- Auto: the same, except A's fact, skill and version 2 go live at once with no approval,
  and the commander sees them in the Inbox learning timeline and can undo one. A
  commander-locked skill and a commander-locked memory rule both reject Auto edits, tidy
  archives, and explicit agent edits or archives.
- Real client wiring: one proof line for OpenCode (fresh session opens with hot context,
  answers a topic prompt from per-turn auto-recall with zero search tool calls, and saves
  a decision without being reminded) and one scripted proof line for a web agent (an agent-run script drives the
  `yuzmemory` CLI the way a web agent does through the PC agent: it loads hot context and
  saves an item — proving the command path, since a script cannot be "unprompted"; agents never drive the commander's browser, and his
  real web-agent sessions are judged from the logs in real-use check item 1).
- In both modes: the hot tier reports fullness and stays under its hard cap without losing
  history (including a pinned shared operator-rules digest, an auto-built cross-project
  latest-work list, the default project handoff, name-only open task handoffs, and
  lightweight skill names + one-line triggers while full steps load on demand); a session
  with no project opens warm with the shared operator-rules digest and latest-work list;
  shared-scope items are readable across projects while project-specific reads stay
  isolated; OpenCode per-turn auto-recall hits matching deeper records with zero search
  tool calls, stays silent on small talk, honors the pause toggle, logs each recall event,
  and fails open with a one-line offline notice if the service is down; the Memory "Test
  recall" preview box shows matching hot and cold snippets with scores; owner hard-delete
  requires confirmation and permanently removes the item from search while edits,
  archives, merges, and unpins undo cleanly; a duplicate is flagged; a secret is rejected
  on every write path; restart keeps everything; a backup restores into a scratch copy.
- Absorption: the vault import skips excluded paths (`08-sessions/`, `01-law/21-AGENTS.md`,
  folder `README.md` stubs, `.obsidian/`, `.trash/`), puts global rules and machine facts
  into the shared scope (with a short operator-rules digest from `01-law/06-operator.md`
  pinned in shared scope), passes the sample parity check (identity, source path, links,
  search results, shared-scope visibility, and OpenCode per-turn auto-recall), completes
  idempotent full import, repoints OpenCode global rules and web-agent PC-agent bootstrap
  pointers to yuzmemory, switches off (without deleting) the temporary `obsidian-bridge`,
  and confirms agents read yuzmemory instead of the vault (a fresh OpenCode session loads
  yuzmemory hot context with zero vault reads in the logs; a project-less session opens
  with the operator-rules digest and latest-work list; the repointed web-agent
  `AGENT_RULES.md` and `memory.md` no longer say to read the vault and point at
  `yuzmemory`). The vault stays writable and `obsidian-bridge` stays disabled (not
  deleted) throughout the 7-day real-use check; once the real-use check passes,
  `obsidian-bridge` is removed and the vault is set read-only and retired.

## Real-use check (after v1.0 builds)

The build proofs use staged tests. This check asks the real question: do the agents get
better with use? It is the last gate of S8. It runs over about one week of the
commander's normal work, with nothing staged. Agents run it and report plain pass or
fail from the dashboard timeline and the logs; the commander can re-run it but is never
required to. Its pass criteria and numbers are fixed below (approved 2026-12-18) and
change only if the commander says so.

1. Warm start: in 3 fresh sessions, each on a project worked on in earlier days, the
   agent states the current work and next action from the handoff, with no re-explaining
   and no search call. At least 1 of the 3 is a real web-agent session, judged from the logs (it loaded hot context through the `yuzmemory` command). All 3 must pass.
2. Saves on its own: across the week, agents save at least 5 facts, decisions or skills
   without being reminded.
3. Reuse: at least 3 saved items or skills are recalled in later sessions and used, and
   at least 1 of them is recalled by a different agent than the one that saved it.
4. Quiet when it should be: in a sample of 20 auto-recalls, at least 15 are relevant,
   and small talk gets none.
5. Self-maintaining: the hot tier never goes over its cap, and the commander repaired
   the data by hand 0 times.

How the items are measured (agents write the exact queries before the build):

- Saves without being reminded: timeline save/learn events during the trial week where the
  preceding user message did not explicitly instruct the agent to save or remember.
- Relevant: S4 logs every auto-recall event (prompt reference, injected item IDs,
  snippets, scores, and skipped small-talk turns); an agent reads a sample of 20
  auto-recalled snippets against their triggering prompts and logs a relevant or
  not-relevant verdict.
- Used: the S6 playbook instructs agents to cite the recalled item or skill ID when using
  it; a later session's reply or action citing that ID in the log counts as used.
- Repaired by hand: the count of commander edit, undo or delete events on the timeline
  during the trial week.

A failed item is a finding to fix, or the trigger for an optional add-on (O2, O4). It is
never passed quietly. If the trial fails, rollback is lossless: re-point rules, re-enable
`obsidian-bridge`, and the writable vault resumes while any notes saved during the week
remain readable/exportable from yuzmemory.

## Decisions

D1-D11 are commander-approved (D1 SQLite 2026-12-18; D2-D3 and D8 approved 2026-12-15;
D4-D7 and D9-D11 confirmed 2026-12-19 together with the review fixes). PostgreSQL stays
add-on O11.

| ID | Decision | Why | Revisit when |
|---|---|---|---|
| D1 | SQLite (one file, FTS5 search) instead of PostgreSQL + pgvector. All database code sits behind one data-access layer, so a later swap (O11) is one contained change | One process writes, personal scale, no Docker or WSL or big downloads, backup is a file copy. Hermes recall is also keyword full-text search. Many agents on many projects are clients of that one writer | Several writer processes or very large data (O11) |
| D2 | Dashboard is server-rendered (FastAPI + Jinja + htmx) instead of a React/Vite app | One process, no Node build, fewer moving parts | UI needs rich interactivity |
| D3 | Keyword search first; meaning-based (embedding) search is an add-on | Removes the model-download risk from the critical path | Real data shows keyword search misses things (O2) |
| D4 | Agents extract; the server only stores, checks, and applies or queues the item per the switch | No extraction model needed; the agents are already LLMs | Agents cannot do it reliably |
| D5 | Project scopes plus one built-in shared scope (readable by all projects; shared-scope writes controlled per agent/commander) provide hygiene against accidental mixing, not a security wall | Agents already have Full Control of the PC (intentional), while global rules and machine facts must be readable from every project | A non-PC route goes live: run O10 first |
| D6 | Web agents use `yuzmemory` through the PC agent first | Already works, no new exposure | The command route proves clumsy (O1 or O14) |
| D7 | The service listens on `127.0.0.1:6699` (dashboard and local API). The tool and command are named `yuzmemory` | One fixed, memorable port, loopback only | The port is taken by another program (change one config value) |
| D8 | Everything agents add or learn follows one Auto/Manual switch, default Auto — except handoffs, which always go live immediately (versioned) so fresh sessions never start cold | The commander reviews when the product is ready and agents never wait on him; Manual keeps the Inbox for full approval control without breaking warm starts | He wants Manual as the default |
| D9 | The Obsidian vault is the interim system of record; absorption is the final gate (S8), not the first corpus. Import keeps identity, source path and links, skips excluded paths (`08-sessions/`, `01-law/21-AGENTS.md`, `README.md`, `.obsidian/`, `.trash/`), puts global notes in shared scope (pinning a short `06-operator.md` digest), repoints OpenCode rules and web-agent bootstrap pointers, disables (without deleting) `obsidian-bridge`, keeps the vault writable through the 7-day real-use check, and retires `obsidian-bridge` and sets the vault read-only only after the real-use check passes | One memory, not two. Importing at the end does not move the workshop into the product, filtering noisy paths keeps recall clean, and retiring only after the 7-day trial keeps rollback lossless | The vault proves unsuitable as a corpus |
| D10 | The loop is pushed, not searched for. MCP and CLI are the pull doors; the playbook and the OpenCode plugin deliver hot context and bounded per-turn keyword auto-recall (capped, silent on small talk, fail-open, pausable globally or per project). The plugin is yuzmemory's own, built against its own service and search. It adopts the behavior `obsidian-bridge` proved, not its code | Agents forget to search exactly when they are busy; a memory they must remember to ask for is half a memory. `obsidian-bridge` proved per-turn recall works, so its behavior is the spec. Its code is tied to vault files | Plain keyword auto-recall floods context or misses intent (upgrade to O4) |
| D11 | Optional add-ons O1-O14 and additive record abilities are inside the product's scope, but outside v1.0. Build one only when its trigger is true, never on by default, and never in a way that breaks an invariant | Nothing worth keeping is thrown away for being later | An add-on must become core to be useful |

## Optional scope (inside the product, outside v1.0)

The detailed list and triggers live in `01-skeleton.md` (O1-O14). At goal level, the
allowed optional groups are:

- Remote access and host hooks: dedicated remote MCP (O1), more MCP hosts (O12), native
  PC-agent `agent_bootstrap` auto-recall hook for web agents (O14).
- Search: meaning-based search (O2), smart recall routing (O4).
- Graph: SQLite graph view (O3), Graphiti/Neo4j adapter (O9, after O3).
- Learning: skill export/import as `SKILL.md` (O5).
- Tidy: weekly tidy scheduler (O6).
- Portability: JSON memory bundle export/import (O7), Markdown mirror / Obsidian-compatible
  vault export (O13).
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
