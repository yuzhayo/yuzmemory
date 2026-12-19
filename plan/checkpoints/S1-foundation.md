# Phase S1 - Foundation (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S1.1` through `S1.5`) into its
> todo list `plan\checkpoints\S1.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never skip a gate or weaken a check.

**Goal:** Deliver one trustworthy local REST service on `127.0.0.1:6699` backed by a
single SQLite data-access layer, with numbered migrations, per-user login auto-start (no
admin), crash-safe writes, live backup/restore, version plumbing, and a green test
harness — ready to hand off to S2 (Remember).

**Architecture:** One local FastAPI + Uvicorn service (`src\yuzmemory\api\`) owns every
write and exposes `/health` plus standardized agent-actionable JSON errors on
`127.0.0.1:6699`. All SQLite connections, WAL settings, FTS5 readiness, numbered
migrations, and online backups live exclusively inside `src\yuzmemory\store\`, enforced
by an automated boundary check so a future PostgreSQL swap (O11) stays one contained
change. PowerShell 5.1 scripts under `scripts\` own offline setup, lifecycle, live
backup/restore, tag-aware versioning, per-user login auto-start, tests, and the S1 exit
demo.

**Tech Stack:** Python 3.12 (`C:\Users\YUZHA\AppData\Local\Programs\Python\Python312\python.exe`),
SQLite 3 (built-in `sqlite3` with WAL + FTS5), FastAPI + Uvicorn (pinned from `pypi.org` /
`files.pythonhosted.org`), pytest, Windows PowerShell 5.1 (ASCII-only, UTF-8 without BOM,
LF endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED), `plan\01-skeleton.md` (LOCKED, Phase S1), `MAP.md`,
`.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Bind strictly to `127.0.0.1`, port `6699` (Invariant 1, D7).
- Works offline after setup; zero cloud models or remote providers (Invariant 9).
- Single database owner: all database access and SQL live exclusively inside
  `src\yuzmemory\store\` (D1, `MAP.md`).
- Single checked-in version source: root `VERSION` (`X.Y.Z` bounded counter, read
  dynamically by `pyproject.toml`, `/health`, and scripts; Citadel tag-aware concept).
- Write only inside `C:\Apps\yuzmemory`, plus vault updates and the S1 allowlisted
  per-user login auto-start registration (no admin rights; Safety rule 1).
- Downloads only from `pypi.org` and `files.pythonhosted.org`, exact pinned versions with
  checksums in lockfile, releases >= 14 days old where available (Safety rule 3).
- Tests run only against throwaway DBs under `.agents-temp\<run-id>\` with shell-local
  `TEMP`/`TMP`/`TMPDIR` redirected to `.agents-temp\tmp`; never touch `data\main.db`
  except via `setup`, `backup`, `restore`, or checkpoint-end gates (Safety rules 4-5).
- PowerShell 5.1 scripts: ASCII-only, UTF-8 without BOM, LF line endings, no `&&`, no
  helper function names colliding with built-in aliases (`rd`, `ls`, `cp`, `rm`, `mv`,
  `cat`, `sort`, `sleep`).
- Not in S1: memory records, agents/tokens, dashboard UI, skills, tidy, or optional
  add-ons `O1-O14`.

## S1 File Structure (matching root `MAP.md`)

- `VERSION` — single checked-in `X.Y.Z` version source (starts at `0.1.0`).
- `pyproject.toml` + `requirements.lock` — package definition reading `VERSION`
  dynamically + hash-pinned offline-installable dependencies.
- `src\yuzmemory\__init__.py` & `version.py` — package root and single `get_version()`
  reader for `VERSION`.
- `src\yuzmemory\store\connection.py` — SQLite connection factory (WAL, `busy_timeout`,
  `foreign_keys`, FTS5 check).
- `src\yuzmemory\store\migrations.py` & `migrations\0001_init.sql` — numbered
  transactional migration runner (tracks applied versions in `schema_migrations`, never
  edits applied migrations).
- `src\yuzmemory\store\repository.py` — S1 infrastructure store operations (health probe,
  seed/count heartbeat table for restart/backup/crash proofs).
- `src\yuzmemory\store\backup.py` — live online SQLite backup (`sqlite3.Connection.backup`),
  integrity check (`PRAGMA integrity_check`), and scratch/main restore engine.
- `src\yuzmemory\api\errors.py` — uniform agent-actionable JSON error envelope
  (`code`, `message`, `hint`).
- `src\yuzmemory\api\health.py` & `app.py` & `server.py` — FastAPI app, `GET /health`,
  loopback-only Uvicorn runner with PID file under `data\`.
- `scripts\setup.ps1`, `version.ps1`, `start.ps1`, `stop.ps1`, `restart.ps1`,
  `backup.ps1`, `restore.ps1`, `autostart.ps1`, `test.ps1`, `demo-s1.ps1` — PowerShell
  5.1 operational, verification, and demo-first scripts.
- `tests\test_s1_store.py`, `test_s1_boundary.py`, `test_s1_api_lifecycle.py`,
  `test_s1_crash_backup.py`, `test_s1_autostart.py` — automated pytest suites.
- `docs\journal.md` — append-only build journal created at first `START`.

## Review Focus (Top 5 S1 Failure Modes)

1. **Port `6699` already bound or stale PID file on start/restart:** Starting when a
   dead PID file remains cleans up and starts cleanly; starting when another process owns
   `127.0.0.1:6699` fails fast with a plain actionable error instead of hanging or killing
   an unrelated process. *(Owned by `S1.3`)*
2. **Hard kill mid-write leaving `-wal`/`-shm` journals:** Force-terminating the service
   during an active write transaction and restarting replays WAL cleanly with
   `PRAGMA integrity_check = ok` and zero committed data lost. *(Owned by `S1.4`)*
3. **Backup taken during concurrent active writes:** Online backup via SQLite's backup
   API succeeds without `SQLITE_BUSY` failure or torn file copy, and restoring into a
   scratch DB matches committed row counts and passes `integrity_check`. *(Owned by `S1.4`)*
4. **Re-running or interrupting migrations:** Running migrations twice is idempotent; a
   failed migration rolls back atomically without leaving half-applied DDL or bumping
   `schema_migrations`. *(Owned by `S1.2`)*
5. **Accidental overwrite of `data\main.db` on restore:** `scripts\restore.ps1` refuses to
   overwrite `data\main.db` unless both `-ToMain` and `-Force` are supplied, and always
   takes a verified fresh pre-restore backup first. *(Owned by `S1.4`)*

## Checkpoints (S1.1 - S1.5)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S1.1` | Scaffold, version source, offline venv, and failing S1 demo | Locked `00-goal.md`, `01-skeleton.md`, `MAP.md` | Root `VERSION` (`0.1.0`), `pyproject.toml`, hash-pinned `requirements.lock`, `scripts\setup.ps1`, tag-aware `scripts\version.ps1` (`-Check`, `-Bump` once per completed checkpoint, `-Set 1.0.0` at S8.6, `phase-x-pass` tags at phase ends), `scripts\test.ps1` (with `.agents-temp\tmp` isolation), and demo-first `scripts\demo-s1.ps1` (intentionally red until S1 completes) | `S1.2`: runnable `.venv`, tested version helper, test runner, and failing `demo-s1.ps1` | `powershell -NoProfile -File scripts\setup.ps1` exits 0; `powershell -NoProfile -File scripts\version.ps1 -Check` prints `0.1.0`; scratch-repo test confirms `version.ps1 -Bump` advances `0.1.0 -> 0.1.1` and respects `v*` tags without touching real `VERSION`; `powershell -NoProfile -File scripts\test.ps1` exits 0; `powershell -NoProfile -File scripts\demo-s1.ps1` exits non-zero (expected red before build) |
| `S1.2` | Single data-access layer, SQLite WAL migrations, and boundary guard | `S1.1` venv and test runner | `src\yuzmemory\store\` (`connection.py`, `migrations.py`, `0001_init.sql`, `repository.py`) enabling WAL + `busy_timeout` + FTS5 check, atomic idempotent migrations, and `tests\test_s1_boundary.py` proving zero `sqlite3`/SQL outside `src\yuzmemory\store\` | `S1.3`: tested `store\` package and passing boundary guard | `powershell -NoProfile -File scripts\test.ps1 -Filter "s1_store or s1_boundary"` passes (WAL + FTS5 verified, double-migration idempotent, failed-migration rollback clean, boundary scan 0 violations) |
| `S1.3` | Loopback REST service (`127.0.0.1:6699`), health, error envelope, and lifecycle scripts | `S1.2` data-access layer | `src\yuzmemory\api\` (`app.py`, `health.py`, `errors.py`, `server.py`) and `scripts\start.ps1`, `stop.ps1`, `restart.ps1`; `GET /health` returns status, `VERSION`, and schema version; uniform JSON error envelope; loopback-only listener (`127.0.0.1`, default port `6699`, honoring `YUZMEMORY_PORT` / `-Port` override for isolated scratch and S8.4 clean-clone runs so live `6699` is never disturbed); stale-PID and port-conflict handling | `S1.4`: running, restartable loopback API bound strictly to `127.0.0.1:6699` (configurable via `YUZMEMORY_PORT` for scratch runs) | `powershell -NoProfile -File scripts\test.ps1 -Filter s1_api_lifecycle` passes: offline-safe start, `GET /health` on `127.0.0.1:6699` returns 200 with matching `VERSION`, `Get-NetTCPConnection` confirms loopback-only (`127.0.0.1:6699`, no `0.0.0.0`/`::`), `YUZMEMORY_PORT` scratch-port override works without touching `6699`, stop + restart preserves probe row, stale PID recovers, port-in-use fails cleanly |
| `S1.4` | Crash-safe writes, live online backup, and scratch/main restore | `S1.3` running loopback service | `src\yuzmemory\store\backup.py`, `scripts\backup.ps1`, `scripts\restore.ps1`; online SQLite backup safe during concurrent writes; scratch restore count & integrity verification; `-ToMain -Force` guard with mandatory pre-restore backup; mid-write hard-kill recovery proof | `S1.5`: proven crash recovery and live backup/restore tooling | `powershell -NoProfile -File scripts\test.ps1 -Filter s1_crash_backup` passes: hard kill mid-write restarts with `PRAGMA integrity_check = ok`; live backup during active writes restores into `.agents-temp\<run-id>\` with exact row count match; restore to main without `-ToMain -Force` is refused |
| `S1.5` | Per-user login auto-start (no admin) and full S1 exit proof | `S1.4` crash-safe, backup-verified service | `scripts\autostart.ps1` (probe default: per-user Windows Task Scheduler logon task; fallback: per-user Startup folder shortcut — zero admin rights, existing entry backed up first into durable git-ignored `data\backups\external\s1-autostart\`), full `scripts\demo-s1.ps1` wired and green, `MAP.md` synced to real files | **S2 (Remember):** a running, login-started, crash-safe store, a single data-access layer, and a green test harness | `powershell -NoProfile -File scripts\test.ps1` passes (all S1 suites including `test_s1_autostart.py`); `powershell -NoProfile -File scripts\demo-s1.ps1` exits 0 with all 8 S1 exit proofs reported PASS; `MAP.md` matches actual files; `phase-1-pass` tag ready |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S1.1 -> S1.2`:** `yuzmemory.version.get_version() -> str`; `scripts\test.ps1 [-Filter <expr>]` runs pytest with `TEMP`/`TMP`/`TMPDIR` pointed at `.agents-temp\tmp`.
- **`S1.2 -> S1.3`:** `store.connection.open_db(db_path: Path) -> sqlite3.Connection`; `store.migrations.apply_migrations(db_path: Path) -> int` (returns latest applied version); `store.repository.check_health(db_path: Path) -> dict`; `store.repository.write_probe(db_path: Path, key: str, value: str) -> int` / `count_probes(db_path: Path) -> int`.
- **`S1.3 -> S1.4`:** `GET /health -> 200 {status, version, schema_version, db_ok}`; `scripts\start.ps1 [-DbPath <path>] [-Port <int>]`, `scripts\stop.ps1`, `scripts\restart.ps1`; error responses return `{error: {code, message, hint}}`.
- **`S1.4 -> S1.5`:** `scripts\backup.ps1 [-DbPath <path>] [-OutDir <path>]` outputs backup file path and SHA-256; `scripts\restore.ps1 -BackupFile <path> [-ToScratch <path> | -ToMain -Force]`.
- **`S1.5 -> S2`:** Matches locked `01-skeleton.md` `S1 -> S2` handoff verbatim: running loopback service on `127.0.0.1:6699`, per-user login auto-start, single `src\yuzmemory\store\` data-access layer with boundary check, numbered migrations, health, crash-safe writes, live backup/restore, and green `scripts\test.ps1` + `scripts\demo-s1.ps1`.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S1)

| Locked S1 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Start with the network off and see health | `S1.1` (offline lockfile), `S1.3`, `S1.5` (`demo-s1.ps1`) |
| Stop and start, data still there | `S1.3`, `S1.5` |
| Verify per-user login auto-start registration works without admin rights | `S1.5` |
| Kill the service mid-write and restart with no database corruption | `S1.4`, `S1.5` |
| Take a backup during active writes, restore into a scratch copy, and verify counts match | `S1.4`, `S1.5` |
| The test harness is green | `S1.1`-`S1.5` (`scripts\test.ps1`) |
| Boundary check finds no database access or SQL outside the data-access layer | `S1.2`, `S1.5` |
| Listener check shows the service listens only on `127.0.0.1:6699` | `S1.3`, `S1.5` |
