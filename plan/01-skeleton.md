# YuzMemory - Skeleton (phases)

Status: UNDER REVIEW together with `00-goal.md` (unlocked while the commander is still
adjusting; only the commander changes or re-locks this file).
Rewritten 2026-12-16 as a phase map: the end of the final phase is the goal achieved.
Updated 2026-12-18 (commander-approved during review) to add exit proofs, coverage, and
optional add-ons O13-O14 matching all 2026-12-18 refinements in `00-goal.md`.
Updated 2026-12-18 (commander-approved): the old S2 was too big and is split into S2
Remember, S3 Start warm and S4 Push; phases are renumbered S1-S8; exit proofs are run by
agents (Rule 2); S8 points to the goal's definition of done for the final scenario. The
goal's real-use check is added as the last gate of S8.
Updated 2026-12-18 (commander-approved): review fixes applied (learned facts reach other
agents through per-turn auto-recall, with an optional pin flag for hot context; Skills
screen in S6; version 2 wording; missing proofs; zero vault reads after repointing;
scripted web-agent proof).
Checkpoints (called steps before 2026-12-18) and todo lists are the next layers; this file owns the phases and their handoffs.

Goal (from `00-goal.md`): agents learn across sessions through a shared local memory that
the commander controls, and at the end the Obsidian vault is absorbed so it can retire.

## How the plan is layered

1. Goal - what is built and why (`00-goal.md`, commander-owned; under review until locked).
2. Phases - the product states that reach the goal (this file, commander-owned; under
   review until locked).
3. Checkpoints - each phase broken into checkpoints that end in a provable state (`checkpoints\`, later).
4. Todos - each checkpoint broken into one-action tasks an agent runs without deciding (`checkpoints\`,
   later).

The plan is finished before the build starts: all phases, then all checkpoints, then all todos.
No code is written while the plan still has an open decision. Planning is the project
already running, not a preamble.

## What a phase is

A phase is a product state, not a work package. It is done when the state exists and its
proof passes. The next phase may assume exactly what the previous phase handed over, and
nothing more.

## Why this order

To absorb the vault (S8), the data must be tidy (S7). To tidy it, agents must have learned
and produced data (S6). To review learning, the commander needs the window (S5). To have
anything to review, agents must use the memory every day, so it has to arrive on its own
(S4). For it to arrive, a session must start with something worth delivering: the handoff
and the hot facts (S3). To have those, agents must save and recall (S2). To save safely,
the service must run and keep backups (S1). Each phase is the smallest state the next one
can stand on.

## The phases

### S1 - Foundation

Purpose: one local REST service on `127.0.0.1:6699` that can be trusted with data: start,
stop, restart, health, migrations, backup and restore, and a test harness. All database
access lives in one data-access layer (one folder, one owner); nothing else in the app
opens the database or writes SQL, and any SQLite-only feature (for example full-text
search) stays behind that layer's interface. This keeps the later PostgreSQL swap (O11)
one contained change.

Exit state: the service answers on loopback with an empty database, survives a restart,
and recovers from a backup; the data-access layer is the only code that touches the
database.

Exit proof: start with the network off and see health; stop and start, data still there;
back up, restore into a scratch copy, counts match; the test harness is green; a
boundary check finds no database access or SQL outside the data-access layer; a listener
check shows the service listens only on `127.0.0.1:6699`.

Hands to S2: a running store, a data-access layer and a harness. No memory semantics yet.

Not in this phase: memory, agents, dashboard, skills.

### S2 - Remember

Purpose: the memory and its doors: agent identities and tokens, isolated project scopes
plus one built-in shared scope (readable by all projects; shared-scope writes controlled
per agent/commander), facts, decisions and events with source and time, note-shaped
records (stable identity, source path, links), commander locks on curated memory items
(set via commander CLI/API; S5 adds dashboard buttons), search, the MCP server, the
`yuzmemory` command, the secret guard, and untrusted-data marking on everything recalled.

Exit state: agents save and recall across sessions and projects (including shared scope
readable from any project); every update keeps prior versions in history;
commander-locked memory items reject explicit agent edits and archives; recalled text in
tool output is marked untrusted; a secret is rejected; search survives odd input and
works without any model; a web agent via `yuzmemory` CLI saves an item and finds it.

Exit proof: agent A saves a fact, a decision, an event, a note-shaped record (identity,
source path, links), and a shared-scope rule; agent B (other token) finds project items
with source, reads back the note-shaped record with identity, source path and links
intact, and reads the shared rule from another project; an update keeps the old version;
a cross-project read of project-only data is refused; a commander-locked memory item
rejects an explicit agent edit or archive; a secret is rejected; odd search input does
not crash; restart keeps everything; a web-agent `yuzmemory` CLI smoke saves a record and
finds it; recalled output carries the untrusted marker; a scan of the logs finds no token
or secret; an agent without shared-scope write access is refused a shared-scope write.

Hands to S3: a working memory and its doors. No hot context, handoff or plugin yet.

Not in this phase: hot context, handoff, OpenCode plugin, dashboard, skills, tidy.

### S3 - Start warm

Purpose: what a session starts with: hot context (pinned items and the project handoff)
with a hard size cap and fullness meter, and one active handoff per project and task
(replaced each session while keeping prior versions in history; several agents on several
projects and tasks without collisions, one writer). Delivered through the MCP server and
the `yuzmemory` command. Save calls accept an optional pin flag: a pinned item joins hot
context at once (in Manual, from S6, on approval) and the cap still applies; every other
saved item reaches agents through per-turn auto-recall (S4).

Exit state: a fresh session on any agent opens with the project handoff and the pinned
facts; hot context stays under its hard size cap and reports fullness (unpinning moves
stale items back to normal detail memory or archive with history intact); replacing a
handoff keeps the previous version in history; two projects and tasks run in parallel
without a lost write; hot context in tool output is marked untrusted; a web agent via
`yuzmemory` CLI loads hot context and saves an item.

Exit proof: a fresh session opens with the handoff and hot context showing its fullness
meter; replacing a handoff preserves the previous handoff version in history; pushing hot
items past the cap is enforced without losing history; unpinning a stale item returns it
to normal memory with history kept; two projects in parallel, no write lost; a web-agent
`yuzmemory` CLI smoke loads hot context and saves a record; hot context carries the
untrusted marker; a pinned item appears in a fresh session's hot context and an unpinned
one does not.

Hands to S4: a warm session start through MCP and CLI. No per-turn push yet.

Not in this phase: OpenCode plugin, dashboard, skills, tidy.

### S4 - Push

Purpose: the habit on the local agent: the OpenCode V2 plugin delivering hot context at
session start and bounded per-turn keyword auto-recall across project and shared scope
(capped, silent on small talk, pausable globally or per project via API/CLI before S5 adds
dashboard toggles, fail-open, untrusted-data framing; following the behavior
`obsidian-bridge` proved, through yuzmemory's own plugin and search).

Exit state: on OpenCode, a fresh session starts with the handoff and automatically
receives top bounded keyword matches from deeper memory on topic prompts with zero manual
search tool calls, injects zero cold recall on small talk, honors the pause toggle, and
fails open if the service is stopped; auto-recall blocks are marked untrusted.

Exit proof: a fresh OpenCode session answers a memory-only topic question from per-turn
auto-recall with zero search tool calls, stays quiet on a trivial prompt, skips recall when
paused (globally and per project), and remains usable when the service is stopped
(fail-open); the auto-recall block carries the untrusted marker; and a fact saved
unpinned by another agent is delivered by auto-recall on a relevant prompt.

Hands to S5: memory that arrives on its own. No window yet.

Not in this phase: dashboard, skills, tidy, the web-agent bootstrap hook (O14).

### S5 - Review

Purpose: the commander's window: what changed in plain words as a chronological timeline,
memory browse and search (including project vs. shared scope) with source and history,
lock/unlock controls on curated memory items, a "Test recall" preview box on the Memory
screen, agents and projects (with shared-scope write permissions and per-project
auto-recall toggle), health and backup (with hot-tier fullness and global auto-recall
pause toggle), undoable corrections (edits, archives, unpins), and permanent owner
hard-delete with confirmation.

Exit state: the dashboard on `127.0.0.1:6699` shows what agents did in chronological
order; non-delete corrections (edits, archives, unpins) are undoable while owner
hard-delete is permanent (with confirmation) and removes the item from search; the Memory
screen lets the commander lock/unlock items and run "Test recall" to inspect exact hot and
cold snippets with scores; global and per-project auto-recall toggles work; agent tokens
can be created and revoked.

Exit proof: open the dashboard and read what agents did in chronological order; search and
filter by scope; edit (new version) and undo; archive and undo; lock a rule and verify an
agent edit is refused; run "Test recall" on a sample prompt and see expected hot/cold
snippets with scores; toggle auto-recall off and confirm recall pauses, then toggle back
on; confirm and perform an owner hard-delete (permanently gone from search); revoke an
agent and its next call is refused; press Backup now.

Hands to S6: a reviewable, controllable system. No skills yet.

Not in this phase: skills, Auto/Manual switch, tidy.

### S6 - Learn

Purpose: the learning loop: skills with versions, outcomes, and commander locks (blocking
Auto, tidy, and explicit agent edits/archives), lightweight skill index in hot context
(names + one-line triggers; full steps loaded on demand), the Auto/Manual switch, the
Inbox (showing a chronological learning timeline in Auto), duplicate flags, the Skills screen (each skill's versions, worked and failed
counts, lock/unlock, retire with undo, and approve a new version in Manual), and the
playbook that tells agents when to save, recall, pin (only what every session needs) and hand off, and tells web agents to recall when a new topic starts.

Exit state: agents save skills after a task, record worked or failed, and after a failure
report an agent proposes version 2, which goes live in Auto and waits in Manual; learned items go live at once in the Inbox learning timeline (Auto) or
wait in the Inbox (Manual); commander-locked skills and memory rules reject Auto edits and
explicit agent edits or archives; the commander sees them; a fresh session sees only skill names and
one-line triggers in its hot context while full steps load on demand; both OpenCode and a
web agent (via `yuzmemory` CLI) complete a live wiring check (the web-agent check is an agent-run script).

Exit proof: a mock task is run twice. Run 1 hits a known problem and saves a skill; run 2,
a different agent in a new session, finds the skill and avoids the problem. After a failure
report an agent proposes version 2; in Auto it goes live and in Manual it waits. In Auto the item goes live in the Inbox learning timeline and
can be undone; a commander-locked skill and a commander-locked memory rule both reject
Auto edits and explicit agent edits or archives; in Manual it waits for approval, and a rejected item never goes live. The Skills screen
shows each skill's versions and worked/failed counts, locks and unlocks it, retires it
with undo, and approves a new version in Manual. A duplicate is
flagged. A fresh session opens with the handoff and lightweight skill index (names +
one-line triggers, not full steps) without a search. Real client wiring proof passes: one
line for OpenCode (hot load + auto-recall + unprompted save) and one line for a web agent
via `yuzmemory` CLI (an agent-run script: hot load + save, proving the command path; the commander's real
web sessions are checked from the logs during the real-use week).

Hands to S7: a learning loop with accumulating work data.

Not in this phase: tidy, vault absorption.

### S7 - Tidy

Purpose: keep the memory clean: find duplicates and stale items, merge and archive them
with history, unpin stale hot items when hot-tier space runs low, respect commander locks
on both skills and memory items, Auto applies with undo, Manual proposes them.

Exit state: duplicates are detected; a merge keeps one record and its history; stale hot
items unpin back to normal detail memory or archive with undo when space runs low;
commander-locked skills and memory items are left untouched by tidy; an archive is
reversible; proposals appear in Manual; history is never lost.

Exit proof: seeded duplicates are found; a merge keeps one record plus history; a stale
item is archived and undone; a stale hot item is unpinned under cap pressure with history
kept and undone; a commander-locked skill and a commander-locked memory item are both
skipped by tidy; a merge is undone with history intact; in Manual a merge proposal is
approved and applied; the switch behaves in both modes.

Hands to S8: clean data and the merge/archive semantics the import can reuse.

Not in this phase: vault import, packaging.

### S8 - Absorb and ship

Purpose: the vault moves in and the product ships: import with identity, source path and
links, vault exclusion filter (`08-sessions/`, `01-law/21-AGENTS.md`, folder `README.md`
stubs, `.obsidian/`, `.trash/`), global vault rules and machine facts routed to the shared
scope, parity (including shared-scope visibility and OpenCode per-turn auto-recall over
imported notes), repointing both OpenCode global rules and web-agent PC-agent bootstrap
pointers (`agent_bootstrap` / `memory.md`), retirement of both the temporary
`obsidian-bridge` and the vault; one-command setup; docs; the final scenario (including
real OpenCode and web-agent CLI wiring lines).

The final scenario is the "Definition of done for v1.0" section of `00-goal.md` (the
Manual run, the Auto run, real client wiring, the in-both-modes checks, and absorption),
run from a clean clone. This file does not restate it; if the two ever differ, the goal
wins.

After the final scenario passes, the real-use check in `00-goal.md` runs on about one week
of the commander's real work. It is the last gate of S8: it shows whether the agents
actually improve with use, which staged tests cannot show. Agents run it and report plain
pass or fail; its pass criteria and numbers are fixed in `00-goal.md` (approved 2026-12-18).

Exit state: imported vault notes are searchable, linked, free of excluded transcript/stub
noise, and recalled automatically on OpenCode turns across projects; both OpenCode global
rules and web-agent PC-agent bootstrap pointers point at yuzmemory; the temporary
`obsidian-bridge` is removed and the vault is read-only; a fresh clone is set up with one
command; the final scenario passes once on Auto and once on Manual; the real-use check
passes.

Exit proof: excluded paths (`08-sessions/`, `01-law/21-AGENTS.md`, `README.md`,
`.obsidian/`, `.trash/`) are verified absent after import; a sample of vault notes passes
the parity check (identity, source path, links, search, shared-scope visibility, and
OpenCode per-turn auto-recall with zero search tool calls); the full import follows,
matching the expected non-excluded vault note count while skipping and reporting any note
that trips the secret guard (Invariant 2) without aborting or storing secrets;
OpenCode global rules and web-agent PC-agent bootstrap pointers are repointed: a fresh
OpenCode session loads yuzmemory hot context with zero vault reads in the logs, and the
repointed web-agent `AGENT_RULES.md` and `memory.md` no longer instruct vault reads and
point at `yuzmemory`;
`obsidian-bridge` is retired and the vault goes read-only (kept intact on disk throughout
the 7-day trial so rollback is simply re-pointing rules and re-enabling vault writes if
the trial fails); a fresh clone runs one command
and the final scenario passes both modes (including real OpenCode and web-agent CLI wiring
lines); after that, the real-use check passes on about one week of real work.

Hands to: nothing. The goal is achieved.

Not in this phase: nothing after it.

## Handoffs (the contract every checkpoint and todo inherits)

- S1 -> S2: a running store, a single data-access layer (the only code that touches the
  database), migrations, health, backup and restore, and a green test harness. S2 adds
  memory, not infrastructure.
- S2 -> S3: agents, isolated project scopes plus one built-in shared scope, records with
  source, time, history, note identity and commander locks, search, MCP and CLI, secret
  guard, untrusted tool output. S3 adds a warm start, not storage.
- S3 -> S4: capped hot context with fullness meter and unpinning, versioned handoff per
  project and task, both delivered through MCP and CLI. S4 adds per-turn push, not new
  hot data.
- S4 -> S5: the OpenCode V2 plugin delivering hot context plus bounded per-turn keyword
  auto-recall (silent on small talk, pausable, fail-open, untrusted framing). S5 adds the
  window, not delivery.
- S5 -> S6: a reviewable system with chronological timeline, scope filtering, lock/unlock
  controls, Memory "Test recall" preview, auto-recall pause toggles, undoable edits and
  archives, permanent confirmed owner hard-delete, and token control. S6 adds skills and
  the switch, not visibility.
- S6 -> S7: skills with outcomes and commander locks (blocking Auto, tidy, and explicit
  agent edits on skills and memory rules), lightweight skill index in hot context,
  Auto/Manual, Inbox timeline, playbook, proven OpenCode and web-agent CLI wiring, and
  accumulating work data. S7 adds cleanliness, not learning.
- S7 -> S8: duplicate detection, lock-respecting merge and archive with undo, hot-tier
  unpinning under cap pressure, and clean data. S8 adds the filtered vault import,
  repointing, and release, not new memory semantics.

Each checkpoint's last todo must produce the handoff; the next phase's first todo consumes it.
If a handoff needs a decision that is not in this file, it goes to the commander before
the checkpoint starts.

## Goal coverage (the maturity test)

Every line of `00-goal.md` must land in a phase and a proof.

| Goal line | Phase | Proof |
|---|---|---|
| Ability 1 - save/recall with source, time, history; project scopes + shared scope | S2, S5 | A saves project + shared items; B reads project items (own scope) and shared rule (cross-project); cross-project read of project-only data refused; update keeps old version |
| Ability 2 - hot tier (hard size cap + fullness meter) and detail | S3, S5, S7 | Session start shows capped hot context + fullness meter; cap enforced without history loss; Health shows fullness; Memory screen reads detail |
| Ability 3 - versioned active handoff per project and task; parallel agents; one writer | S3 | Active handoff replaced while prior version stays in history; two projects in parallel; no write lost |
| Ability 4 - skills (lightweight hot index, versions, outcomes) + commander lock on skills & memory rules | S2, S5, S6 | Hot context carries names + one-line triggers; full steps load on demand; after a failure report an agent proposes version 2; outcomes recorded; Skills screen shows versions and worked/failed counts, locks, retires with undo; locked skill and locked memory rule reject Auto, tidy, and explicit agent edits |
| Ability 5 - Auto/Manual with Inbox timeline and undo | S5, S6 | Auto live in chronological Inbox timeline and undone; Manual approve and reject |
| Ability 6 - tidy duplicates and stale items (lock-safe on skills & memories, unpins stale hot items) | S7 | Duplicate merged; stale archived; stale hot item unpinned under cap pressure; locked skill and locked memory item skipped; undo |
| Ability 7 - local and safe (undoable corrections, permanent confirmed owner hard-delete) | S1, S2, S5 | Offline start; secret rejected; edits/archives undo cleanly; confirmed owner hard-delete permanently gone from search; backup restores |
| Ability 8 - the habit (hot push + OpenCode per-turn keyword auto-recall + pause toggle + real client wiring) | S3, S4, S5, S6 | Fresh OpenCode session opens with handoff, answers topic prompt from per-turn auto-recall with zero search tool calls, stays quiet on small talk, honors pause toggle, fails open, and saves unprompted; scripted web-agent `yuzmemory` CLI run proves the command path (hot load + save), with real web sessions checked from logs in the real-use week; Memory "Test recall" preview shows snippets & scores |
| Ability 9 - absorption at the end (filtered import, shared scope, web + OpenCode repointing) | S8 | Excluded vault paths skipped; global rules in shared scope; parity (including auto-recall) passes; OpenCode rules + web-agent PC-agent bootstrap repointed (fresh OpenCode session shows zero vault reads in logs; repointed `AGENT_RULES.md` and `memory.md` point at `yuzmemory`, not the vault); `obsidian-bridge` retired; vault read-only |
| Ability 10 - note-shaped records | S2, S8 | Record keeps identity, path and links; import preserves them |
| Invariant 1 - local only | S1 | Binds loopback only |
| Invariant 2 - no secrets stored | S2 | Secret write rejected; logs redacted |
| Invariant 3 - history kept (including handoff replacements) | S2, S3 | Every update and handoff replacement adds a version |
| Invariant 4 - delete is real (confirmed permanent) vs. undoable non-delete corrections | S2, S5 | Owner hard-delete requires confirmation and removes record + search entry permanently; edits/archives/merges/unpins undo cleanly |
| Invariant 5 - agent and time on every write | S2 | Every write shows agent and time |
| Invariant 6 - Auto/Manual switch + commander lock blocks all agent edits | S2, S6, S7 | Both modes proven; locked skills and memory items reject Auto, tidy, and explicit agent edits until unlocked by commander |
| Invariant 7 - recalled text is data (tools + plugin auto-recall) | S2, S3, S4 | Tool output and auto-recall plugin blocks mark text as untrusted |
| Invariant 8 - search never crashes; no model | S2 | Odd input; keyword only |
| Invariant 9 - works offline after setup | S1, S8 | Network-off start; fresh clone one command |
| D1 - SQLite behind one data-access layer | S1 | Boundary check finds no database access or SQL outside the layer |
| Invariant 10 - note identity, path and links | S2, S8 | Stored from S2; preserved by the import |
| Invariant 11 - vault interim, then retired after OpenCode + web-agent repointing | S8 | Read-only only after parity and after both OpenCode global rules and web-agent bootstrap pointers are repointed |
| DoD - Manual scenario | S6, S8 | Full scenario passes on Manual |
| DoD - Auto scenario (timeline + commander locks) | S6, S8 | Full scenario passes on Auto; Inbox timeline shows live items; locked skill and memory rule reject Auto, tidy, and explicit agent edits |
| DoD - Real client wiring (OpenCode + web agent CLI) | S3, S4, S6, S8 | OpenCode live session (hot + auto-recall + unprompted save) and scripted web-agent `yuzmemory` CLI run (hot + save, proving the command path); real web sessions checked from logs in the real-use week |
| DoD - hot cap, skill index, shared scope, auto-recall, Test recall, pause toggle, hard-delete vs. undo, safety | S3, S4, S5, S6, S7 | Every check passes across both modes |
| DoD - absorption | S8 | Exclusion filter verified, shared scope populated, sample parity (including auto-recall), full import, OpenCode + web-agent repointing, `obsidian-bridge` and vault retirement |
| DoD - Real-use check | S8 | 7-day real-work trial: 3/3 fresh warm starts from handoff with no re-explaining (at least 1 a real web-agent session judged from logs); at least 5 unprompted saves; at least 3 reuses (1 by a different agent); at least 15/20 sampled auto-recalls relevant and none on small talk; hot tier never over cap and 0 manual repairs |

## Rules for the phases

1. The order is fixed. A phase starts only after the previous exit proof passes.
2. Each phase ends with an exit proof that agents run and report in plain pass or fail,
   with the evidence kept. The commander can re-run it at any time but is never required
   to. Pass criteria are written before the build starts.
3. The plan is fully expanded into checkpoints and todos before any build task starts.
4. No research, compare or explore tasks. An unknown becomes a probe task with a default
   and a fallback.
5. A change to a phase boundary, a goal line or a handoff is a plan change: record it for
   the commander; do not edit this file.

## Optional add-ons (outside v1.0, detail written only when needed)

Each add-on is independent and sits inside the goal's optional scope (D11). None is on by
default and none may break an invariant. Build one only when its trigger is true. Each
needs its own demo script and a vault decision row before it starts. Dependencies name the
phase that must have passed.

| ID | Add-on | Trigger (when to build) | Depends on | Done when |
|---|---|---|---|---|
| O1 | Dedicated remote MCP (streamable HTTP) so Gemini, ChatGPT and Claude Web get native tools instead of `yuzmemory` via the PC agent. Service stays on loopback; Tailscale Serve/Funnel sits in front; per-agent token | The command route proves clumsy for web agents | S6, and O10 first | Each web client lists the tools and completes a save and a search. Auth style per client verified (some web connectors only support OAuth or an unguessable URL) |
| O2 | Meaning-based search: provider adapter (local Ollama-compatible default, OpenAI-compatible only by explicit config), embeddings stored per memory and model, rank fusion with keyword, held-out eval set with frozen thresholds, automatic fallback to keyword | Real data shows keyword search missing things | S2 | Eval thresholds met; provider outage loses nothing; keyword search keeps working |
| O3 | Graph view: entities and links tables, bounded recursive traversal in SQLite, entity resolution by name and alias, Graph screen with a table fallback | You want to explore relationships | S6 | Seeded project returns expected entities, edges and evidence; depth and node limits enforced |
| O4 | Smart recall routing: upgrade v1.0 plain keyword per-turn auto-recall to pick sources by intent (task, history, procedure, entity) and pack results into a size budget with reasons | Context bundles from plain keyword auto-recall feel too big or off-target | S6 (O2 helps) | Each intent picks the expected sources; bundle fits budget; beats plain keyword auto-recall on a held-out task set |
| O5 | Skill export and import as `SKILL.md` folders (for example OpenCode's skills folder) | You want approved skills usable without MCP | S6 | Approved skill appears as a valid `SKILL.md` in a chosen folder; import round-trips |
| O6 | Tidy scheduler: per-user Windows Task Scheduler weekly run (no admin). Intentionally creates proposals only—even when the global switch is on Auto—so unattended background runs never mutate memory silently | Manual tidy is forgotten | S7 | Task exists, runs, and only creates proposals regardless of the Auto/Manual switch |
| O7 | Memory bundle export and import (JSON), restore-to-copy button | You want portable copies | S2 | Export then import into an empty database gives identical counts and checksums |
| O8 | Browser end-to-end tests of the dashboard with Playwright (Chromium or Edge in an isolated profile) | UI regressions start to appear | S5 | Critical flows pass against the real backend |
| O9 | Graphiti and Neo4j adapter for the graph | O3 is not enough | O3 | Passes the same graph contract tests; off by default; never uses a cloud model implicitly |
| O10 | Hardening suite: permission fuzzing, injection fixtures (including prompt injection stored in memory), secret-leak scans of logs and exports, loopback exposure scan, fault injection (db locked, disk full, killed mid-write), upgrade rehearsal with data | Before O1 or any non-PC access, or before relying on it for something important | S6 | All suites green; exposure scan shows loopback only; no secrets in logs, exports or git |
| O11 | PostgreSQL backend swap (pgvector for O2) | Multiple writer processes or very large data | S8 | Contract tests pass on both backends; migration tool moves data |
| O12 | More MCP hosts: Cursor, VS Code, others, each with a smoke test | You start using them | S2 | Each host lists the tools and completes a save and a search |
| O13 | Markdown mirror / Obsidian-compatible vault export: export YuzMemory records back to plain `.md` files preserving stable identity, source path, and links as a human-browsable backup after vault retirement | You want a plain-text browsable mirror in Obsidian or offline archive beyond JSON (O7) | S8 | Export writes readable `.md` files with intact paths and links; round-trip sample matches record counts and text |
| O14 | Native PC-agent auto-recall hook: `gemini-pc-agent` automatically injects `yuzmemory` hot context (and optional bounded keyword recall) inside `agent_bootstrap` so Gemini/Claude Web start warm without calling `yuzmemory` manually | Web agents frequently skip or delay running `yuzmemory` at session start | S3 | Fresh web-agent `agent_bootstrap` returns `yuzmemory` hot context marked untrusted and fails open if yuzmemory is stopped |
