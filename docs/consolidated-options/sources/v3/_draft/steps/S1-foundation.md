# S1 - Foundation

Goal: a project that starts, stops, keeps its data, backs up, restores, and tests itself. Nothing agent-facing yet.
Depends on: nothing.
Protocol: `..\02-protocol.md`.

## Commander demo (about 3 minutes)

1. `scripts\start.ps1`, open `http://127.0.0.1:8300/health` - it answers.
2. `scripts\demo-s1.ps1` writes a test row, you stop and start, the row is still there.
3. `scripts\backup.ps1`, then `scripts\restore.ps1` into a scratch copy - row counts match.
4. Start with the network switched off (dead proxy) - still healthy.

## Tasks

| ID | Task | Done when |
|---|---|---|
| S1.0 | Write `scripts\demo-s1.ps1` first. It checks the four demo items above | Script runs and exits non-zero, printing each of the four checks as FAIL |
| S1.1 | `scripts\probe.ps1` writes `docs\ENV.md`: Python, uv, git, SQLite with FTS5, free disk, ports 8300 and 8301 free, Edge or Chromium present (optional) | `docs\ENV.md` lists every item as OK or MISSING; FTS5 and port 8300 must be OK. Fallbacks: no FTS5 -> install Python 3.12 with uv (user level); port busy -> next free port, recorded in config |
| S1.2 | Scaffold the folder layout from `01-skeleton.md`, `pyproject.toml`, `uv.lock` (exact pins), `.gitignore` (data, .agents-temp, *.db, tokens), `docs\MAP.md`, `docs\journal.md` | `uv sync` exits 0; `uv run python -c "import yuzmemory"` exits 0; `git check-ignore data\main.db` prints the path |
| S1.3 | `core\config.py`: data dir, host, port, token folder; env overrides; refuses any non-loopback host | Unit tests pass: defaults, override, non-loopback host rejected |
| S1.4 | `core\db.py` and `migrations\0001_init.sql` (schema_version, projects, agents, audit). WAL mode, foreign keys on, busy timeout. Runner applies numbered files in order, once | Tests: empty file becomes v1; second run changes nothing; a numbering gap is refused |
| S1.5 | `scripts\test.ps1` runs pytest. Every test uses its own DB file under `.agents-temp\<run-id>\` and cleans only its own run | Green run; `git status` shows no new tracked files; a second run is also green |
| S1.6 | `api\app.py` with `GET /health` (version, db version, uptime) | Test client gets 200 with those three fields |
| S1.7 | `scripts\start.ps1` and `stop.ps1`: API on 127.0.0.1:8300, pid file in `data\run\`, safe to run twice | Start, then `/health` 200 within 15 s; stop closes the port; stop twice exits 0 |
| S1.8 | `scripts\backup.ps1`: SQLite backup API into `data\backups\yuzmemory-<utc>.db` plus a `.sha256` file | File exists; `PRAGMA integrity_check` returns ok; hash matches |
| S1.9 | `scripts\restore.ps1 -Backup <file> -To <path>`. Refuses to overwrite `data\main.db` unless `-ToMain -Force` and a fresh backup was just taken | Restore to scratch gives the same row counts per table; overwrite of main without the flags exits non-zero |
| S1.10 | Persistence and offline checks inside `demo-s1.ps1`: write a row, stop, start, row present; start with `HTTP_PROXY=http://127.0.0.1:9` | Both checks pass |
| S1.11 | Close the step | `demo-s1.ps1` green, `scripts\test.ps1` green, `docs\MAP.md` correct, tag `step-1-pass`, vault updated, report sent, STOP |
