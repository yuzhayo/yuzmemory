# AGENTS.md - YuzMemory

Plan v3 (lean). Build has NOT started. The old P0-P13 plan and the 2026-12-16 review bundle were removed from the working tree on 2026-12-18; they are archived in git tag `plan-archive-2026-12-18` - reference only, never execute it. Old items that no longer apply: PostgreSQL, React/Vite, phases P0-P13, hash-bound gates, `.docs\`.

## What this is

A shared brain for the commander's AI agents, on this PC. Agents save and recall memory and skills; the commander approves and edits through a dashboard at `http://127.0.0.1:6699`. At the end it absorbs the Obsidian vault so the vault can retire. Stack defaults: SQLite, server-rendered dashboard, keyword search first (D1, D2 and D3 approved).

## Read order (every session)

1. `HANDOFF.md` - project state and next action. Read it first.
2. `plan\00-goal.md` - goal, abilities, invariants, decisions (commander-owned; under review until locked).
3. `plan\01-skeleton.md` - phases S1-S8 with handoffs, exit proofs, add-ons O1-O14 (commander-owned; under review until locked).
4. `.opencode\agents\yuzmemory.md` - the `yuzmemory` agent and its manual: expansion brief, task loop, safety, rules. Follow it.
5. The current phase map `plan\checkpoints\Sx-<phase>.md` and the todo list `plan\checkpoints\Sx.y-<checkpoint>.md`, once they exist. If they do not exist, STOP and tell the commander: the expansion has not been written.

For plan or build work, run as the `yuzmemory` agent. Its prompt is the manual; the read order above still applies.

Do not load other checkpoint files. Do not read the archived plan or review bundle (git tag `plan-archive-2026-12-18`) unless the commander asks.

## Local restrictions (this layer only)

This layer narrows the global rules; it does not restate them. The `yuzmemory` agent file owns how-to.

- Never edit `00-goal.md` or `01-skeleton.md`. To change them, record a proposal in vault `02-state/02-open-questions.md` and ask the commander.
- Write only inside `C:\Apps\yuzmemory`, plus the vault notes the manual names. Bind only to `127.0.0.1`, port 6699. No admin rights, no secrets in files or logs.
- Scratch and temp files go under `.agents-temp\<run-id>\` only.
- PowerShell 5.1 scripts: ASCII-only, UTF-8 without BOM, LF line endings, no `&&`. Do not name helper functions after built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`, `cat`, `sort`, `sleep` and so on).
- Never fake a pass, weaken a test or edit an expected result.

## Handoff

This project's handoff is `HANDOFF.md` in this root: read it first, rewrite it at the end of a session.

The vault `C:\Apps\obsidian\vault` holds memory and engineering law, not this project's state. Read `00-index.md`, then `02-state/05-now.md` (the latest-work board; update only your own row), `01-law/06-operator.md` for who the commander is, and `02-state/01-decisions.md` / `02-state/02-open-questions.md` for the record. Add a short note under the vault's `08-sessions\` when a session ends.

Latest change: 2026-12-18 - "steps" renamed "checkpoints" (paths `plan\checkpoints\`); earlier the same day the plan was reopened under commander review; resolved 5 plan contradictions, added 4 v1.0 proofs/usability features (client wiring, Test recall, pause toggle, S8 exclusions) plus optional O13-O14 across `plan\00-goal.md`, `plan\01-skeleton.md`, and `.opencode\agents\yuzmemory.md`. Later the same day the old S2 was split and the phases renumbered S1-S8 (S2 Remember, S3 Start warm, S4 Push; old S3-S6 are now S5-S8). The goal gained a real-use check (last gate of S8), and `docs\` (old plan, review bundle) was removed; it lives in git tag `plan-archive-2026-12-18`.
