# HANDOFF - YuzMemory

The project's handoff. **Overwrite this file; do not append to it.** Whoever finishes a
chunk of work rewrites it, so the next session - different chat, different agent,
different day - knows what to do without the commander explaining.

The vault at `C:\Apps\obsidian\vault` holds memory and engineering law. Its `05-now.md`
is the VAULT's handoff, not this project's. Read this file for what yuzmemory is doing;
read the vault for how to work and who the commander is.

_Last updated: 2026-12-16 by OpenCode (local session)_

## Product in one line

A shared brain for the commander's agents (OpenCode local; Gemini, GPT, Claude on the web
through the PC agent MCP) on this PC. Agents save and recall memory and skills so they
improve with use; the commander reviews from a web dashboard at `http://127.0.0.1:6699`.
Command and tool name: `yuzmemory`.

Current job: the PLAN, not the app. He invests heavily in planning and has not approved
any build proposal because he knows something is still missing. Read the real plan files
before answering about the plan; never guess. Who he is and how to work with him: vault
`06-operator.md`.

## ROLES (the commander's words, most important rule right now)

- The commander sets the GOAL. It is done (`plan\00-goal.md`, read-only).
- Claude designs the SKELETON: the phases, where the end of the last phase = goal
  achieved. Every technical choice in it is Claude's to make and to write down.
  **Never ask the commander to decide technical things.** Only product behavior is
  his, and the goal already holds it.
- A DIFFERENT agent reviews whether the phases really reach the goal.
- Only after that review passes does the skeleton expand into `steps\` and
  `steps-detailed\`. Writing those is NOT Claude's job.

## OPERATING MODEL (commander's words)

yuzmemory is used by AGENTS. Agents load it, write it and operate it (save, update,
tidy, maintain). The commander does NOT touch the database or the data. He opens the
dashboard to READ and REVIEW, and steps in when something looks wrong. Consequences
Claude drew (to be written into the skeleton): dashboard is a window first;
everything it can do an agent can do through the tools; every agent action leaves a
reviewable trace with undo; the system runs unattended; several agents writing at
once is the normal load.

## In flight

- Nothing is being written right now. Locked `01-skeleton.md` is the OLD skeleton
  (Inbox wording, Command phase). `plan\01-skeleton-proposal.md` is Claude's earlier
  proposal built on the operating model; it will be replaced by a clean rewrite
  (see Next).
- Build has NOT started: no source code. `plan\` is the single source of truth. The
  old P0-P13 plan sits at `docs\legacy-plan\` and is NOT a reference: do not read or
  follow it.

## Current file tree

As last verified 2026-12-15 by Claude Web. **Not re-checked on 2026-12-16** - confirm
with a real listing before relying on it.

```
C:\Apps\yuzmemory\
  AGENTS.md  HANDOFF.md  .git\  .opencode\  assets\  .agents-temp\  desktop.ini
  docs\legacy-plan\          old plan, to be removed after the new skeleton is approved
  plan\
    README.md
    00-goal.md               LOCKED (updated 2026-12-15, Auto/Manual)
    01-skeleton.md           LOCKED, OLD
    01-skeleton-proposal.md  earlier proposal, to be replaced by the clean rewrite
    02-protocol.md           build rules, written for the old one-file-of-rows model
    _draft\steps\            S1..S5 raw drafts, not binding
```

No `src`, `scripts`, `data`, `docs\journal.md` yet.

## Target tree of the plan

```
plan\
  README.md
  00-goal.md              LOCKED: the commander's goal
  01-skeleton.md          LOCKED: the new skeleton (Claude), after the reviewer passes it
  02-protocol.md          build rules, rewritten for the layers
  steps\                  per phase: chained checkpoints (written AFTER the review, not by Claude by default)
  steps-detailed\         several todo lists per checkpoint, e.g. S1\C1\todo-1-....md
```

Gone after approval: `_draft\`, `docs\legacy-plan\`, the proposal file, every
old-plan pointer (AGENTS.md, vault, hot memory); the last old commit gets a tag. Not
yet shown anywhere: the target folder tree of the APP itself (decide in the skeleton
or first checkpoint, before code).

## Decisions status

- D1 SQLite + FTS5: not decided by the commander, does not block the skeleton. It is
  Claude's technical choice inside the skeleton (Claude's view: SQLite while only the
  service writes). D2 server-rendered dashboard and D3 keyword search first:
  approved. D8 Auto/Manual: approved, default Auto.
- Settled: port 6699 on 127.0.0.1; command `yuzmemory`; add-ons O1-O12 live in the
  skeleton; protocol is in the plan; ids S1-S5 (working choice).
- Answered earlier: handoff key = project + task; the build stops at the end of every
  detailed todo list (Claude's reading of his words).
- Resolved 2026-12-16: Yuzskill no longer exists - its surviving content is vault
  notes `12` and `13`. It is not "baked into yuzmemory later"; it was dissolved now.

## Next

1. On the commander's word, Claude clean-rewrites the skeleton: a table mapping EVERY
   goal line (abilities 1-7, invariants 1-9, definition of done, who uses it) to the
   phase and proof that deliver it; Auto and Manual both proven; the end of the last
   phase = goal achieved; proposal extras the goal does not need are dropped or
   become add-ons; all technical choices stated by Claude.
2. A different agent reviews the skeleton against the goal. Claude fixes what it
   finds.
3. Only then: replace `01-skeleton.md`, adjust `02-protocol.md` (sections 1, 2, 4) and
   project `AGENTS.md` (read order, stop rule), remove `_draft\` and
   `docs\legacy-plan\`, then steps and detailed steps (not Claude's job).

Open questions behind these steps live in vault `02-open-questions.md`. Decisions in
vault `01-decisions.md`.

## Blocked

- Nothing.

## Practical notes

- Nothing under `plan\`, `docs\` or this handoff is committed to git yet. The repo is
  on `main` with uncommitted cleanup from the old plan; do not sweep it into a commit
  casually.
- Project rules, the read order for the plan and the PowerShell/ASCII constraints are
  in this folder's `AGENTS.md`, not repeated here.

## Files that matter right now

- Vault `06-operator.md` - who he is and how to work with him.
- Vault `12`-`20` - the engineering law, triggered from `AGENTS.md`.
- `plan\00-goal.md` - the goal (updated 2026-12-15).
- `plan\01-skeleton-proposal.md` and `plan\01-skeleton.md` - the proposal and the old
  skeleton.
- `plan\02-protocol.md`, `plan\README.md`, `AGENTS.md` in this root.
- Vault `01-decisions.md` and `02-open-questions.md` - the full record.

## How to continue without asking the operator

Read this file, then only the plan file your task names. The next action is written
above - do not ask "what should I do next", and do not hand the commander technical
choices. If this file is wrong or stale, rewrite it.
