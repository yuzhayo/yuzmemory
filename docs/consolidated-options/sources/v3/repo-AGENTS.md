# AGENTS.md - YuzMemory

Plan v3 (lean). Build has NOT started. The old P0-P13 plan is archived in `docs\legacy-plan\` - reference only, never execute it. Old items that no longer apply: PostgreSQL, React/Vite, phases P0-P13, hash-bound gates, `.docs\`.

## What this is

A shared brain for the commander's AI agents, on this PC. Agents save and recall memory and skills; the commander approves and edits through a dashboard at `http://127.0.0.1:6699`. Stack defaults: SQLite, server-rendered dashboard, keyword search first (D1-D3 are pending the commander's confirmation).

## Read order (every session)

1. `plan\00-goal.md` - goal, abilities, UI, invariants, decisions. LOCKED.
2. `plan\01-skeleton.md` - steps S1-S5, demos, optional add-ons O1-O12. LOCKED.
3. `plan\02-protocol.md` - task loop, failure rule, safety, vault duties. Follow it.
4. `plan\README.md` - map, status, open items.
5. The current step file `plan\steps\Sx-*.md`, once it exists. If no step file exists yet, STOP and tell the commander: the micro-task expansion has not been written.

Do not load other step files. Do not read `docs\legacy-plan\`.

## Rules in short (full text in `plan\02-protocol.md`)

- Never edit `00-goal.md` or `01-skeleton.md`. To change them, write a proposal in vault `02-open-questions.md` and ask the commander.
- One task at a time. Journal every task in `docs\journal.md`. Stop after each step's demo and wait for the commander's "go".
- Write only inside `C:\Apps\yuzmemory` (plus vault notes). Bind only to `127.0.0.1`, port 6699. No admin rights, no secrets in files or logs.
- Scratch and temp files go under `.agents-temp\<run-id>\` only.
- PowerShell 5.1 scripts: ASCII-only, UTF-8 without BOM, LF line endings, no `&&`. Do not name helper functions after built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`, `cat`, `sort`, `sleep` and so on).
- Never fake a pass, weaken a test or edit an expected result.

## Handoff

This project's handoff is `HANDOFF.md` in this root: read it first, rewrite it at the end of a session.

The vault `C:\Apps\obsidian\vault` holds memory and engineering law, not this project's state. Read `00-index.md`, then `05-now.md` for vault-level work, `06-operator.md` for who the commander is, and `01-decisions.md` / `02-open-questions.md` for the record. Add a short note under the vault's `sessions\` when a session ends.

Latest change: 2026-12-16 - the project handoff moved to `HANDOFF.md` in this root; the vault's `05-now.md` no longer carries yuzmemory's state.
