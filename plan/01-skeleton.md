# YuzMemory - Skeleton (phases)

Status: LOCKED together with `00-goal.md`. Only the commander changes this file.
Rewritten 2026-12-16 as a phase map: the end of the final phase is the goal achieved.
Steps and todo lists are the next layers; this file owns the phases and their handoffs.

Goal (from `00-goal.md`): agents learn across sessions through a shared local memory that
the commander controls, and at the end the Obsidian vault is absorbed so it can retire.

## How the plan is layered

1. Goal - what is built and why (`00-goal.md`, locked).
2. Phases - the product states that reach the goal (this file, locked).
3. Steps - each phase broken into steps that end in a provable state (`steps\`, later).
4. Todos - each step broken into one-action tasks an agent runs without deciding (`steps\`,
   later).

The plan is finished before the build starts: all phases, then all steps, then all todos.
No code is written while the plan still has an open decision. Planning is the project
already running, not a preamble.

## What a phase is

A phase is a product state, not a work package. It is done when the state exists and its
proof passes. The next phase may assume exactly what the previous phase handed over, and
nothing more.

## Why this order

To absorb the vault (S6), the data must be tidy (S5). To tidy it, agents must have learned
and produced data (S4). To review learning, the commander needs the window (S3). To have
anything to review, agents must save and recall (S2). To save safely, the service must run
and keep backups (S1). Each phase is the smallest state the next one can stand on.

## The phases

### S1 - Foundation

Purpose: one local REST service on `127.0.0.1:6699` that can be trusted with data: start,
stop, restart, health, migrations, backup and restore, and a test harness.

Exit state: the service answers on loopback with an empty database, survives a restart,
and recovers from a backup.

Exit proof: start with the network off and see health; stop and start, data still there;
back up, restore into a scratch copy, counts match; the test harness is green.

Hands to S2: a running store and a harness. No memory semantics yet.

Not in this phase: memory, agents, dashboard, skills.

### S2 - Remember

Purpose: the memory and its doors: agent identities and tokens, projects, facts, decisions
and events with source and time, search, hot context, one handoff per project and task,
the MCP server, the `yuzmemory` command, the secret guard, and session-start push.

Exit state: agents save and recall across sessions and projects; updates keep history;
the handoff is overwritten each session; recalled text is marked untrusted; a secret is
rejected; a fresh session starts with the handoff without searching for it.

Exit proof: agent A saves a fact, a decision and an event; agent B (other token) finds
them with source; an update keeps the old version; a cross-project read is refused; a
secret is rejected; restart keeps everything; the handoff is overwritten; a fresh session
opens with the handoff and hot context.

Hands to S3: a working memory and its doors. No window, no learning yet.

Not in this phase: dashboard, skills, tidy.

### S3 - Review

Purpose: the commander's window: what changed in plain words, memory browse and search
with source and history, agents and projects, health and backup, correction actions with
undo.

Exit state: the dashboard on `127.0.0.1:6699` shows what agents did; every correction is
undoable; agent tokens can be created and revoked.

Exit proof: open the dashboard and read what agents did; search, edit (new version),
delete (gone from search); undo one change; revoke an agent and its next call is refused;
press Backup now.

Hands to S4: a reviewable, controllable system. No skills yet.

Not in this phase: skills, Auto/Manual switch, tidy.

### S4 - Learn

Purpose: the learning loop: skills with versions and outcomes, the Auto/Manual switch,
the Inbox, duplicate flags, and the playbook that tells agents when to save, recall and
hand off.

Exit state: agents save skills after a task, record worked or failed, and a failure
creates version 2; learned items go live at once (Auto) or wait in the Inbox (Manual);
the commander sees them; a fresh session sees the skill list in its hot context.

Exit proof: a mock task is run twice. Run 1 hits a known problem and saves a skill; run 2,
a different agent in a new session, finds the skill and avoids the problem. A failure
report creates version 2. In Auto the item goes live and can be undone; in Manual it waits
for approval. A duplicate is flagged. A fresh session opens with the handoff and skill
list without a search.

Hands to S5: a learning loop with accumulating work data.

Not in this phase: tidy, vault absorption.

### S5 - Tidy

Purpose: keep the memory clean: find duplicates and stale items, merge and archive them
with history, Auto applies with undo, Manual proposes them.

Exit state: duplicates are detected; a merge keeps one record and its history; an archive
is reversible; proposals appear in Manual; history is never lost.

Exit proof: seeded duplicates are found; a merge keeps one record plus history; a stale
item is archived and undone; the switch behaves in both modes.

Hands to S6: clean data and the merge/archive semantics the import can reuse.

Not in this phase: vault import, packaging.

### S6 - Absorb and ship

Purpose: the vault moves in and the product ships: import with identity, source path and
links, parity, the rules repointed, retirement; one-command setup; docs; the final
scenario.

Exit state: vault notes are searchable and linked; the global rules point at yuzmemory;
the vault is read-only; a fresh clone is set up with one command; the final scenario passes
once on Auto and once on Manual.

Exit proof: a sample of vault notes passes the parity check; the full import follows; the
rules are repointed; the vault goes read-only; a fresh clone runs one command and the
final scenario passes both modes.

Hands to: nothing. The goal is achieved.

Not in this phase: nothing after it.

## Handoffs (the contract every step and todo inherits)

- S1 -> S2: a running store, migrations, health, backup and restore, and a green test
  harness. S2 adds memory, not infrastructure.
- S2 -> S3: agents, projects, records with source, time and history, search, handoff, hot
  context, MCP and CLI, secret guard, untrusted output, session-start push. S3 adds the
  window, not storage.
- S3 -> S4: a reviewable system with undo and token control. S4 adds skills and the
  switch, not visibility.
- S4 -> S5: skills with outcomes, Auto/Manual, Inbox, playbook, and accumulating work
  data. S5 adds cleanliness, not learning.
- S5 -> S6: duplicate detection, merge and archive with undo, and clean data. S6 adds the
  import and the release, not new memory semantics.

Each step's last todo must produce the handoff; the next phase's first todo consumes it.
If a handoff needs a decision that is not in this file, it goes to the commander before
the step starts.

## Goal coverage (the maturity test)

Every line of `00-goal.md` must land in a phase and a proof.

| Goal line | Phase | Proof |
|---|---|---|
| Ability 1 - save and recall with source and time; update keeps history | S2 | A saves; B finds with source; update keeps the old version |
| Ability 2 - hot tier and detail | S2, S3 | Session start shows hot context; Memory screen reads detail |
| Ability 3 - handoff per project and task; parallel agents; one writer | S2 | Handoff overwritten; two projects in parallel; no write lost |
| Ability 4 - skills with versions and outcomes | S4 | Failure creates version 2; outcomes recorded |
| Ability 5 - Auto/Manual with Inbox and undo | S4 | Auto live and undone; Manual approve and reject |
| Ability 6 - tidy duplicates and stale items | S5 | Duplicate merged; stale archived; undo |
| Ability 7 - local and safe | S1, S2, S3 | Offline start; secret rejected; delete gone from search; backup restores |
| Ability 8 - the habit (push, not search) | S2, S4 | Fresh session opens with the handoff, no reminder |
| Ability 9 - absorption at the end | S6 | Vault parity, rules repointed, read-only |
| Ability 10 - note-shaped records | S2, S6 | Record keeps identity, path and links; import preserves them |
| Invariant 1 - local only | S1 | Binds loopback only |
| Invariant 2 - no secrets stored | S2 | Secret write rejected; logs redacted |
| Invariant 3 - history kept | S2 | An update adds a version |
| Invariant 4 - delete is real | S2, S3 | Record and search entry removed |
| Invariant 5 - agent and time on every write | S2 | Every write shows agent and time |
| Invariant 6 - Auto/Manual switch | S4 | Both modes proven |
| Invariant 7 - recalled text is data | S2 | Tool output marks it untrusted |
| Invariant 8 - search never crashes; no model | S2 | Odd input; keyword only |
| Invariant 9 - works offline after setup | S1, S6 | Network-off start; fresh clone one command |
| Invariant 10 - note identity, path and links | S2, S6 | Stored from S2; preserved by the import |
| Invariant 11 - vault interim, then retired | S6 | Read-only after parity; rules repointed |
| DoD - Manual scenario | S4, S6 | Full scenario passes on Manual |
| DoD - Auto scenario | S4, S6 | Full scenario passes on Auto |
| DoD - duplicate, secret, restart, backup | S2, S5 | Each check passes |
| DoD - absorption | S6 | Sample parity, full import, retirement |

## Rules for the phases

1. The order is fixed. A phase starts only after the previous exit proof passes.
2. Each phase ends in a demo the commander runs.
3. The plan is fully expanded into steps and todos before any build task starts.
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
| O1 | Dedicated remote MCP (streamable HTTP) so Gemini, ChatGPT and Claude Web get native tools instead of `yuzmemory` via the PC agent. Service stays on loopback; Tailscale Serve/Funnel sits in front; per-agent token | The command route proves clumsy for web agents | S4, and O10 first | Each web client lists the tools and completes a save and a search. Auth style per client verified (some web connectors only support OAuth or an unguessable URL) |
| O2 | Meaning-based search: provider adapter (local Ollama-compatible default, OpenAI-compatible only by explicit config), embeddings stored per memory and model, rank fusion with keyword, held-out eval set with frozen thresholds, automatic fallback to keyword | Real data shows keyword search missing things | S2 | Eval thresholds met; provider outage loses nothing; keyword search keeps working |
| O3 | Graph view: entities and links tables, bounded recursive traversal in SQLite, entity resolution by name and alias, Graph screen with a table fallback | You want to explore relationships | S4 | Seeded project returns expected entities, edges and evidence; depth and node limits enforced |
| O4 | Smart recall routing: pick sources by intent (task, history, procedure, entity), pack results into a size budget with reasons | Context bundles feel too big or off-target | S4 (O2 helps) | Each intent picks the expected sources; bundle fits budget; beats plain search on a held-out task set |
| O5 | Skill export and import as `SKILL.md` folders (for example OpenCode's skills folder) | You want approved skills usable without MCP | S4 | Approved skill appears as a valid `SKILL.md` in a chosen folder; import round-trips |
| O6 | Tidy scheduler: per-user Windows Task Scheduler weekly run (no admin) | Manual tidy is forgotten | S5 | Task exists, runs, and only creates proposals |
| O7 | Memory bundle export and import (JSON), restore-to-copy button | You want portable copies | S2 | Export then import into an empty database gives identical counts and checksums |
| O8 | Browser end-to-end tests of the dashboard with Playwright (Chromium or Edge in an isolated profile) | UI regressions start to appear | S3 | Critical flows pass against the real backend |
| O9 | Graphiti and Neo4j adapter for the graph | O3 is not enough | O3 | Passes the same graph contract tests; off by default; never uses a cloud model implicitly |
| O10 | Hardening suite: permission fuzzing, injection fixtures (including prompt injection stored in memory), secret-leak scans of logs and exports, loopback exposure scan, fault injection (db locked, disk full, killed mid-write), upgrade rehearsal with data | Before O1 or any non-PC access, or before relying on it for something important | S4 | All suites green; exposure scan shows loopback only; no secrets in logs, exports or git |
| O11 | PostgreSQL backend swap (pgvector for O2) | Multiple writer processes or very large data | S6 | Contract tests pass on both backends; migration tool moves data |
| O12 | More MCP hosts: Cursor, VS Code, others, each with a smoke test | You start using them | S2 | Each host lists the tools and completes a save and a search |

