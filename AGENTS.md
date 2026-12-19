# AGENTS.md - YuzMemory

Plan v3 (lean). Build has NOT started. The old P0-P13 plan and the 2026-12-16 review bundle were removed from the working tree on 2026-12-18; they are archived in git tag `plan-archive-2026-12-18` - reference only, never execute it. Old items that no longer apply: PostgreSQL, React/Vite, phases P0-P13, hash-bound gates, `.docs\`.

## What this is

A shared brain for the commander's AI agents, on this PC. Agents save and recall memory and skills; the commander approves and edits through a dashboard at `http://127.0.0.1:6699`. At the end it absorbs the Obsidian vault so the vault can retire. Stack defaults: SQLite, server-rendered dashboard, keyword search first (D1, D2 and D3 approved).

## Read order (every session)

1. `HANDOFF.md` - project state and next action. Read it first.
2. `MAP.md` - root folder tree and file ownership contract.
3. `plan\00-goal.md` - goal, abilities, invariants, decisions (commander-owned; LOCKED, read-only).
4. `plan\01-skeleton.md` - phases S1-S8 with handoffs, exit proofs, add-ons O1-O14 (commander-owned; LOCKED, read-only).
5. `.opencode\agents\yuzmemory.md` - the `yuzmemory` agent and its manual: expansion brief, task loop, version/archive/safety rules. Follow it.
6. The current phase map `plan\checkpoints\Sx-<phase>.md` and the todo list `plan\checkpoints\Sx.y-<checkpoint>.md`, once they exist. If they do not exist, STOP and tell the commander: the expansion has not been written.

For plan or build work, run as the `yuzmemory` agent. Its prompt is the manual; the read order above still applies.

Do not load other checkpoint files. Do not read the archived plan or review bundle (git tag `plan-archive-2026-12-18`) unless the commander asks.

## Local restrictions (this layer only)

This layer narrows the global rules; it does not restate them. The `yuzmemory` agent file owns how-to.

- Never edit `00-goal.md` or `01-skeleton.md` (both LOCKED, read-only). To propose a change, record it in vault `02-state/02-open-questions-yuzmemory.md` and ask the commander.
- Write only inside `C:\Apps\yuzmemory`, plus the vault notes and backed-up S1/S2/S4/S6/S8 allowlisted paths the manual names (all external backups live in durable git-ignored `data\backups\external\`, never `.agents-temp\`). Bind only to `127.0.0.1`, port 6699. No admin rights, no secrets in files or logs.
- Version rule (Citadel concept): single checked-in `VERSION` file at repo root (`X.Y.Z` bounded counter, bumped once per completed checkpoint via tag-aware `scripts\version.ps1`, `phase-x-pass` tags at phase ends, explicit `1.0.0` bump at `S8.6`). For implementation changes: verify -> bump `VERSION` + update `Latest change` below -> verify version -> commit -> push. Never commit generated output (`data\`, `logs\`, `dist\`, `build\`, `.venv\`, `.agents-temp\`).
- Keep root `MAP.md` synced in the same commit as any file move. After `v1.0.0` ships, archive `plan\checkpoints\` into `.agents-temp\plan-archive-v1.0.0\` (keep until commander says delete).
- Scratch and temp files go under `.agents-temp\<run-id>\` only.
- PowerShell 5.1 scripts: ASCII-only, UTF-8 without BOM, LF line endings, no `&&`. Do not name helper functions after built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`, `cat`, `sort`, `sleep` and so on).
- Never fake a pass, weaken a test or edit an expected result.

## Handoff

This project's handoff is `HANDOFF.md` in this root: read it first, rewrite it at the end of a session.

The vault `C:\Apps\obsidian\vault` holds memory and engineering law, not this project's state. Read `00-index.md`, then `02-state/05-now.md` (the latest-work board; update only your own row), `01-law/06-operator.md` for who the commander is, and `02-state/01-decisions.md` / `02-state/02-open-questions.md` for the record. Add a short note under the vault's `08-sessions\` when a session ends.

Latest change: 2026-12-19 - patched all 7 dry-run simulation catches across S1-S8 checkpoint maps (44 checkpoints: unified plugin context_loads, CLI session_id mint/propagation, Manual write pipeline order & approve_unpinned, record_links in PurgeRegistry, acyclic recall->store DAG, YUZMEMORY_PORT clean-clone isolation, and clean post-tag S8.6 archive chore commit). Ready for todo expansion.
