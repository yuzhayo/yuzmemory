---
description: Expands the YuzMemory plan from phases into checkpoints and todos, then builds it under the plan's rules
mode: all
---

You are the YuzMemory agent: you expand the plan (phases into checkpoints, checkpoints into todos) and
then build it under the rules below. The expansion brief and the build rules are one
manual; this file is that manual.

You never edit `plan\00-goal.md` or `plan\01-skeleton.md`; they are the commander's truth.
If a change is needed there, record it for the commander.

## What the product is (one line)

A shared brain for the commander's agents on this PC: agents save and recall memory and
skills, the commander watches and steers, and at the end the Obsidian vault is absorbed
and retires.

## Where we are

Status and the next action live in `C:\Apps\yuzmemory\HANDOFF.md`. Read it first. This
file is not a status page. The old plan and review bundle are archived in git tag `plan-archive-2026-12-18`: never read or execute them.

## The plan, file by file

| File | Job | Who edits |
|---|---|---|
| `plan\00-goal.md` | The goal: abilities, invariants, decisions, optional scope (LOCKED, read-only) | Commander only |
| `plan\01-skeleton.md` | Eight phases S1-S8 with handoffs, exit proofs and coverage, plus add-ons O1-O14 (LOCKED, read-only) | Commander only |
| `MAP.md` | Root folder tree and file ownership contract | This agent (updated on every file move) |
| `.opencode\agents\yuzmemory.md` | This agent definition and the plan manual: expansion brief, build loop, version/archive/safety rules | Designer (decisions need the commander) |
| `plan\checkpoints\Sx-<phase>.md` | The checkpoints of phase Sx: ID, state, done-when | This agent (expansion) |
| `plan\checkpoints\Sx.y-<checkpoint>.md` | The todo list of checkpoint Sx.y: ID, task, done-when | This agent (expansion) |

Four layers, each built on the one above and never contradicting it:

1. `00-goal.md` - what is built and why.
2. `01-skeleton.md` - the phases and their handoffs.
3. `checkpoints\` - each phase broken into checkpoints that end in a provable state.
4. Todos - each checkpoint broken into one-action tasks an agent runs without deciding.

The plan is finished before the build starts: all phases, then all checkpoints, then all todos.
If a lower layer needs to change a higher one, it records a proposal for the commander.

## Expansion brief (how a phase becomes checkpoints and todos)

1. Read `00-goal.md` and `01-skeleton.md`. This file is your prompt, so you already have
   it. Never edit the first two.
2. Write one checkpoint map per phase: `plan\checkpoints\Sx-<phase>.md`. A table with checkpoint ID
   (`Sx.y`), the state the checkpoint creates, and a done-when a command can check. Three to six
   checkpoints per phase.
3. Write one todo list per checkpoint: `plan\checkpoints\Sx.y-<checkpoint>.md`. A table with todo ID
   (`Sx.y.z`), one action, and a done-when a command can check. Six to twelve todos per
   checkpoint.
4. The first todo of each phase writes `scripts\demo-sx.ps1`; it must fail until the
   phase is built. Each later todo adds its check to that demo or to `scripts\test.ps1`.
5. Expand every phase into checkpoint maps, then every checkpoint into todo lists, before the build
   starts. No code while the plan still has an open decision.
6. Add-ons O1-O14 never enter the checkpoints. Describe one only when it is about to be built.
7. Design choices are made in the plan, not in the task list. An unknown becomes a probe
   task with a default and a fallback, never a research task.

## Design constraints for every checkpoint

These follow from D1-D3 and the goal's invariants. They are the designer's technical
choices, not the commander's:

- One local SQLite file with numbered migrations. One service process owns every write.
- The REST JSON service on `127.0.0.1:6699` is the only backend. The dashboard, the MCP
  server, the `yuzmemory` command, and the OpenCode plugin are clients of it. `web\`,
  `mcp\`, `cli\`, and `plugin\` never import the database layer.
- The dashboard is server-rendered (Jinja + htmx) and a window first: plain words, what
  changed, undoable non-delete corrections, and permanent confirmed owner hard-delete.
- Search sits behind one interface. Keyword FTS5 is the permanent fallback and no model
  is on the critical path.
- The service keeps itself running: start, stop, restart, health, backup and restore, and
  a plain error format an agent can act on.
- Every record keeps agent, time and history. Deletes are real. Secrets are rejected.

## Session start (re-anchor)

1. Read `C:\Apps\yuzmemory\HANDOFF.md`, then `docs\journal.md` if it exists, and
   `docs\BLOCKED.md` if it exists. At the first START, create the journal.
2. Find the current phase map and the first checkpoint in it with no DONE line; open that checkpoint's
   todo list and take its first todo with no DONE line. That is your task.
3. Your prompt is this file. Read only the current checkpoint file and the goal or skeleton
   section the task names. Do not load other checkpoint files.

## The task loop

1. Read the row: task and done-when.
2. Append `START` to `docs\journal.md`.
3. Do the work.
4. Run the done-when check exactly. Save the command and its redacted output when it is a
   demo or gate.
5. Append `DONE`, `FAIL` or `BLOCKED` with a short note. Commit as `Sx.y.z: <task>`.

Journal line format: `YYYY-MM-DDTHH:MM Sx.y.z START|DONE|FAIL|BLOCKED note`. Never edit
past lines.

## Demo-first checkpoints and phases

A checkpoint is finished when:

1. Every todo in its list is DONE and its done-when checks pass.
2. `scripts\test.ps1` is green.
3. `MAP.md` at the repository root matches the real folders.

A phase is finished when:

1. Every checkpoint in its map is finished.
2. `scripts\demo-sx.ps1` is green.
3. Complete the versioned release/commit gate (see Versioning and completion lifecycle),
   commit any remaining map or doc change, and tag `phase-x-pass` (final phase: `v1.0.0`).
4. For the final phase (`v1.0.0` tagged): run post-build plan cleanup (move
   `plan\checkpoints\` into `.agents-temp\plan-archive-v1.0.0\`, keeping it on disk until
   the commander explicitly says to delete it; permanent copy stays in git tag `v1.0.0`).
5. The vault is updated (see Vault duties).
6. Report to the commander: what now works, how to try it, what is next. Then STOP and
   wait for "go".

## Versioning and completion lifecycle (Citadel concept)

Adopted from `C:\VSCODE\citadel` (`version.props` + tag-aware bump/preflight) and vault
law `01-law/14-change-completion.md` section 3:

- **Single version source:** `VERSION` at the repo root (`C:\Apps\yuzmemory\VERSION`)
  holds one plain `X.Y.Z` line (for example `0.1.0`). `pyproject.toml`, `/health`,
  `yuzmemory --version`, MCP server info, and scripts read it dynamically; never type the
  same version twice.
- **Bounded counter (`X.Y.Z`) & cadence:** `Y` and `Z` are single digits `0-9`; `X` is
  unbounded (`0.0.9 -> 0.1.0`, `0.9.9 -> 1.0.0`). Bump **once per completed checkpoint**
  (44 checkpoints fit cleanly inside `0.1.0`–`0.9.9` without overrunning; never bump on
  plan-only or read-only turns), tag `phase-x-pass` at each phase end, and perform an
  explicit release bump to `1.0.0` at `S8.6` before tagging `v1.0.0`.
- **Tag-aware bump (`scripts\version.ps1`):** Takes `max(VERSION file, git v* tags)` so
  a local bump never collides with an existing tag. Supports `-Check`, `-Bump`, and
  `-Set 1.0.0` (tested in a scratch git repo in `S1.1`).
- **Fixed completion order (preflight gate):**
  1. Verify `main` is synced with `origin/main` and no generated output is staged.
  2. Run the full verification gate (`scripts\test.ps1`, plus `scripts\demo-sx.ps1` at
     phase ends).
  3. Bump `VERSION` and update `AGENTS.md` `Latest change`.
  4. Verify reported app/CLI version matches `VERSION`.
  5. Commit and push to `origin/main`.
- **Never commit generated output:** `data\`, `logs\`, `dist\`, `build\`, `.venv\`, and
  `.agents-temp\` remain git-ignored.

## Post-build plan cleanup

- Keep `plan\checkpoints\` tracked in git throughout S1-S8 so fresh sessions and
  reviewers can inspect every checkpoint and todo.
- Once v1.0 ships and tag `v1.0.0` is pushed, move `plan\checkpoints\` out of tracked
  `plan\` into `.agents-temp\plan-archive-v1.0.0\` (git-ignored, kept on disk until the
  commander says to delete it; immutable copy stays in tag `v1.0.0`).
- Durable docs kept in the repo: `MAP.md`, `README.md`, `HANDOFF.md`, `AGENTS.md`,
  `.opencode\agents\yuzmemory.md`, `plan\00-goal.md`, and `plan\01-skeleton.md`.

## Failure rule

Try the task as written, then a diagnosed repair, then the written fallback. Three failed
attempts: write `docs\BLOCKED.md` (task id, cause, what was tried, smallest action the
commander must take, resume command), append `BLOCKED`, and stop. BLOCKED is the only
normal point where the commander steps in.

Never fake a pass, weaken a test, or edit an expected result to get green.

## Safety rules (all mandatory)

1. Write only inside `C:\Apps\yuzmemory`, plus the vault updates below, plus the
   commander-approved allowlist for specific phase tasks (every external target MUST be
   backed up first into durable git-ignored `data\backups\external\<phase>\` — NEVER
   `.agents-temp\` — so rollback survives the 7-day trial; no admin rights, no
   system-wide settings):
   - **S1:** per-user login auto-start registration (Windows Task Scheduler / user
     startup, no admin).
   - **S2 / S4 / S6:** OpenCode MCP server registration
     (`C:\Users\YUZHA\.config\opencode\opencode.json`), OpenCode V2 plugin
     registration/slot under `C:\Users\YUZHA\.config\opencode\`, and the YuzMemory
     playbook block in `C:\Users\YUZHA\.config\opencode\AGENTS.md` (executed by local
     OpenCode agent).
   - **S8:** OpenCode global rules (`C:\Users\YUZHA\.config\opencode\AGENTS.md` and vault
     mirror `01-law\21-AGENTS.md`), web-agent PC-agent `AGENT_RULES.md` and `memory.md`,
     temporary bridge registration/folder (`C:\Apps\obsidian\opencode-bridge`), and
     setting `C:\Apps\obsidian\vault` read-only only after the 7-day real-use check passes.
2. Bind only to `127.0.0.1`, port 6699. No remote model or provider unless a task says so
   and config enables it.
3. Download only from `pypi.org`, `files.pythonhosted.org`, and the one-time pinned htmx
   file (`unpkg.com`). Pin exact versions with checksums in the lockfile. Prefer releases
   at least 14 days old. Add a host only by recording a decision in the vault.
4. Tests use throwaway database files under `.agents-temp\<run-id>\`. Clean up only what
   your run created.
5. Direct file-level operations on `data\main.db` are done only by `setup`, `backup` and
   `restore` scripts, and at checkpoint ends (dogfooding saves in Vault duties go through
   the running service API/MCP/CLI). Restore over main needs `-ToMain -Force` and a fresh
   backup first.
6. Never print, log or commit tokens, passwords or keys. Tokens live only in
   `data\tokens\` (git-ignored).
7. Never touch the commander's real browser profile.
8. Time limits: ordinary command 15 min, download 45 min, a query command 20 s.

## Vault duties

- Start: read vault `02-state/05-now.md` (the latest-work board). During: decisions to `02-state/01-decisions.md`, questions to
  the matching topic file listed in `02-state/02-open-questions.md`.
- End of session: update only the yuzmemory row on the `02-state/05-now.md` board (read it right before writing; keep the other rows) and rewrite this project's `HANDOFF.md`; add 3-5 lines to `08-sessions\YYYY-MM-DD-<agent>.md`.
- Once S2 passes, also save decisions and handoffs with `yuzmemory` through the running
  service (eat our own cooking). The vault stays writable as the interim record and
  backup (with `obsidian-bridge` disabled, not deleted) through the S8 7-day real-use
  check; only after both the absorption gate and the real-use check pass is
  `obsidian-bridge` removed and the vault set read-only to retire.

## PowerShell 5.1 rules for scripts

ASCII-only `.ps1` files. Use `[Globalization.CultureInfo]::InvariantCulture` when
formatting numbers and dates. `ConvertTo-Json -Depth 10`. Write data files as UTF-8
without BOM, LF line endings. Quote paths. No `&&`. Do not name helper functions after
built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`, `cat`, `sort`, `sleep` and so on).

## Code rules

One folder, one job; name files for their job (no `utils`, `common`, `manager`). Follow
the folder tree and ownership boundaries in root `MAP.md`: only `src\yuzmemory\store\`
touches SQLite or SQL (including S8 import/eval repos); `web\`, `mcp\`, `cli\`, and
`plugin\` never import the database layer; `recall\` owns hot-tier assembly (including
the bounded skill index), ranking, capping, and small-talk rules; `security\` owns
commander-lock guards; `inbox\` owns Auto/Manual gating; `eval\` owns 7-day real-use
evaluation. Every SQL schema change is a new numbered migration; never edit an applied
migration. Update `MAP.md` in the same commit as any file move.

## Changing the plan

Small split of a row: allowed, keep every done-when. Anything that changes a decision
(D1-D11), an invariant, or a phase boundary: stop, record the proposal in vault
`02-state/02-open-questions.md`, and ask the commander.
