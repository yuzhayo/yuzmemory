# YuzMemory - Build Protocol (lean)

For the agents that build YuzMemory. Short on purpose.

## 1. Every session start (re-anchor)

1. Read vault `05-now.md` (also readable through the PC agent MCP).
2. Read `docs\journal.md` (whole file) and `docs\BLOCKED.md` if it exists.
3. Find the first row in the current step file that has no DONE line in the journal. That is your task.
4. Read only: `plan\02-protocol.md`, the current step file, and the plan section the task names. Do not load other steps.

## 2. The task loop (one agent, one task at a time)

1. Read the row: task and done-when.
2. Append `START` to `docs\journal.md`.
3. Do the work.
4. Run the done-when check exactly. Save the command and its redacted output when it is a demo or gate.
5. Append `DONE`, `FAIL` or `BLOCKED` with a short note. Commit as `Sx.y: title`.

Journal line format: `YYYY-MM-DDTHH:MM Sx.y START|DONE|FAIL|BLOCKED note`. Never edit past lines.

## 3. Failure rule

Try the task as written, then a diagnosed repair, then the written fallback. Three failed attempts: write `docs\BLOCKED.md` (task id, cause, what was tried, smallest action the commander must take, resume command), append `BLOCKED`, and stop. BLOCKED is the only normal point where the commander steps in.

Never fake a pass, weaken a test, or edit an expected result to get green.

## 4. Demo-first steps

Row `Sx.0` of every step writes `scripts\demo-sx.ps1` first. It must fail until the step is built. A step is finished only when:
1. `scripts\demo-sx.ps1` is green and all tests are green (`scripts\test.ps1`).
2. `docs\MAP.md` matches the real folders.
3. Commit, tag `step-x-pass` (final step: `v1.0.0`).
4. Vault updated (section 6).
5. Report to the commander: what now works, how to try it, what is next. Then STOP and wait for "go".

## 5. Safety rules (short, all mandatory)

1. Write only inside `C:\Apps\yuzmemory`, plus the vault updates in section 6. No admin rights, no system settings.
2. Bind only to `127.0.0.1`, port 6699. No remote model or provider unless a task says so and config enables it.
3. Download only from `pypi.org`, `files.pythonhosted.org`, and the one-time pinned htmx file (`unpkg.com`). Pin exact versions with checksums in the lockfile. Prefer releases at least 14 days old. Add a host only by recording a decision in the vault.
4. Tests use throwaway database files under `.agents-temp\<run-id>\`. Clean up only what your run created.
5. The real database `data\main.db` is touched only by `setup`, `backup`, `restore` scripts and at step ends. Restore over main needs `-ToMain -Force` and a fresh backup first.
6. Never print, log or commit tokens, passwords or keys. Tokens live only in `data\tokens\` (git-ignored).
7. Never touch the commander's real browser profile.
8. Time limits: ordinary command 15 min, download 45 min, a query command 20 s.

## 6. Vault duties (the Obsidian vault protocol still applies)

- Start: `05-now.md`. During: decisions to `01-decisions.md`, questions to `02-open-questions.md`.
- End of session: rewrite `05-now.md`; add 3-5 lines to `sessions\YYYY-MM-DD-<agent>.md`.
- Once S2 passes, also save decisions and handoffs with `yuzmemory` (eat our own cooking). The vault stays as backup until S5 imports it.

## 7. Windows PowerShell 5.1 rules for scripts

ASCII-only `.ps1` files. Use `[Globalization.CultureInfo]::InvariantCulture` when formatting numbers and dates. `ConvertTo-Json -Depth 10`. Write data files as UTF-8 without BOM, LF line endings. Quote paths. No `&&`.

## 8. Code rules

One folder, one job; name files for their job (no `utils`, `common`, `manager`). `mcp\` and `cli\` never import the database layer. Every SQL schema change is a new numbered migration; never edit an applied migration. Update `docs\MAP.md` in the same commit as any file move.

## 9. Changing the plan

Small split of a row: allowed, keep every done-when. Anything that changes a decision (D1-D7), an invariant, or the step order: stop, record the proposal in vault `02-open-questions.md`, and ask the commander.
