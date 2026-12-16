# YuzMemory - Agent Manual

Status: EDITABLE by the designer. Changes to a decision, an invariant or the step order
still go to the commander. This file replaces `README.md` (map and expansion brief) and
`02-protocol.md` (build rules), merged here on 2026-12-16. Product truth lives in
`00-goal.md` and `01-skeleton.md`; both are locked.

## What the product is (one line)

A shared brain for the commander's agents on this PC: agents save and recall memory and
skills, the commander watches and steers, and at the end the Obsidian vault is absorbed
and retires.

## Where we are

Status and the next action live in `..\HANDOFF.md`. This file is not a status page.

## The plan, file by file

| File | Job | Who edits |
|---|---|---|
| `00-goal.md` | The goal: abilities, invariants, decisions, optional scope | Commander only |
| `01-skeleton.md` | Six phases S1-S6 with handoffs and coverage, plus optional add-ons O1-O12 | Commander only |
| `yuzmemory.md` | This manual: expansion brief, build loop, safety, rules | Designer (decisions need the commander) |
| `steps\Sx-*.md` | Task rows for one step: ID, task, done-when | The expander |
| `_draft\steps\` | Early non-binding drafts, reference only | Nobody; to be removed |

Four layers, each built on the one above and never contradicting it:

1. `00-goal.md` - what is built and why.
2. `01-skeleton.md` - the phases and their handoffs.
3. `steps\` - each phase broken into steps that end in a provable state.
4. Todos - each step broken into one-action tasks an agent runs without deciding.

The plan is finished before the build starts: all phases, then all steps, then all todos.
If a lower layer needs to change a higher one, it records a proposal for the commander.

## Expansion brief (how a step becomes tasks)

1. Read `00-goal.md`, `01-skeleton.md` and this manual. Never edit the first two.
2. Write one file per step: `steps\Sx-<name>.md`. A table with ID, task, done-when. A
   done-when must be a check a command can run.
3. Row `Sx.0` writes `scripts\demo-sx.ps1` first. It must fail until the step is built.
4. Keep it lean: about 8 to 16 rows per step; no gates, hashes or audits beyond what the
   demo and the tests need.
5. Expand the whole plan before the build starts: all phases into steps, then all steps into
   todos. No code while the plan still has an open decision.
6. Add-ons O1-O12 never enter the steps. Describe one only when it is about to be built.
7. Design choices are made in the plan, not in the task list. An unknown becomes a probe
   task with a default and a fallback, never a research task.

## Design constraints for every step

These follow from D1-D3 and the goal's invariants. They are the designer's technical
choices, not the commander's:

- One local SQLite file with numbered migrations. One service process owns every write.
- The REST JSON service on `127.0.0.1:6699` is the only backend. The dashboard, the MCP
  server and the `yuzmemory` command are clients of it. `mcp\` and `cli\` never import the
  database layer.
- The dashboard is server-rendered (Jinja + htmx) and a window first: plain words, what
  changed, correction actions with undo.
- Search sits behind one interface. Keyword FTS5 is the permanent fallback and no model
  is on the critical path.
- The service keeps itself running: start, stop, restart, health, backup and restore, and
  a plain error format an agent can act on.
- Every record keeps agent, time and history. Deletes are real. Secrets are rejected.

## Session start (re-anchor)

1. Read `..\HANDOFF.md`, then `docs\journal.md` whole, and `docs\BLOCKED.md` if it exists.
2. Find the first row in the current step file with no DONE line in the journal. That is
   your task.
3. Read only this manual, the current step file, and the goal or skeleton section the task
   names. Do not load other step files.

## The task loop

1. Read the row: task and done-when.
2. Append `START` to `docs\journal.md`.
3. Do the work.
4. Run the done-when check exactly. Save the command and its redacted output when it is a
   demo or gate.
5. Append `DONE`, `FAIL` or `BLOCKED` with a short note. Commit as `Sx.y: title`.

Journal line format: `YYYY-MM-DDTHH:MM Sx.y START|DONE|FAIL|BLOCKED note`. Never edit past
lines.

## Demo-first steps

A step is finished only when:

1. `scripts\demo-sx.ps1` is green and all tests are green (`scripts\test.ps1`).
2. `docs\MAP.md` matches the real folders.
3. Commit, tag `step-x-pass` (final step: `v1.0.0`).
4. The vault is updated (see Vault duties).
5. Report to the commander: what now works, how to try it, what is next. Then STOP and
   wait for "go".

## Failure rule

Try the task as written, then a diagnosed repair, then the written fallback. Three failed
attempts: write `docs\BLOCKED.md` (task id, cause, what was tried, smallest action the
commander must take, resume command), append `BLOCKED`, and stop. BLOCKED is the only
normal point where the commander steps in.

Never fake a pass, weaken a test, or edit an expected result to get green.

## Safety rules (all mandatory)

1. Write only inside `C:\Apps\yuzmemory`, plus the vault updates below. No admin rights,
   no system settings.
2. Bind only to `127.0.0.1`, port 6699. No remote model or provider unless a task says so
   and config enables it.
3. Download only from `pypi.org`, `files.pythonhosted.org`, and the one-time pinned htmx
   file (`unpkg.com`). Pin exact versions with checksums in the lockfile. Prefer releases
   at least 14 days old. Add a host only by recording a decision in the vault.
4. Tests use throwaway database files under `.agents-temp\<run-id>\`. Clean up only what
   your run created.
5. The real database `data\main.db` is touched only by `setup`, `backup` and `restore`
   scripts, and at step ends. Restore over main needs `-ToMain -Force` and a fresh backup
   first.
6. Never print, log or commit tokens, passwords or keys. Tokens live only in
   `data\tokens\` (git-ignored).
7. Never touch the commander's real browser profile.
8. Time limits: ordinary command 15 min, download 45 min, a query command 20 s.

## Vault duties

- Start: read vault `05-now.md`. During: decisions to `01-decisions.md`, questions to
  `02-open-questions.md`.
- End of session: rewrite `05-now.md`; add 3-5 lines to `sessions\YYYY-MM-DD-<agent>.md`.
- Once S2 passes, also save decisions and handoffs with `yuzmemory` (eat our own
  cooking). The vault stays the interim record and backup until the S6 absorption gate
  passes; then it goes read-only and retires.

## PowerShell 5.1 rules for scripts

ASCII-only `.ps1` files. Use `[Globalization.CultureInfo]::InvariantCulture` when
formatting numbers and dates. `ConvertTo-Json -Depth 10`. Write data files as UTF-8
without BOM, LF line endings. Quote paths. No `&&`. Do not name helper functions after
built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`, `cat`, `sort`, `sleep` and so on).

## Code rules

One folder, one job; name files for their job (no `utils`, `common`, `manager`). `mcp\`
and `cli\` never import the database layer. Every SQL schema change is a new numbered
migration; never edit an applied migration. Update `docs\MAP.md` in the same commit as
any file move.

## Changing the plan

Small split of a row: allowed, keep every done-when. Anything that changes a decision
(D1-D11), an invariant, or the step order: stop, record the proposal in vault
`02-open-questions.md`, and ask the commander.
