# HANDOFF - YuzMemory

The project's handoff. **Overwrite this file; do not append to it.** Whoever finishes a
chunk of work rewrites it, so the next session - different chat, different agent,
different day - knows what to do without the commander explaining.

The vault at `C:\Apps\obsidian\vault` holds memory and engineering law. Its `02-state\05-now.md`
is the VAULT's handoff, not this project's. Read this file for what yuzmemory is doing;
read the vault for how to work and who the commander is.

_Last updated: 2026-12-17 by OpenCode (local session)_

## Product in one line

A shared brain for the commander's agents (OpenCode local; Gemini, GPT, Claude on the web
through the PC agent) on this PC. Agents save and recall memory and skills so they improve
with use; the commander reviews from a web dashboard at `http://127.0.0.1:6699`. At the
end it absorbs the Obsidian vault, which then retires. Command and tool name: `yuzmemory`.

Current job: the PLAN, not the app. Build has NOT started. The commander invests heavily
in planning and has not approved a build proposal because he knows something is still
missing. Read the real plan files before answering; never guess. Who he is and how to
work with him: vault `01-law\06-operator.md`.

## What changed 2026-12-16

- The goal was refined after the `docs\consolidated-options\` review: the learning loop is
  the product; the habit is pushed at session start; the vault is absorbed at the end and
  then retires. Abilities 1-10, invariants 1-11, decisions D1-D11.
- `plan\01-skeleton.md` was rewritten as six phases, S1-S6, with explicit handoffs, exit
  proofs and a goal-coverage table. The end of S6 is the goal achieved. Absorption is S6.
- `README.md` and `02-protocol.md` were merged into the `yuzmemory` agent at
  `.opencode\agents\yuzmemory.md`; the skeleton proposal was retired. Both old files and
  the proposal are removed from `plan\`; copies stay in the review bundle.
- The merged manual moved out of `plan\` into that agent, so `plan\` now holds only the
  locked goal and the locked skeleton. One file, one job. A pre-move copy is in the bundle
  as `sources\v3\yuzmemory-manual.md`.
- The plan is finished before the build starts: all phases, then all steps, then all
  todos. Expansion is not just-in-time anymore.
- Project `AGENTS.md` was reduced to the local restriction layer and points at the agent file.
- Committed and pushed on 2026-12-16: the plan, the manual, this handoff, the review
  bundle, and the `.docs\` -> `docs\legacy-plan\` move.

## ROLES (the commander's words, most important rule right now)

- The commander sets the GOAL. It is done (`plan\00-goal.md`, read-only).
- Claude designs the SKELETON: the phases, where the end of the last phase = goal
  achieved. Every technical choice in it is Claude's to make and to write down.
  **Never ask the commander to decide technical things.** Only product behavior is his,
  and the goal already holds it.
- A DIFFERENT agent reviews whether the phases really reach the goal.
- Only after that review passes does the plan expand into steps and todos. Writing those
  is NOT Claude's job by default.

## OPERATING MODEL (commander's words)

yuzmemory is used by AGENTS. Agents load it, write it and operate it (save, update, tidy,
maintain). The commander does NOT touch the database or the data. He opens the dashboard
to READ and REVIEW, and steps in when something looks wrong. Consequences: dashboard is a
window first; everything it can do an agent can do through the tools; every agent action
leaves a reviewable trace with undo; the system runs unattended; several agents calling
at once is normal load, with one service process owning writes.

## In flight

- The plan has phases. Steps and todos are NOT written yet. Build has NOT started: no
  source code, no `src`, `scripts`, `data` or `docs\journal.md`.
- The `yuzmemory` OpenCode agent at `.opencode\agents\yuzmemory.md` carries the manual:
  expansion brief, task loop, safety and build rules. Select it for plan or build work.
- `docs\legacy-plan\` is present; do not read or execute it in build sessions.

## Current file tree

```
C:\Apps\yuzmemory\
  AGENTS.md  HANDOFF.md  .git\  assets\  .agents-temp\  desktop.ini
  .opencode\agents\yuzmemory.md   the yuzmemory agent: manual, expansion brief, build rules
  docs\legacy-plan\          old plan, still to be removed after approval
  docs\consolidated-options\ the 2026-12-16 review bundle (research only)
  plan\
    00-goal.md               LOCKED
    01-skeleton.md           LOCKED: six phases S1-S6
```

## Decisions status

- D1 SQLite + FTS5: the designer's default, not a commander decision; does not block.
- D2 server-rendered dashboard, D3 keyword search first: approved.
- D8 Auto/Manual: approved, default Auto.
- D9 absorption: the vault is the interim record; S6 imports it with identity, path and
  links, repoints the rules, proves parity, then the vault goes read-only.
- D10 push: the loop is delivered at session start (playbook + OpenCode plugin), not
  left to the agent to search for.
- D11 optional scope: O1-O12 and additive record abilities are inside the product but
  outside v1.0; never on by default, never breaking an invariant.
- Settled: port 6699 on 127.0.0.1; command `yuzmemory`; the build stops at the end of
  every phase demo and reports; Yuzskill is dissolved (vault notes `12` and `13`).

## Next

1. The commander reviews the six phases for maturity. The goal-coverage table in
   `01-skeleton.md` is the check: every goal line must have a phase and a proof.
2. On his word, expand the whole plan: every phase into steps, then every step into
   todos. No code until the plan is finished.
3. A different agent reviews the plan against the goal; the designer fixes what it finds.
4. Then the build starts, and stops at the end of every phase demo to report.

## Blocked

- Nothing.

## Practical notes

- Everything under `plan\`, `docs\`, `.opencode\agents\` and this handoff is tracked.
  `.gitignore` keeps `.agents-temp\`, `desktop.ini`, runtime `data\` and `logs\`, and
  database files out of git.
- Project rules, the read order for the plan and the PowerShell/ASCII constraints are
  in this folder's `AGENTS.md`, not repeated here.

## Files that matter right now

- Vault `01-law\06-operator.md` - who he is and how to work with him.
- Vault `01-law\12`-`20` - the engineering law, triggered from `AGENTS.md`.
- `plan\00-goal.md` - the refined goal (2026-12-16).
- `plan\01-skeleton.md` - six phases S1-S6 with handoffs and coverage.
- `.opencode\agents\yuzmemory.md` - the `yuzmemory` agent: manual and build rules.
- `docs\consolidated-options\consolidated-options.md` - the review behind the choices.

## How to continue without asking the operator

Read this file, then only the plan file your task names. The next action is written
above - do not ask "what should I do next", and do not hand the commander technical
choices. If this file is wrong or stale, rewrite it.
