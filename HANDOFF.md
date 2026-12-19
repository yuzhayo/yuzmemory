# HANDOFF - YuzMemory

The project's handoff. **Overwrite this file; do not append to it.** Whoever finishes a
chunk of work rewrites it, so the next session - different chat, different agent,
different day - knows what to do without the commander explaining.

The vault at `C:\Apps\obsidian\vault` holds memory and engineering law. Its `02-state\05-now.md`
is the latest-work board across all projects (this project owns one row there), not this
project's handoff. Read this file for what yuzmemory is doing;
read the vault for how to work and who the commander is.

_Last updated: 2026-12-19 by Gemini Web_

## Product in one line

A shared brain for the commander's agents (OpenCode local; Gemini, GPT, Claude on the web
through the PC agent) on this PC. Agents save and recall memory and skills so they improve
with use; the commander reviews from a web dashboard at `http://127.0.0.1:6699`. At the
end it absorbs the Obsidian vault, which then retires. Command and tool name: `yuzmemory`.

Current job: the PLAN, not the app. Build has NOT started. `plan\00-goal.md` and
`plan\01-skeleton.md` are **LOCKED** (`+R`), and all 8 phase checkpoint maps (`S1`–`S8`,
44 checkpoints) are reviewed, dry-run hardened, and ready for todo-list expansion. Read
the real plan files before answering; never guess. Who he is and how to work with him:
vault `01-law\06-operator.md`.

## What changed 2026-12-19

- **Phase S8 audit Should-Fix items patched (8 items across `S8.1`–`S8.6`, committed
  & pushed — ALL 8 Blockers + ALL 14 Should-Fix items across S1–S8 CLOSED):**
  1. `S8.1.6`: excluded synthesized `operator_digest_id` from `.md` `imported_count` /
     `updated_count` / `unchanged_count` so count accounting matches `expected_count`.
  2. `S8.2`: fixed architecture routes `POST /v1/records/search` -> `POST /v1/search`
     and `POST /v1/recall/auto` -> `POST /v1/recall`.
  3. `S8.3.9` & `S8.1.9`/`S8.2.9`/`S8.4.9`/`S8.5.7`: removed nonexistent `s1_version`
     filter and standardized all S8 checkpoint closeout todos to sync `MAP.md` +
     `AGENTS.md`, run `scripts\version.ps1 -Check`, and run the full `scripts\test.ps1`.
  4. `S8.4`: replaced undefined `YUZMEMORY_DATA_DIR` with S1's `YUZMEMORY_DB_PATH`,
     replaced `data\main.db` mtime checks with live `127.0.0.1:6699/health` + listener
     PID checks, upgraded `S8.4.2` to offline bootstrap smoke in `.agents-temp\`, and
     made `S8.4.5` OpenCode live-wiring probe required.
  5. `S8.5.2` & `S8.6.1`: pinned 1-decimal `max_hot_cap_pct` formatting across Python
     (`f"{max_hot_cap_pct:.1f}"`) and PowerShell 5.1 (`ToString('F1', InvariantCulture)`).
  6. `S8.5.4` & `S8.5.8`: added `data\trial-start.txt` UTC ISO timestamp so
     `real-use-check.ps1` passes `--since` and excludes earlier staged setup runs.
  7. `S8.6.2` & `S8.6.8`: tightened `v1.0.0` `plan/checkpoints/` archive guard from
     `-ge 44` to `-eq 52` (44 todo lists + 8 phase maps), and fixed `S8.6.6` log scan
     pattern (`-Pattern 'ym_cmd_','ym_agt_'`) plus single-quoted `-Command '...'` across
     `S8.1`–`S8.6`.
  8. `S8.6.9` & `S8.6.10`: moved final `docs\journal.md` release summary write into
     `S8.6.9` before the archive commit so `S8.6.10` ends with genuinely empty
     `git status --short`.
- **Phases S2–S7 audit Should-Fix items patched (6 items across 11 plan files, committed
  & pushed):**
  1. `S2.3.5`: extended `assert_no_secrets` to cover `stable_id`, `links`, and `session_id`.
  2. `S2.5` & `S8.1`: expanded `test_s2_boundary.py` AST guard to block all server-side
     storage/domain packages (`store`, `records`, `security`, `handoffs`, `recall`,
     `skills`, `inbox`, `tidy`, `importer`, `eval`) from `cli\`/`mcp\`, and removed
     `S8.1`'s contradictory `api\` restriction.
  3. `S4.4.1`: clarified `YUZMEMORY_TEST_PORT` -> `YUZMEMORY_PORT` handoff to
     `verify_plugin.ts`.
  4. `S6.2.5`: pinned `422 invalid_approve_unpinned` for `approve_unpinned=True` on
     `record_pin` proposals.
  5. `S6.5.5`: pinned `.venv\Scripts\yuzmemory.exe` and timestamped `.bak` backup naming
     in `install-playbook.ps1`.
  6. `S7.2.5`, `S7.3.4`, & overview maps (`S3`, `S4`, `S7`): added lock-safe
     `retire_stale_skill` + `target_type` dispatch for `StaleCandidate(target_type="skill")`
     and synced `Checkpoint Interfaces` across `S3-start-warm.md`, `S4-push.md`, and
     `S7-tidy.md`.
- **All 8 audit blockers fixed across S1–S8 (`16` plan files updated, verified `0`
  blocker pattern hits, committed & pushed):** Resolved all 8 verified blockers from the
  independent Claude + Gemini audits (plus 3 related `S6.2`/`S8.1` catches):
  - **B1 (`S8.1`, `S6.2`):** Aligned `S8.1` with real S1–S7 symbols (`store\connection.py`,
    `0002_memory_core.sql`, `security.secrets.scan_for_secrets`, `emit_timeline_event`
    `action=`), standardized `'importer'` as a plain system actor string gated by the
    commander-only route (matching `'tidy'`), fixed `S6.2:48` (`principal.id`), fixed
    `S8.1.5` valid record kinds, and added `db_path` to `import_vault`/`verify_parity`.
  - **B2 (`S5.1`, `S8.5`):** Pinned `timeline_events.action` strings (`'edit'`, `'undo'`,
    `'hard_delete'`, `'recall_verdict'`) in both `S5.1` and `S8.5`, computed hot-tier
    fullness strictly from `context_loads` (`used_chars`, `cap_chars`), and renamed
    `hot_fullness_pct` -> `max_hot_cap_pct` / `MAX_HOT_CAP_PCT`.
  - **B3 (`S8.4.7`, `S8.6.7`):** Replaced non-existent `yuzmemory status --json` with
    real `/health` + `--version` checks.
  - **B4 (`S8.1`, `S8.2`, `S8.5`):** Replaced `Typer` references with `argparse`
    subparsers honoring the shared `S2.5`/`S3.4`/`S4.3` parent-parser contract.
  - **B5 (`S8.1.1`, `S8.6.4`, `S8.6.6`):** Separated repeatable scratch-fixture
    `demo-s8.ps1` (`11/11 PASS`) from live retirement (`S8.6.5`) and live `v1.0.0`
    tag/archive gates (`S8.6.7`–`S8.6.9`).
  - **B6 (`S8.3.1`, `S8.3.6`):** Pinned all 5 live allowlisted targets (including
    `C:\Apps\gemnini\gemini-pc-agent-v1.7.0\AGENT_RULES.md`, `memory.md`, and
    `C:\Users\YUZHA\.config\opencode\opencode.json`) and added negative vault-read
    checks in `S8.3.6`.
  - **B7 (`S2.6`, `S3.5`, `S4.5`, `S5.6`, `S6.6`, `S7.5`):** Fixed PowerShell 5.1
    `Select-String` log-scan regex (`-Pattern 'ym_cmd_','ym_agt_'`).
  - **B8 (`S1.5.3`):** Fixed invalid `\"` quote escape in `schtasks.exe /TR`.
- **Phase S8 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S8.1`–`S8.6`, 55 single-action todos total, committed & pushed) — ALL
  44/44 CHECKPOINT TODO LISTS COMPLETE (`392` todos total):** Expanded all 6 Phase S8
  checkpoints from `S8-absorb-and-ship.md` into zero-guess micro-recipe todo lists
  following `01-law/23-yuzmemory-checkpoint-expansion.md`:
  `S8.1-vault-importer-filter-digest.md` (9 todos, `0.4.8`),
  `S8.2-parity-full-import-warm-start.md` (9 todos, `0.4.9`),
  `S8.3-repoint-agents-disable-bridge.md` (9 todos, `0.5.0` bounded rollover),
  `S8.4-readme-clean-clone-final-scenario.md` (9 todos, `0.5.1`),
  `S8.5-real-use-eval-harness-gate.md` (9 todos, `0.5.2`), and
  `S8.6-retire-vault-release-v1-archive-plan.md` (10 todos, `-Set 1.0.0`). Fixed all 7
  blind-executor dry-run catches (`06-operator.md#digest` distinct `source_path` +
  `stable_id`-first lookup preventing digest/full-note overwrite on re-import, shared
  deterministic `select_sample_paths` between `import_vault(sample_only=True)` and
  `verify_parity`, explicit `@($manifestEntries)` array wrapping for PowerShell 5.1
  `ConvertTo-Json -Depth 10`, offline `PIP_NO_INDEX=1` + `PIP_FIND_LINKS` clean-clone
  setup & CLI-based live-6699 checks, zero-migration `timeline_events` recall-verdict
  storage + `POST /v1/eval/recall-verdicts` + `yuzmemory eval verdict`, flat ASCII
  `canonical_payload` SHA-256 verification across Python and PowerShell 5.1, and writing
  the final Obsidian retirement pointer in `S8.6.5` BEFORE `retire-vault.ps1` sets
  `+R`). No source code written yet (**44/44 checkpoints / 392 todos** pushed; ready for
  independent different-agent review gate before build starts at `S1.1.1`).
- **Phase S7 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S7.1`–`S7.5`, 44 single-action todos total, committed & pushed):** Expanded
  all 5 Phase S7 checkpoints from `S7-tidy.md` into zero-guess micro-recipe todo lists
  following `01-law/23-yuzmemory-checkpoint-expansion.md`:
  `S7.1-tidy-schema-lock-safe-detectors.md` (9 todos, `0.4.3`),
  `S7.2-history-preserving-ops-and-undo.md` (9 todos, `0.4.4`),
  `S7.3-auto-manual-tidy-runner.md` (9 todos, `0.4.5`),
  `S7.4-tidy-api-cli-mcp-inbox-ui.md` (9 todos, `0.4.6`), and
  `S7.5-e2e-tidy-s7-demo.md` (8 todos, `0.4.7`). Fixed all 6 blind-executor dry-run
  catches (`claimed_absorbed` cluster guard preventing overlapping transitive merges and
  excluding merged IDs from same-plan `stale_items`/`hot_unpins`, `sqlite_master` pre-0007
  guard in `record_merges` `PURGE_REGISTRY` handler, `PIN_LOCK` + `assert_pin_fits` cap
  guard when merging into a pinned survivor, graceful `repin_skipped_hot_full` on
  `undo_merge` when hot tier is full, unordered-pair `{target_id, absorbed_id}` pending
  proposal deduplication in Manual mode, and `resolve_project` `404` validation on
  `/v1/tidy/run`). No source code written yet (**38/44 checkpoints / 337 todos** pushed;
  6 checkpoints remaining: Phase S8 `S8.1`–`S8.6`).
- **Phase S6 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S6.1`–`S6.6`, 56 single-action todos total, committed & pushed):** Expanded
  all 6 Phase S6 checkpoints from `S6-learn.md` into zero-guess micro-recipe todo lists
  following `01-law/23-yuzmemory-checkpoint-expansion.md` (`using-superpowers`,
  `writing-plans`, `builder-check-prompt`, `verification-before-completion`, plus fresh
  `frontend-design` drafting-ledger spec for `S6.4`):
  `S6.1-skills-schema-outcomes-locks.md` (10 todos, `0.3.7`),
  `S6.2-auto-manual-inbox-router.md` (9 todos, `0.3.8`),
  `S6.3-skill-index-api-doors.md` (10 todos, `0.3.9`),
  `S6.4-inbox-skills-health-ui.md` (10 todos, `0.4.0` bounded rollover),
  `S6.5-canonical-playbook.md` (9 todos, `0.4.1`), and
  `S6.6-e2e-learning-s6-demo.md` (8 todos, `0.4.2`). Fixed all 8 blind-executor dry-run
  catches (`UNIQUE(project_id, name_norm)` -> `409 skill_already_exists` mapping,
  `sqlite_master` pre-0006 guards in S6 `PURGE_REGISTRY` handlers & `list_active_skills`
  with project-first ordering, built-in `record_save` undo handler registered directly in
  `records\undo.py`, `approve_proposal` stale-marking on `skill_already_exists` collisions
  and non-mutation on failed apply, HTTP `202` handling in `YuzMemoryHttpClient` & CLI
  queued-proposal output, dedicated `POST /skills/{id}/proposals/{proposal_id}/approve|reject`
  routes returning refreshed `partials\skill_detail.html` in place, S5.5 mode-switch test
  sync + `web\` AST guard extended with `skills`/`inbox`, `IndexOf`-based marker slicing
  in `install-playbook.ps1` immune to regex `$` interpolation, and bounded max-3-tries
  `-LiveOpenCode` probe). No source code written yet (**33/44 checkpoints / 293 todos**
  pushed; 11 checkpoints remaining).
- **Phase S5 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S5.1`–`S5.6`, 54 single-action todos total, committed & pushed):** Expanded
  all 6 Phase S5 checkpoints from `S5-review.md` into zero-guess micro-recipe todo lists
  following `01-law/23-yuzmemory-checkpoint-expansion.md` (`using-superpowers`,
  `writing-plans`, `builder-check-prompt`, `verification-before-completion`, plus fresh
  two-pass `frontend-design` drafting-ledger spec for `S5.2`–`S5.5`):
  `S5.1-timeline-undo-purge-api.md` (10 todos, `0.3.1`), `S5.2-web-shell-htmx-timeline.md`
  (9 todos, `0.3.2`), `S5.3-memory-screen-test-recall.md` (9 todos, `0.3.3`),
  `S5.4-agents-projects-screen.md` (9 todos, `0.3.4`), `S5.5-health-backup-screen.md`
  (9 todos, `0.3.5`), and `S5.6-e2e-dashboard-s5-demo.md` (8 todos, `0.3.6`). Fixed all
  18 review + blind-executor dry-run catches (async `httpx.AsyncClient` `WebApiClient`
  with `ASGITransport` in `TestClient` and real loopback in Uvicorn preventing
  single-worker deadlocks, hash-pinned `jinja2` + `python-multipart` in
  `requirements.lock`, committed SHA-256-verified `htmx.org@2.0.4` + zero external URL
  guard, htmx 2.x `responseHandling` meta config so `400`/`409`/`422`/`423` inline alerts
  swap cleanly, atomic `undo_id` returned on `PUT /v1/records/{id}` / `/archive` /
  `/unpin`, exact `GET /v1/records` & `POST /v1/search` `scope` filter matrix,
  `unarchive_record_row` re-indexing `records_fts` + cap-safe `was_pinned` restore,
  transactional 7-table `PurgeRegistry` purging inbound+outbound `record_links` &
  scrubbing `recall_logs` JSON snippets, idempotent `source_key` S2–S4 timeline backfill,
  `backups_dir = db_path.parent / "backups"` scratch isolation + missing-dir `last_backup=None`,
  `409 agent_already_exists` mapping, `await request.form()` checkbox parsing so empty
  `allowed_projects` never 422s, `Cache-Control: no-store` one-time token reveal,
  Jinja2 XSS escaping + zero secret echo, HTTP-only "Test recall" `dry_run=True`,
  distinctive daylight drafting-ledger `frontend-design` palette/typography, self-contained
  `S5.1.3` migration check, and real-Uvicorn 12-slot `demo-s5.ps1` + post-bump `0.3.6`
  re-verification). No source code written yet (**27/44 checkpoints / 237 todos** pushed;
  17 checkpoints remaining).
- **Phase S4 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S4.1`–`S4.5`, 44 single-action todos total, committed & pushed):** Expanded
  all 5 Phase S4 checkpoints from `S4-push.md` into zero-guess micro-recipe todo lists
  following `01-law/23-yuzmemory-checkpoint-expansion.md` (`using-superpowers`,
  `writing-plans`, `builder-check-prompt`, `verification-before-completion`):
  `S4.1-settings-logs-store.md` (9 todos, `0.2.6`), `S4.2-auto-recall-engine.md` (9
  todos, `0.2.7`), `S4.3-rest-api-cli-recall.md` (9 todos, `0.2.8`),
  `S4.4-opencode-plugin-installer.md` (9 todos, `0.2.9`), and
  `S4.5-e2e-live-opencode-s4-demo.md` (8 todos, `0.3.0`). Fixed all 18 review +
  blind-executor dry-run catches (verified `node v26.12.1` native TS + zero npm deps,
  defensive `redact_text` on `prompt_excerpt` & hit snippets inside `store\recall_repo.py`,
  atomic `BEGIN IMMEDIATE` `insert_context_load_if_missing`, empty `allowed_project_ids`
  `IN ()` guard, `'shared'` `422` + missing `404` pause validation, explicit `"fix"` /
  `"fix it"` small-talk trap fixed while preserving `"fix the auth bug"`, strict
  `sanitize_prompt` order stripping fenced code & stack traces BEFORE `600`-char slice,
  SQLite FTS5 `bm25()` `min_score=0.0`, acyclic `Fts5SearchBackend` + pinned-ID dedupe,
  single nonce-bound `wrap_untrusted` avoiding double-wrapping, `POST /v1/recall` strict
  `404` vs plugin `fallback_to_shared`, commander-only pause endpoints + agent-scoped
  `403` log guard, CLI Windows path resolution via `/v1/projects/resolve` before `PUT`,
  post-success `/v1/search` telemetry with `channel="cli"|"mcp"`, async `context` hook
  with `AbortSignal.timeout(2000)` + `OFFLINE_NOTICE` + paused hot-only delivery,
  lossless Python `utf-8-sig` `install-plugin.ps1` preserving `obsidian-bridge`, offline
  default `demo-s4.ps1` + `-LiveOpenCode` `ORBIT-7429` probe, and post-rollover `0.3.0`
  re-verification). No source code written yet (**21/44 checkpoints / 183 todos** pushed;
  23 checkpoints remaining).
- **Phase S3 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S3.1`–`S3.5`, 44 single-action todos total, committed & pushed):** Expanded
  all 5 Phase S3 checkpoints from `S3-start-warm.md` into zero-guess micro-recipe todo
  lists using `writing-plans`, `builder-check-prompt`, and
  `verification-before-completion`: `S3.1-handoffs-schema-service.md` (9 todos),
  `S3.2-hot-context-cap-pins.md` (9 todos), `S3.3-rest-api-context-parallel.md` (9
  todos), `S3.4-cli-mcp-warm-start.md` (9 todos), and `S3.5-e2e-parallel-s3-demo.md` (8
  todos). Fixed all 18 review + blind-executor dry-run catches (canonical 20-char UTC
  `expires_at` normalization rejecting naive timestamps, empty `allowed_project_ids`
  short-circuit avoiding SQLite `IN ()` error, blank-body `422` + missing-task `404` +
  idempotent close + empty-history `[]`, exact header-inclusive `8000`-char additive
  `HotContextConfig` budget sum `1800+960+2300+560+1000+1200+180 == 8000` with 2-pass
  meter convergence, `_row_to_record` pin hydration + `is_archived=0` filter + pinned
  `PUT /v1/records/{id}` cap guard, idempotent pin/unpin + `exclude_record_id`,
  `build_hot_context` read-scope `403` guard + explicit `"shared"` deduplication,
  `PIN_LOCK` `RLock` preventing pinned-save races, blank/`'shared'` handoff `422`,
  per-thread `httpx.Client` in parallel stress test + PS5.1-safe Python `ThreadPoolExecutor`
  in `demo-s3.ps1`, pin/unpin scope fullness without logging `context_loads`, shared
  `argparse` parent parser for `--json` placement + exact text/JSON context output,
  exact MCP tool signatures + AST check blocking `recall\`/`handoffs\` imports in
  `cli\`/`mcp\`, `utf-8-sig` BOM stripping on `--body-file`, and live project-less warm
  start + post-bump `0.2.5` test re-run). No source code written yet (**16/44 checkpoints
  / 139 todos** pushed; 28 checkpoints remaining).
- **Phase S2 zero-guess micro-recipe todo lists expanded, reviewed, and dry-run
  hardened (`S2.1`–`S2.6`, 53 single-action todos total, committed & pushed):** Expanded
  all 6 Phase S2 checkpoints from `S2-remember.md` into zero-guess micro-recipe todo
  lists using `writing-plans`, `builder-check-prompt`, and
  `verification-before-completion`: `S2.1-schema-identities-projects.md` (9 todos),
  `S2.2-secrets-redaction-untrusted.md` (8 todos), `S2.3-records-locks-fts5.md` (9
  todos), `S2.4-rest-api-doors.md` (9 todos), `S2.5-cli-mcp-boundary.md` (10 todos),
  and `S2.6-e2e-restart-s2-demo.md` (8 todos). Fixed all 18 review + blind-executor
  dry-run catches (exact `0002_memory_core.sql` columns/PKs/FKs, strict `os.sep` path
  boundary + relative `commondir` worktree resolution, safe commander bootstrap,
  `RedactingFormatter` preserving Uvicorn 5-tuple `AccessFormatter` + redacting
  tracebacks, Base64 Bearer + non-false-positive colon secret regex, unconditional
  `<<<`/`>>>` marker neutralization, `bm25() ASC` positive score + 16-token cap + `or`
  mode, `record_links` update support, strict `project_id=None -> ["shared"]` scope,
  `404 project_not_found` on unregistered project, DB-adjacent `tokens_dir` isolation,
  project slug/duplicate conflicts, unified `requirements.lock` regeneration with `mcp`,
  UTF-8 CLI stdout/stderr reconfiguration, dedicated non-commander `opencode.token` +
  exact OpenCode `"type": "local"` MCP schema, live causal setup ordering, and non-empty
  log-scan guard). No source code written yet (**11/44 checkpoints / 95 todos**
  expanded; 33 checkpoints remaining).
- **Phase S1 todo lists expanded, reviewed, and micro-recipe hardened (`S1.1`–`S1.5`,
  42 single-action todos total, committed & pushed):** Expanded all 5 Phase S1
  checkpoints from `S1-foundation.md` into zero-guess single-action todo lists using
  `writing-plans`, `builder-check-prompt`, and `verification-before-completion`:
  `S1.1-scaffold-version-demo.md` (9 todos), `S1.2-store-migrations-boundary.md` (8
  todos), `S1.3-api-health-lifecycle.md` (9 todos), `S1.4-crash-backup-restore.md` (8
  todos), and `S1.5-autostart-s1-demo.md` (8 todos). Fixed 12 review bugs plus all 19
  blind-executor micro-recipe catches (offline `pip download` + `setuptools`/`wheel` +
  SHA-256 lockfile recipe, `.gitignore` `*.egg-info/`, BOM-free LF `VERSION` writes via
  `WriteAllText`, `$PSScriptRoot\..` `.venv` resolution, explicit `contextlib.closing`
  SQLite handle release, `isolation_level=None` + `complete_statement` migrations, exact
  3-rule AST boundary checker, FastAPI `lifespan` + pinned error codes, PS5.1
  `Get-CimInstance Win32_Process` PID-reuse guard, `-ErrorAction SilentlyContinue` +
  `-UseBasicParsing`, detached log redirection, microsecond backup filenames, `-wal`/
  `-shm` restore cleanup + `-ToScratch` main-DB guard, non-interactive `schtasks /F` +
  exact Startup `.cmd` fallback, 8-slot `demo-s1.ps1` contract, and annotated
  `phase-1-pass` tag push). No source code written yet.
- **Stale documentation cleanup:** Synced stale wording in `HANDOFF.md`,
  `plan\checkpoints\S3-start-warm.md`, `S5-review.md`, `S7-tidy.md`,
  `.opencode\agents\yuzmemory.md`, and Obsidian (`04-where-things-are.md`,
  `11-codebase-map.md`, `02-open-questions.md`) with Decision 1/2, `PurgeRegistry`,
  `context_loads`, task-handoff close, and the 8-phase bridge retirement rule. Locked
  `00-goal.md` and `01-skeleton.md` untouched (`+R`).
- **Dry-run simulation catches patched across S1–S8 checkpoint maps:** Traced 7
  end-to-end runtime scenarios across all 8 maps (`S1`–`S8`, 44 checkpoints) and patched
  all 7 runtime catches directly into their owning maps before todo expansion:
  (1) `POST /v1/recall` records one `context_loads` row (`channel='plugin'`) on the first
  non-`dry_run` turn of each new `session_id` (S3.3/S4.2/S4.3/S8.5);
  (2) `yuzmemory context` mints/prints `session_id` when omitted, and CLI commands honor
  `--session-id` / `YUZMEMORY_SESSION_ID` (S2.5/S3.4/S6.3/S6.5);
  (3) strict write pipeline order `Auth/Scope -> Secret Guard -> Commander Lock ->
  Auto/Manual Router`, re-check lock/deleted state (`stale`) on Inbox approval, plus
  `approve_unpinned` fallback for over-cap pinned saves (S6.2/S6.4);
  (4) `record_links` (outbound & inbound) added as the 7th seeded table in S5.1's
  `PurgeRegistry`;
  (5) acyclic import DAG: `recall\hot_context.py` reads `store\` repos directly instead
  of `records\service.py` so `records\undo.py` calls pin/unpin cleanly (S3.2/S5.1);
  (6) `YUZMEMORY_PORT` override across `start.ps1`, `cli`, `mcp`, `plugin`, and
  `final-scenario.ps1 -CleanClone` so live port `6699` is never disturbed (S1.3/S2.5/
  S4.4/S8.4);
  (7) exact S8.6 release sequence: tag & push `v1.0.0` -> verify `git ls-tree` ->
  `archive-plan.ps1` -> commit/push plan-only removal + `MAP.md` chore commit so `git
  status` ends clean.
- **Checkpoint-map review fixes applied (Claude Superpowers review + 2 commander
  decisions):** Applied all 11 map fixes and cross-phase failure-mode fixes across
  `plan\checkpoints\S1-foundation.md` through `S8-absorb-and-ship.md` (corrected total:
  **44 checkpoints**), `MAP.md`, `.opencode\agents\yuzmemory.md`, and `AGENTS.md`:
  1. **Commander Decision 1 (Manual mode):** Manual holds all agent writes — saves,
     learned items, edits, archives, pins, unpins, and skill v1/v2 proposals — while
     keeping **handoffs** and **skill outcomes** (worked/failed) live immediately
     (`commander` and system `importer` are never queued).
  2. **Commander Decision 2 (OpenCode MCP + playbook allowlist):** Safety rule 1 now
     allowlists backed-up non-admin OpenCode MCP (`opencode.json`) and playbook
     (`AGENTS.md`) registration in S2/S4/S6, with all external backups stored in durable
     git-ignored `data\backups\external\` (never scratch `.agents-temp\`).
  3. **7-day real-use measurability & cross-phase hardening:** Added `agent_id`,
     `session_id`, `channel`, and redacted `prompt_excerpt` across `context_loads`
     (S3), `recall_logs` + search logging (S4), `session_id` on saves (S2), and
     `citations` (`memory_cite`/`yuzmemory cite`, S6); added pluggable `PurgeRegistry`
     for hard-delete (S5.1 seeded, S6.1 & S7.2 registered) plus merged-ID survivor
     resolution; made `0002` & `0006` forward-compatible (`stable_id` unique,
     `agents.revoked_at`, non-agent actors, open-ended `proposal.kind`); added explicit
     project add/alias (S2.4/S2.5/S5.4), task-handoff `close` + MCP `handoff_list`
     (S3.1/S3.4), hard-bounded auto-built hot-tier sections (S3.2), shared
     `emit_timeline_event` + S2–S4 backfill (S5.1), commander-locked `06-operator.md`
     digest & Manual-safe `actor='importer'` (S8.1/S8.2), `MAP.md` ownership alignment
     (`inbox\`, `eval\`, `store\import_repo.py`, `store\eval_repo.py`,
     `security\locks.py`), unified `POST /v1/recall` `dry_run` + field names, HTTP-only
     Test recall, principal-scoped `list_latest_work`, and checkpoint-level `VERSION`
     bump cadence + `v1.0.0` tag content verification before `.agents-temp` archive.
- **Phase S8 checkpoint map expanded (`plan\checkpoints\S8-absorb-and-ship.md`) — ALL 8
  PHASE CHECKPOINT MAPS COMPLETE (`S1`–`S8`, 44 checkpoints total):** Broke locked Phase
  S8 (Absorb and ship) into 6 checkpoints (`S8.1`–`S8.6`) covering idempotent filtered
  vault import + shared-scope routing + pinned `06-operator.md` digest + secret-skip
  reporting, sample parity & full import + project-less warm start, backed-up OpenCode +
  web-agent repointing with `obsidian-bridge` disabled (not deleted) and vault kept
  writable, root `README.md` + one-command clean-clone v1.0 Definition-of-Done final
  scenario (Auto + Manual), 7-day real-use check harness & evaluation gate, and
  post-trial retirement (`obsidian-bridge` removal + vault read-only), `v1.0.0` release
  tag, and `.agents-temp\plan-archive-v1.0.0\` plan archive. No todo lists or code
  written yet.
- **Phase S7 checkpoint map expanded (`plan\checkpoints\S7-tidy.md`):** Broke locked
  Phase S7 (Tidy) into 5 checkpoints (`S7.1`–`S7.5`) covering
  `0007_tidy_runs_and_merges.sql`, lock-safe within-scope duplicate/stale/cap-pressure
  detectors, history-preserving merge/archive/unpin operations with full undo (including
  merge undo), Auto/Manual tidy runner integrated with S6's Inbox (Auto applies with
  undo; Manual queues deduplicated proposals), REST/CLI/MCP/Inbox UI tidy doors, and
  full S7 exit proof (`demo-s7.ps1`). No todo lists or code written yet (expanding one
  by one per commander instruction).
- **Phase S6 checkpoint map expanded (`plan\checkpoints\S6-learn.md`):** Broke locked
  Phase S6 (Learn) into 6 checkpoints (`S6.1`–`S6.6`) covering
  `0006_skills_and_inbox.sql`, versioned skills + worked/failed outcomes + commander
  locks + duplicate flags + secret guard, Auto/Manual switch (clean-boot default Auto;
  Manual holds all agent saves/learned items including plain/pinned saves while handoffs
  always go live immediately), bounded lightweight skill index in hot context, REST/MCP/
  CLI learning doors, Inbox + Skills + Health Auto/Manual UI screens (strict `web\` ->
  `api\` boundary), three-way canonical playbook (including pinning and ID citation), and
  full S6 exit proof including live OpenCode + scripted web-agent CLI wiring
  (`demo-s6.ps1`). No todo lists or code written yet (expanding one by one per commander
  instruction).
- **Phase S5 checkpoint map expanded (`plan\checkpoints\S5-review.md`):** Broke locked
  Phase S5 (Review) into 6 checkpoints (`S5.1`–`S5.6`) covering
  `0005_timeline_and_undo.sql`, chronological activity timeline, undoable edit/archive/
  unpin corrections, confirmed permanent owner hard-delete, server-rendered Jinja2 +
  vendored offline htmx dashboard (`web\` strict HTTP client of `api\`, styled via
  `frontend-design`), Memory screen (browse/search/scope filter, history, secret-guarded
  edits, lock/unlock, "Test recall" via S4 `dry_run`), Agents & Projects screen (token
  shown once, scopes/shared-write, per-project auto-recall toggle, revoke), Health &
  Backup screen (counts, fullness, last backup, "Backup now", global auto-recall pause),
  and full S5 exit proof (`demo-s5.ps1`). No todo lists or code written yet (expanding
  one by one per commander instruction).
- **Phase S4 checkpoint map expanded (`plan\checkpoints\S4-push.md`):** Broke locked
  Phase S4 (Push) into 5 checkpoints (`S4.1`–`S4.5`) covering
  `0004_recall_settings_and_logs.sql`, global/per-project pause state and structured
  recall logs, server-side per-turn keyword auto-recall (`recall\auto_recall.py`
  adopting `opencode-bridge` proven defaults with bilingual English/Indonesian small-talk
  filter, messy-input sanitizer, unbreakable untrusted framing, and `dry_run` preview
  support for S5), REST/CLI recall & pause controls, thin OpenCode V2 plugin (`plugin\`)
  with one-line `"memory offline"` fail-open notice and backed-up allowlisted installer,
  and full S4 exit proof (`demo-s4.ps1`). No todo lists or code written yet (expanding
  one by one per commander instruction).
- **Phase S3 checkpoint map expanded (`plan\checkpoints\S3-start-warm.md`):** Broke locked
  Phase S3 (Start warm) into 5 checkpoints (`S3.1`–`S3.5`) covering
  `0003_handoffs_and_pins.sql`, versioned secret-guarded default/task handoffs,
  auto-built cross-project latest-work list, capped hot-context assembler with fullness
  meter and long-handoff trimming, project-less warm start, pin/unpin lifecycle, REST
  API parallel write safety, MCP + `yuzmemory` CLI warm-start doors, and full S3 exit
  proof (`demo-s3.ps1`). No todo lists or code written yet (expanding one by one per
  commander instruction).
- **Phase S2 checkpoint map expanded (`plan\checkpoints\S2-remember.md`):** Broke locked
  Phase S2 (Remember) into 6 checkpoints (`S2.1`–`S2.6`) covering `0002_memory_core.sql`,
  identities/scopes/canonical project resolution, secret guard + log redaction +
  unbreakable untrusted wrapper, versioned note-shaped records + commander locks + FTS5
  search, REST API, `yuzmemory` CLI + MCP stdio doors, and full S2 exit proof (`demo-s2.ps1`).
  No todo lists or code written yet (expanding one by one per commander instruction).
- **Phase S1 checkpoint map expanded (`plan\checkpoints\S1-foundation.md`):** Broke locked
  Phase S1 (Foundation) into 5 checkpoints (`S1.1`–`S1.5`) with explicit takes-from/hands-to
  contracts, S1 file ownership matching `MAP.md`, Top 5 S1 Review Focus failure modes,
  cross-checkpoint interfaces, and full coverage of all 8 locked S1 exit-proof clauses.
  No todo lists or code written yet (expanding one by one per commander instruction).
- **Goal & skeleton locked (`LOCKED`, read-only `+R`) and all 3 technical plan gaps
  closed (commander-approved):**
  - **Version rule (Citadel concept):** Single checked-in `VERSION` file at repo root
    (`X.Y.Z` bounded counter per `14-change-completion.md`, read dynamically by
    `pyproject.toml`, `/health`, CLI, MCP, and scripts; tag-aware `scripts\version.ps1`
    using `max(VERSION, git v* tags)`; fixed preflight order: verify -> bump `VERSION` +
    update `AGENTS.md` `Latest change` -> verify version -> commit -> push; never commit
    generated output). Written into `.opencode\agents\yuzmemory.md` and `AGENTS.md`.
  - **Root folder tree & file ownership (`MAP.md`):** Created `C:\Apps\yuzmemory\MAP.md`
    at the repo root mapping current layout, S1-S8 target folders, and enforced
    ownership boundaries (`store\` sole SQL/SQLite owner; `web\`, `mcp\`, `cli\`,
    `plugin\` strict clients of `api\`; `recall\` sole ranking/capping/small-talk engine).
    Replaced all `docs\MAP.md` references with `MAP.md`.
  - **Post-build plan archive:** Keep `plan\checkpoints\` tracked during S1-S8; after
    `v1.0.0` ships and is tagged, move `plan\checkpoints\` into
    `.agents-temp\plan-archive-v1.0.0\` (retained on disk until the commander says to
    delete it; immutable copy kept in tag `v1.0.0`).
  - **Plan lock:** Marked `plan\00-goal.md` and `plan\01-skeleton.md` `LOCKED` and
    applied read-only `+R` to both files.
- Applied all findings from the Superpowers builder review (5 commander-approved decisions
  all chosen as **(a)**, plus Blocker 5, Top 5 Review Focus proofs, missing S5/S6
  dashboard proofs, and optional add-on dependency fixes) across `plan\00-goal.md`,
  `plan\01-skeleton.md`, `.opencode\agents\yuzmemory.md`, `AGENTS.md`, and this handoff:
  1. **Manual mode clarity (Decision 1a):** Everything agents add or learn (including
     plain and pinned saves) waits in the Inbox on Manual — except handoffs, which always
     go live immediately (versioned) so fresh sessions never start cold.
  2. **Post-trial vault & bridge retirement (Decision 2a):** During the 7-day real-use
     check, the vault stays writable and `obsidian-bridge` stays disabled (not deleted) so
     rollback is lossless; both retire only after the real-use check passes.
  3. **Named write allowlist (Decision 3a):** Manual Safety rule 1 (and project
     `AGENTS.md`) now explicitly allowlists backed-up external targets for S1 (per-user
     login auto-start), S4 (OpenCode plugin slot), and S8 (OpenCode global rules + mirror,
     PC-agent `AGENT_RULES.md`/`memory.md`, `obsidian-bridge`, and post-trial vault
     read-only bit).
  4. **Project + optional task handoffs (Decision 4a):** One default project handoff loads
     in full (trimmed with truncation marker if long, full text on demand); optional named
     task handoffs appear as a name-only list loaded on demand.
  5. **Cross-project warm start after vault retirement (Decision 5a):** Hot context
     includes a pinned shared operator-rules digest (imported from `01-law/06-operator.md`
     at S8) and an auto-built cross-project latest-work list from active project handoffs,
     so project-less web sessions start warm like `load obsidian` today.
  6. **Real-use measurability & Review Focus proofs:** Added structured S4 auto-recall
     logging and S6 playbook ID citations (Blocker 5); added proofs for messy everyday
     prompts (S4), login auto-start + mid-write kill + live backup + one-line offline
     notice (S1/S4), long handoff + grown skill index against cap (S3/S6), canonical
     project resolution across subfolders/casing/worktrees (S2), secret guard across every
     write path + unbreakable untrusted wrapper (S2-S6), idempotent S8 vault import,
     missing S5/S6 dashboard proofs (create-agent token shown once, Health metrics,
     clean-boot Auto default & switch on Health), D1-D11 approval status, and corrected
     `O3`, `O4`, `O7`, `O8`, `O14` dependencies.

## What changed 2026-12-18

- D1 stays SQLite; S1 now requires one data-access layer (the only code that touches the
  database) with a boundary check, so the later PostgreSQL swap (O11) stays contained.
  Open-questions wording cleaned to the eight-phase numbering.
- Reopened `plan\00-goal.md` and `plan\01-skeleton.md` (unlocked while the commander is
  still adjusting the plan before locking for checkpoint expansion) and applied three batches of
  commander-approved refinements that preserve all 11 invariants and five screens:
  1. **Four Hermes-inspired additions:** hot-tier hard size cap + fullness meter (S2, S5),
     lightweight skill index in hot context (S4), commander lock on curated skills and
     memory rules (S2–S5), and chronological learning timeline in Inbox Auto view / S3.
  2. **OpenCode per-turn auto-recall (S2, S6):** adopted the proven
     `C:\Apps\obsidian\opencode-bridge` pattern (bounded keyword auto-recall across
     project + shared scope, quiet on small talk, pausable globally or per project,
     fail-open, untrusted-data framing) and tied `obsidian-bridge` retirement to S6.
  3. **Contradiction fixes, v1.0 usability/proofs, and optional scope (`O1-O14`):**
     versioned active handoffs (obeying Invariant 3), built-in shared scope readable by
     all projects, commander locks blocking all agent edits (Auto, tidy, and explicit),
     clear permanent confirmed owner hard-delete vs. undoable non-delete corrections,
     real client wiring proof for OpenCode + web-agent `yuzmemory` CLI, Memory "Test
     recall" preview box, S6 vault exclusion filter (`08-sessions/`, `21-AGENTS.md`,
     `README.md`, `.obsidian/`, `.trash/`) and web-agent PC-agent bootstrap repointing,
     `O6` clarified as proposals-only even on Auto, plus new optional add-ons `O13`
     (Markdown mirror / vault export) and `O14` (native PC-agent `agent_bootstrap`
     auto-recall hook). Updated `.opencode\agents\yuzmemory.md` references to `O1-O14`.
  4. **Phases split and renumbered, S1-S8:** the old S2 was too big, so it is now S2
     Remember (store and doors), S3 Start warm (hot context and handoff) and S4 Push
     (OpenCode plugin with per-turn auto-recall). The old S3-S6 became S5 Review, S6 Learn,
     S7 Tidy and S8 Absorb and ship. The S-numbers in batches 1-3 above and in the
     2026-12-16 notes below use the old S1-S6 numbering. Exit proofs are now run and
     reported by agents; the commander may re-run them but is never required to (skeleton
     Rule 2). Ability 8, D10 and S4 now say yuzmemory follows the behavior `obsidian-bridge`
     proved, through its own plugin, not its code. S8 points to the goal's definition of
     done as the final scenario.
  5. **Real-use check added:** the goal now has a short check, run on about one week of
     real work after the build, as the last gate of S8 (warm start, saves on its own, reuse
     across agents, quiet recall, self-maintaining). Agents run it; the commander may re-run
     it.
  6. **Cleanup:** `docs\` (the old P0-P13 plan and the review bundle, 545 files) was
     removed from the working tree. It is kept in git tag `plan-archive-2026-12-18`,
     pushed to origin together with the commits.
  7. **Rename: "steps" became "checkpoints":** the layers are now goal, phases, checkpoints,
     todos. Paths are `plan\checkpoints\Sx-<phase>.md` and
     `plan\checkpoints\Sx.y-<checkpoint>.md`; IDs stay Sx.y and Sx.y.z. Skill steps ("full
     steps load on demand") and the verb "steps in" are unchanged. Rename only; no other plan
     change.
  8. **Review fixes applied (commander-approved):** a different-agent review found gaps and
     the fixes went in the same day. A learned fact now reaches other agents through
     per-turn auto-recall (or hot context when pinned, with an optional pin flag, and the
     playbook limits pinning to what every session needs); the Skills screen is built in S6;
     after a failure report an agent proposes version 2; missing proofs were added to S1-S4
     and S6-S8 (loopback-only listener, untrusted marker, log scan, shared-scope write
     refusal, Manual reject, merge undo, zero vault reads on OpenCode plus repointed
     `AGENT_RULES.md`/`memory.md` check for web agents); the web-agent live proof is a
     scripted CLI run proving the command path, with real web sessions checked from the logs
     in real-use check item 1; the real-use measures (relevant, used, repaired by hand) are
     defined in the goal. Not applied: the review's "takes from previous" structure fix and
     its deferred checkpoint-expansion items.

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
- The plan is finished before the build starts: all phases, then all checkpoints, then all
  todos. Expansion is not just-in-time anymore.
- Project `AGENTS.md` was reduced to the local restriction layer and points at the agent file.
- Committed and pushed on 2026-12-16: the plan, the manual, this handoff, the review
  bundle, and the `.docs\` -> `docs\legacy-plan\` move.

## ROLES (the commander's words, most important rule right now)

- The commander sets the GOAL (`plan\00-goal.md`, LOCKED, read-only).
- Claude designs the SKELETON (`plan\01-skeleton.md`, LOCKED, read-only): the phases,
  where the end of the last phase = goal achieved. Every technical choice in it is
  Claude's to make and to write down. **Never ask the commander to decide technical
  things.** Only product behavior is his, and the goal already holds it.
- A DIFFERENT agent reviews whether the phases really reach the goal (done: reviewed and
  patched 2026-12-18/19).
- Only after that review passes and the commander locks the plan does it expand into
  checkpoints and todos. Writing those is NOT Claude's job by default.

## OPERATING MODEL (commander's words)

yuzmemory is used by AGENTS. Agents load it, write it and operate it (save, update, tidy,
maintain). The commander does NOT touch the database or the data. He opens the dashboard
to READ and REVIEW, and steps in when something looks wrong. Consequences: dashboard is a
window first; everything it can do an agent can do through the tools; every agent action
leaves a reviewable trace with undo; the system runs unattended; several agents calling
at once is normal load, with one service process owning writes.

## In flight

- Plan expansion milestone 2 **COMPLETE (44/44 checkpoints, 392 zero-guess single-action
  todos):** All 8 phase checkpoint maps (`S1`–`S8`, 44 checkpoints) and all 44 expanded
  todo lists are reviewed, dry-run hardened, committed, and pushed: **Phase S1
  (`S1.1`–`S1.5`, 42 todos, `2fde2b0`)**, **Phase S2 (`S2.1`–`S2.6`, 53 todos,
  `7fa62ae`)**, **Phase S3 (`S3.1`–`S3.5`, 44 todos, `668914b`)**, **Phase S4
  (`S4.1`–`S4.5`, 44 todos, `370e0d2`)**, **Phase S5 (`S5.1`–`S5.6`, 54 todos,
  `4dedad8`)**, **Phase S6 (`S6.1`–`S6.6`, 56 todos, `27d8ddb`)**, **Phase S7
  (`S7.1`–`S7.5`, 44 todos, `d7af0de`)**, and **Phase S8 (`S8.1`–`S8.6`, 55 todos, all 7
  dry-run catches fixed)**. Build has NOT started: no source code, no `src`, `scripts`,
  `data` or `docs\journal.md`. Next gate: independent different-agent review of all 44
  expanded todo lists against locked `00-goal.md` and `01-skeleton.md` before build
  starts at `S1.1.1`.
- The `yuzmemory` OpenCode agent at `.opencode\agents\yuzmemory.md` carries the manual:
  expansion brief, task loop, safety and build rules. Select it for plan or build work.
- The old plan and the review bundle are gone from the working tree; they live in git tag `plan-archive-2026-12-18`. Do not read or execute them in build sessions.

## Current file tree

```
C:\Apps\yuzmemory\
  AGENTS.md  HANDOFF.md  MAP.md  .git\  assets\  .agents-temp\  desktop.ini
  .opencode\agents\yuzmemory.md   the yuzmemory agent: manual, expansion brief, version/archive/build rules
  plan\
    00-goal.md               LOCKED (read-only +R)
    01-skeleton.md           LOCKED (read-only +R): eight phases S1-S8
    checkpoints\
      S1-foundation.md                   Phase S1 checkpoint map (S1.1-S1.5)
      S1.1-scaffold-version-demo.md      S1.1 todo list (9 todos)
      S1.2-store-migrations-boundary.md  S1.2 todo list (8 todos)
      S1.3-api-health-lifecycle.md       S1.3 todo list (9 todos)
      S1.4-crash-backup-restore.md       S1.4 todo list (8 todos)
      S1.5-autostart-s1-demo.md          S1.5 todo list (8 todos)
      S2-remember.md                     Phase S2 checkpoint map (S2.1-S2.6)
      S2.1-schema-identities-projects.md S2.1 todo list (9 todos)
      S2.2-secrets-redaction-untrusted.md S2.2 todo list (8 todos)
      S2.3-records-locks-fts5.md         S2.3 todo list (9 todos)
      S2.4-rest-api-doors.md             S2.4 todo list (9 todos)
      S2.5-cli-mcp-boundary.md           S2.5 todo list (10 todos)
      S2.6-e2e-restart-s2-demo.md        S2.6 todo list (8 todos)
      S3-start-warm.md                   Phase S3 checkpoint map (S3.1-S3.5)
      S3.1-handoffs-schema-service.md    S3.1 todo list (9 todos)
      S3.2-hot-context-cap-pins.md       S3.2 todo list (9 todos)
      S3.3-rest-api-context-parallel.md  S3.3 todo list (9 todos)
      S3.4-cli-mcp-warm-start.md         S3.4 todo list (9 todos)
      S3.5-e2e-parallel-s3-demo.md       S3.5 todo list (8 todos)
      S4-push.md                         Phase S4 checkpoint map (S4.1-S4.5)
      S4.1-settings-logs-store.md        S4.1 todo list (9 todos)
      S4.2-auto-recall-engine.md         S4.2 todo list (9 todos)
      S4.3-rest-api-cli-recall.md        S4.3 todo list (9 todos)
      S4.4-opencode-plugin-installer.md  S4.4 todo list (9 todos)
      S4.5-e2e-live-opencode-s4-demo.md  S4.5 todo list (8 todos)
      S5-review.md                       Phase S5 checkpoint map (S5.1-S5.6)
      S5.1-timeline-undo-purge-api.md    S5.1 todo list (10 todos)
      S5.2-web-shell-htmx-timeline.md    S5.2 todo list (9 todos)
      S5.3-memory-screen-test-recall.md  S5.3 todo list (9 todos)
      S5.4-agents-projects-screen.md     S5.4 todo list (9 todos)
      S5.5-health-backup-screen.md       S5.5 todo list (9 todos)
      S5.6-e2e-dashboard-s5-demo.md      S5.6 todo list (8 todos)
      S6-learn.md                        Phase S6 checkpoint map (S6.1-S6.6)
      S6.1-skills-schema-outcomes-locks.md S6.1 todo list (10 todos)
      S6.2-auto-manual-inbox-router.md   S6.2 todo list (9 todos)
      S6.3-skill-index-api-doors.md      S6.3 todo list (10 todos)
      S6.4-inbox-skills-health-ui.md     S6.4 todo list (10 todos)
      S6.5-canonical-playbook.md         S6.5 todo list (9 todos)
      S6.6-e2e-learning-s6-demo.md       S6.6 todo list (8 todos)
      S7-tidy.md                         Phase S7 checkpoint map (S7.1-S7.5)
      S7.1-tidy-schema-lock-safe-detectors.md S7.1 todo list (9 todos)
      S7.2-history-preserving-ops-and-undo.md S7.2 todo list (9 todos)
      S7.3-auto-manual-tidy-runner.md    S7.3 todo list (9 todos)
      S7.4-tidy-api-cli-mcp-inbox-ui.md  S7.4 todo list (9 todos)
      S7.5-e2e-tidy-s7-demo.md           S7.5 todo list (8 todos)
      S8-absorb-and-ship.md              Phase S8 checkpoint map (S8.1-S8.6)
      S8.1-vault-importer-filter-digest.md S8.1 todo list (9 todos)
      S8.2-parity-full-import-warm-start.md S8.2 todo list (9 todos)
      S8.3-repoint-agents-disable-bridge.md S8.3 todo list (9 todos)
      S8.4-readme-clean-clone-final-scenario.md S8.4 todo list (9 todos)
      S8.5-real-use-eval-harness-gate.md S8.5 todo list (9 todos)
      S8.6-retire-vault-release-v1-archive-plan.md S8.6 todo list (10 todos)
```

## Decisions status

- D1-D11: all commander-approved (D1 SQLite 2026-12-18; D2-D3 and D8 approved 2026-12-15;
  D4-D7 and D9-D11 confirmed 2026-12-19 with Superpowers review fixes).
- D8 Auto/Manual: approved, default Auto. Manual holds ALL agent writes — saves, learned
  items, edits, archives, pins, unpins, and skill v1/v2 proposals — in the Inbox, while
  **handoffs** and **skill outcomes** (worked/failed) always go live immediately
  (`commander` and system `importer` are never queued).
- D9 absorption: the vault is the interim record; S8 imports it idempotently with
  identity, path and links (skipping `08-sessions/`, `01-law/21-AGENTS.md`, `README.md`,
  `.obsidian/`, `.trash/`, placing global rules/facts in shared scope and pinning a short
  `06-operator.md` digest), repoints OpenCode rules and web-agent PC-agent bootstrap
  pointers, proves parity (including auto-recall and project-less warm start), disables
  (without deleting) `obsidian-bridge` while keeping the vault writable through the 7-day
  real-use check, then removes `obsidian-bridge` and sets the vault read-only only after
  the real-use check passes.
- D10 push: the loop is pushed, not hunted (playbook with pinning and ID citation +
  OpenCode V2 plugin delivering hot context plus bounded per-turn keyword auto-recall,
  pausable globally or per project, logged, following the behavior `obsidian-bridge`
  proved, through its own plugin).
- D11 optional scope: O1-O14 and additive record abilities are inside the product but
  outside v1.0; never on by default, never breaking an invariant.
- Settled: port 6699 on 127.0.0.1; command `yuzmemory`; the build stops at the end of
  every phase demo and reports; Yuzskill is dissolved (vault notes `12` and `13`).

## Next

All plan decisions (D1-D11, real-use check numbers, Superpowers review decisions 1a-5a,
and checkpoint-map review decisions 1–2) and pre-expansion technical gaps (`MAP.md`,
Citadel-concept `VERSION` rule, post-build `.agents-temp` archive rule, and all 7
dry-run catches) are closed, and `plan\00-goal.md` + `plan\01-skeleton.md` are
**LOCKED (read-only `+R`)**.

1. **Independent different-agent review gate:** Have a different agent review all 44
   expanded checkpoint todo lists (`S1.1`–`S8.6`, 392 todos across Phases S1–S8) against
   locked `plan\00-goal.md` and `plan\01-skeleton.md`; fix anything it finds.
2. **Start build at `S1.1.1`:** Once the independent review passes and the commander
   gives `"go"`, start the build at `S1.1.1`, stopping at the end of every phase demo
   to report.

## Blocked

- Nothing.

## Practical notes

- Everything under `plan\`, `.opencode\agents\`, `MAP.md`, `AGENTS.md` and this handoff
  is tracked. `.gitignore` keeps `.agents-temp\`, `desktop.ini`, runtime `data\` and
  `logs\`, and database files out of git.
- Project rules, the read order for the plan and the PowerShell/ASCII constraints are
  in this folder's `AGENTS.md`, not repeated here.

## Files that matter right now

- Vault `01-law\06-operator.md` - who he is and how to work with him.
- Vault `01-law\12`-`22` - the engineering law and skill rules, triggered from `AGENTS.md`.
- `MAP.md` - root folder tree and file ownership contract.
- `plan\00-goal.md` - the refined goal (LOCKED 2026-12-19, read-only `+R`).
- `plan\01-skeleton.md` - eight phases S1-S8 with handoffs, coverage, and add-ons O1-O14 (LOCKED 2026-12-19, read-only `+R`).
- `.opencode\agents\yuzmemory.md` - the `yuzmemory` agent: manual, expansion brief, version/archive/build rules.
- Git tag `plan-archive-2026-12-18` - the old plan and the review bundle behind the choices (reference only).

## How to continue without asking the operator

Read this file, then only the plan file your task names. The next action is written
above - do not ask "what should I do next", and do not hand the commander technical
choices. If this file is wrong or stale, rewrite it.
