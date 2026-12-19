# Phase S8 - Absorb and ship (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S8.1` through `S8.6`) into its
> todo list `plan\checkpoints\S8.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never retire the vault or remove `obsidian-bridge` before
> the 7-day real-use check (`S8.5`) passes; never skip a gate or weaken a check.

**Goal:** Absorb the Obsidian vault into YuzMemory with zero noise and full parity,
repoint both OpenCode global rules and web-agent PC-agent bootstrap pointers to
YuzMemory, prove the complete v1.0 Definition of Done from a clean clone in both Auto
and Manual modes, pass the 7-day real-use check while keeping the vault writable and
`obsidian-bridge` disabled for lossless rollback, and only then retire `obsidian-bridge`
and set the vault read-only, tag `v1.0.0`, and archive `plan\checkpoints\` into
`.agents-temp\plan-archive-v1.0.0\` — achieving the goal.

**Architecture:** All S8 SQL queries live strictly inside `src\yuzmemory\store\`
(`import_repo.py` for `stable_id`/`source_path` idempotent upserts and `eval_repo.py`
for 7-day real-use evaluation queries), preserving S1's single-database-owner boundary.
`src\yuzmemory\importer\` owns the idempotent, filtered Obsidian vault importer
(`filter.py`, `parser.py`, `mapper.py`, `service.py`) and sample parity checker
(`parity.py`), running as system actor `actor='importer'` (never queued by Manual mode)
and creating the pinned `01-law/06-operator.md` digest **commander-locked** so tidy can
never unpin it. `src\yuzmemory\eval\` (its own folder per `MAP.md`) owns the 7-day
real-use evaluator (`real_use_eval.py`). PowerShell 5.1 scripts under `scripts\` own
backed-up allowlisted repointing + rollback (`repoint-agents.ps1`, storing durable
backups in git-ignored `data\backups\external\s8-repoint\`, never `.agents-temp\`),
clean-clone final-scenario verification (`final-scenario.ps1`), the 7-day real-use
evaluation (`real-use-check.ps1`), post-trial retirement (`retire-vault.ps1`), explicit
`1.0.0` version tagging + verification, post-build plan archiving (`archive-plan.ps1`),
and `demo-s8.ps1`.

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Uvicorn,
`httpx`, pytest, Git, Windows PowerShell 5.1 (ASCII-only, UTF-8 without BOM, LF endings,
no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED, Ability 9, Ability 10, Invariants 10–11, Definition
of done for v1.0, Real-use check, D9), `plan\01-skeleton.md` (LOCKED, Phase S8),
`MAP.md`, `.opencode\agents\yuzmemory.md` (Safety rule 1 S8 allowlist, Versioning,
Post-build plan cleanup).

## Global Constraints (verbatim from locked spec & manual)

- Consumes S7 handoff: duplicate detection, lock-respecting merge and archive with undo,
  hot-tier unpinning under cap pressure with undo, and clean data.
- Single database owner: `store\` is the only folder touching SQLite or SQL; `importer\`
  writes through the existing domain/API services and never opens SQLite directly (D1,
  `MAP.md`).
- Vault exclusion filter skips `08-sessions/`, `01-law/21-AGENTS.md`, folder `README.md`
  stubs, `.obsidian/`, and `.trash/` on import (Ability 9, D9).
- Note-shaped records preserve `stable_id`, `source_path`, and `links`; global vault
  rules and machine facts route to `shared` scope, with a short operator-rules digest
  from `01-law/06-operator.md` pinned in `shared` scope (Ability 9, Ability 10,
  Invariant 10).
- Secret guard runs on every imported note: any note tripping Invariant 2 is skipped and
  reported without aborting the import or storing secrets (Invariant 2, S8 Exit proof).
- Re-running the vault import is idempotent and produces zero duplicates (S8 Exit proof).
- Allowlisted external writes (Safety rule 1): every S8 external target
  (`C:\Users\YUZHA\.config\opencode\AGENTS.md` + vault mirror `01-law\21-AGENTS.md`,
  PC-agent `AGENT_RULES.md` and `memory.md`, `C:\Apps\obsidian\opencode-bridge`, and
  setting `C:\Apps\obsidian\vault` read-only) MUST be backed up first and require no
  admin rights; OpenCode `.config\opencode\` edits are executed by the local OpenCode
  agent.
- Vault retirement order (Invariant 11, D9): during the 7-day real-use check, the vault
  stays **writable** and `obsidian-bridge` stays **disabled (not deleted)** so rollback
  is lossless; `obsidian-bridge` is removed and the vault is set read-only ONLY after
  absorption parity, repointing, clean-clone final scenario, AND the 7-day real-use check
  all pass.
- Final scenario authority: `00-goal.md` "Definition of done for v1.0" wins if any detail
  differs (S8 Purpose).
- Post-build cleanup (manual): after `v1.0.0` is tagged and pushed, move
  `plan\checkpoints\` into `.agents-temp\plan-archive-v1.0.0\` (retained on disk until
  the commander says delete; immutable copy stays in git tag `v1.0.0`).
- Not in S8: optional add-ons `O1–O14` (built later only when their triggers fire).

## S8 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\import_repo.py` & `eval_repo.py` — sole SQL/SQLite layer for S8:
  idempotent `stable_id`/`source_path` upsert queries and the 5 deterministic 7-day
  real-use evaluation queries (keeps `test_s1_boundary.py` 100% green).
- `src\yuzmemory\importer\filter.py` — vault exclusion filter (`08-sessions/`,
  `01-law/21-AGENTS.md`, `README.md`, `.obsidian/`, `.trash/`) and expected non-excluded
  file counter.
- `src\yuzmemory\importer\parser.py` — Markdown frontmatter, stable ID, relative source
  path, wikilink/Markdown-link extractor, and `01-law/06-operator.md` digest builder.
- `src\yuzmemory\importer\mapper.py` — scope router (`01-law/` & global/machine-fact
  notes -> `shared` scope; project notes -> canonical project scope).
- `src\yuzmemory\importer\service.py` — idempotent importer running as system actor
  `actor='importer'` (exempt from Manual-mode agent gating), invoking S2 secret guard
  (skip + report on hit, no abort), upserting via `store\import_repo.py` with zero
  duplicates, pinning the shared `06-operator.md` digest **commander-locked**, and
  emitting timeline events via `records\timeline.py`.
- `src\yuzmemory\importer\parity.py` — sample parity verifier (identity, source path,
  links, search results, shared-scope visibility, OpenCode per-turn auto-recall).
- `src\yuzmemory\eval\real_use_eval.py` — 7-day real-use check evaluator (own folder per
  `MAP.md`) running 5 deterministic live queries via `store\eval_repo.py`:
  1. **Warm start (3/3, incl. >=1 real web session):** `context_loads` joined with
     `handoffs` (proving `channel='cli'` for web sessions and 0 preceding search calls).
  2. **Saves on its own (>=5):** `records`/`skills` joined with `session_id` and
     `recall_logs` prompt excerpts (excluding saves where user explicitly instructed to
     save).
  3. **Reuse (>=3, >=1 cross-agent):** `citations` + `skill_outcomes` joined with
     `records`/`skills` through S7's `resolve_survivor_id` comparing writer vs. citing
     `agent_id`.
  4. **Quiet recall (>=15/20 relevant, 0 small-talk hits):** `recall_logs` (using
     `agent_id`, redacted `prompt_excerpt`, `injected_items_json`, `skipped_reason`).
  5. **Self-maintaining (never over cap, 0 manual repairs):** max hot-tier cap usage
     from `context_loads` (`used_chars`/`cap_chars`) plus count of `actor='commander'`
     rows in `timeline_events` with `action IN ('edit', 'undo', 'hard_delete')`.
- `src\yuzmemory\api\import_routes.py` & `cli\commands.py` — `POST /v1/import/vault`,
  `POST /v1/import/parity`, `GET /v1/eval/real-use`, and `yuzmemory import vault|parity`
  + `yuzmemory eval real-use`.
- `README.md` — concise root user/operator guide (one-command setup, daily use, five
  screens, backup/restore, rollback, troubleshooting).
- `scripts\import-vault.ps1`, `repoint-agents.ps1` (durable backups in
  `data\backups\external\s8-repoint\`), `final-scenario.ps1`, `real-use-check.ps1`,
  `retire-vault.ps1` (durable backups in `data\backups\external\s8-retire\`),
  `archive-plan.ps1`, `demo-s8.ps1` — PowerShell 5.1 operational, verification,
  retirement, and release scripts.
- `tests\test_s8_importer.py`, `test_s8_parity_repoint.py`, `test_s8_final_scenario.py`,
  `test_s8_real_use_eval.py`, `test_s8_retire_archive.py` — automated pytest suites.

## Review Focus (Top 5 S8 Failure Modes)

1. **Re-running or interrupting the vault import creating duplicates or corrupting
   counts:** Running the full import twice (or resuming after an interrupted pass) must
   upsert by `stable_id`/`source_path` with zero duplicates, exact non-excluded note
   count accounting, and zero excluded paths (`08-sessions/`, `21-AGENTS.md`,
   `README.md`, `.obsidian/`, `.trash/`). *(Owned by `S8.1`, verified in `S8.2`)*
2. **Real vault note tripping the secret guard during full import:** A note containing a
   token or secret-like pattern must be skipped and reported in the import summary
   (without echoing the secret or aborting the rest of the vault import), leaving zero
   secrets in the database or logs. *(Owned by `S8.1`, verified in `S8.2`)*
3. **Premature vault lock or destructive bridge deletion before the 7-day trial passes:**
   `scripts\retire-vault.ps1` must refuse to remove `obsidian-bridge` or set the vault
   read-only unless a passing `real-use-check` evidence record exists; `repoint-agents.ps1`
   must disable (not delete) the bridge, back up every target first, and support clean
   `-Rollback` if the trial fails. *(Owned by `S8.3`, `S8.6`)*
4. **Clean-clone one-command setup failing offline, colliding with live port `6699`, or
   leaking dev state:** Cloning the repo into a fresh directory under
   `.agents-temp\clean-clone\` and running the single setup command must bootstrap
   `.venv`, migrations, and an isolated scratch service via `YUZMEMORY_PORT` (passing the
   full v1.0 Definition-of-Done scenario in both Auto and Manual modes across API, CLI,
   MCP, and plugin) without manual tweaks, port collision, or touching `data\main.db`.
   *(Owned by `S8.4`)*
5. **Post-trial retirement or plan archiving losing work, leaving dirty git status, or
   violating `VERSION`/tag truth:** Tagging `v1.0.0` must follow the strict order:
   (1) pass the Citadel-concept preflight gate (`scripts\version.ps1 -Set 1.0.0`,
   `scripts\test.ps1` + `demo-s8.ps1` green, `MAP.md` and `AGENTS.md` synced), commit,
   push, and tag/push `v1.0.0`; (2) verify `git ls-tree -r --name-only v1.0.0
   plan/checkpoints/` contains all plan files; (3) run `scripts\archive-plan.ps1` to move
   `plan\checkpoints\` into `.agents-temp\plan-archive-v1.0.0\`; (4) commit and push the
   `plan\checkpoints\` removal + `MAP.md` sync as a plan-only chore commit (no version
   bump) so `git status` ends clean while `.agents-temp\` keeps the files until the
   commander says delete. *(Owned by `S8.6`)*

## Checkpoints (S8.1 - S8.6)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S8.1` | Failing `demo-s8.ps1`, `store\import_repo.py`, idempotent filtered vault importer (`actor='importer'`), shared-scope routing, secret-skip reporting, and commander-locked pinned `06-operator.md` digest | `S7.5` handoff (clean data, lock-safe merge/archive with undo) | Failing `scripts\demo-s8.ps1`; `store\import_repo.py`; `src\yuzmemory\importer\` (`filter.py`, `parser.py`, `mapper.py`, `service.py`), `api\import_routes.py`, CLI `yuzmemory import vault`; runs as system actor `actor='importer'` (exempt from Manual-mode agent gating), skips excluded paths, preserves `stable_id`/`source_path`/`links`, routes global rules/machine facts to `shared` scope, pins short `01-law/06-operator.md` digest in `shared` scope **commander-locked** so tidy never unpins it, skips & reports secret-guard hits without aborting, and guarantees zero duplicates on re-run | `S8.2`: tested idempotent filtered importer on throwaway vault fixtures | `powershell -NoProfile -File scripts\test.ps1 -Filter "s8_importer or s1_boundary"` passes (excluded paths absent; note identity/path/links preserved; global notes in shared scope; `06-operator.md` digest pinned & commander-locked; seeded secret note skipped & reported without abort; double import creates 0 duplicates; 0 DB calls outside `store\`); `scripts\demo-s8.ps1` exits non-zero (expected red) |
| `S8.2` | Sample parity gate, full vault import (including under Manual mode + post-import tidy lock check), and project-less warm-start verification | `S8.1` idempotent importer + `S4.5` auto-recall + `S3.5` project-less hot context + `S7.5` tidy | `importer\parity.py` and `scripts\import-vault.ps1`: runs sample parity check first (identity, source path, links, search, shared-scope visibility, OpenCode per-turn auto-recall with zero search tool calls), then runs full import (proven to succeed even with the switch set to Manual), matches expected non-excluded vault note count minus reported secret skips, confirms running tidy after import leaves the commander-locked `06-operator.md` digest pinned, and verifies a project-less session opens with the digest + auto-built latest-work list | `S8.3`: full vault absorbed with parity, Manual-mode safety, tidy-safe digest, and project-less warm start proven | `powershell -NoProfile -File scripts\test.ps1 -Filter s8_parity` passes (including import under Manual mode + post-import tidy leaving digest pinned); `powershell -NoProfile -File scripts\import-vault.ps1 -SampleParity` exits 0; `powershell -NoProfile -File scripts\import-vault.ps1 -Full` exits 0 matching expected count, 0 excluded paths, 0 duplicates on re-run, and project-less `yuzmemory context` returns operator digest + latest-work list |
| `S8.3` | Backed-up agent repointing (OpenCode + web-agent bootstrap) and disabling `obsidian-bridge` (vault kept writable) | `S8.2` parity-verified full import + Safety rule 1 S8 allowlist | `scripts\repoint-agents.ps1` (with `-Rollback` and mandatory pre-edit backups into durable git-ignored `data\backups\external\s8-repoint\` — never `.agents-temp\`): repoints OpenCode global `AGENTS.md` (+ mirror `01-law\21-AGENTS.md`) and web-agent PC-agent `AGENT_RULES.md` + `memory.md` to `yuzmemory`, disables (without deleting) `C:\Apps\obsidian\opencode-bridge`, leaves `C:\Apps\obsidian\vault` writable; proves fresh OpenCode session loads yuzmemory hot context with zero vault reads in logs and repointed `AGENT_RULES.md`/`memory.md` point at `yuzmemory` | `S8.4`: repointed agents reading YuzMemory with zero vault reads and durable lossless rollback ready | `powershell -NoProfile -File scripts\test.ps1 -Filter s8_repoint` passes (durable backups created in `data\backups\external\s8-repoint\`; `-Rollback` restores scratch targets cleanly); live check confirms fresh OpenCode session has 0 vault reads in logs, repointed `AGENT_RULES.md`/`memory.md` point at `yuzmemory`, `obsidian-bridge` is disabled (still present), and vault remains writable |
| `S8.4` | Root `README.md`, one-command clean-clone setup, and full v1.0 Definition-of-Done final scenario (Auto + Manual) | `S8.3` repointed system + S1–S7 suites | Root `README.md` (setup, daily use, backup/restore, rollback, troubleshooting); `scripts\final-scenario.ps1` and `tests\test_s8_final_scenario.py` executing the entire `00-goal.md` "Definition of done for v1.0" from a fresh clean clone under `.agents-temp\clean-clone\` using one setup command and an isolated `YUZMEMORY_PORT` (never colliding with live port `6699` or touching `data\main.db`) — once on Manual and once on Auto, including real OpenCode live line, scripted web-agent `yuzmemory` CLI line, and every in-both-modes check | `S8.5`: clean-clone v1.0 product proven across Auto, Manual, and real client wiring | `powershell -NoProfile -File scripts\test.ps1 -Filter s8_final_scenario` passes; `powershell -NoProfile -File scripts\final-scenario.ps1 -CleanClone` exits 0 with Manual, Auto, OpenCode live wiring, scripted web-agent CLI wiring, and all in-both-modes checks reported PASS while leaving live `6699` untouched |
| `S8.5` | 7-day real-use check harness (`store\eval_repo.py` + `eval\real_use_eval.py`) & live evaluation gate | `S8.4` passing final scenario + `S3.3` `context_loads` + `S4.1` `recall_logs` + `S6.3` `citations` + `S5.1` `timeline_events` | `store\eval_repo.py`, `eval\real_use_eval.py`, and `scripts\real-use-check.ps1`: runs the 5 deterministic queries against real trial data (3/3 warm starts incl. >=1 real web session from unified `context_loads` [`channel='cli'` for web, `'plugin'` for OpenCode, `'mcp'` for MCP]; >=5 unprompted saves via `session_id`; >=3 ID-cited reuses via `citations` + `skill_outcomes` + S7 `resolve_survivor_id` incl. >=1 cross-agent; >=15/20 sampled auto-recalls relevant & 0 small-talk hits from `recall_logs`; hot tier never over cap & 0 commander repairs in `timeline_events`) and outputs plain PASS or FAIL with evidence | `S8.6`: passing 7-day real-use check gate authorizing final retirement | `powershell -NoProfile -File scripts\test.ps1 -Filter "s8_real_use_eval or s1_boundary"` passes on synthetic week fixtures (both PASS and FAIL cases; 0 DB calls outside `store\`); after ~1 week of real work, `powershell -NoProfile -File scripts\real-use-check.ps1` runs against live `data\main.db`, exits 0, and writes a signed PASS evidence report (if FAIL, triggers fix or O2/O4 without retiring vault) |
| `S8.6` | Post-trial retirement (`obsidian-bridge` removal + vault read-only), explicit `1.0.0` release tag, green `demo-s8.ps1`, and clean `.agents-temp` plan archive commit | `S8.5` passing 7-day real-use check evidence | `scripts\retire-vault.ps1` (verifies `S8.5` PASS evidence, backs up `obsidian-bridge` into durable `data\backups\external\s8-retire\` then removes it, sets `C:\Apps\obsidian\vault` read-only `+R`); `scripts\demo-s8.ps1` green; Citadel-concept release gate in exact order: (1) `scripts\version.ps1 -Set 1.0.0`, sync `AGENTS.md` + `MAP.md`, commit, push, and tag/push `v1.0.0`; (2) verify `git ls-tree -r --name-only v1.0.0 plan/checkpoints/` contains all plan files; (3) run `scripts\archive-plan.ps1` to move `plan\checkpoints\` into `.agents-temp\plan-archive-v1.0.0\` (kept on disk until commander says delete); (4) commit & push the `plan\checkpoints\` removal + `MAP.md` update as a plan-only chore commit (no version bump) so `git status` ends clean | **Goal achieved (v1.0.0 shipped).** Nothing after it (optional add-ons `O1–O14` only when triggered) | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S8 suites green); `powershell -NoProfile -File scripts\demo-s8.ps1` exits 0; `obsidian-bridge` removed; vault is read-only; `git tag --list v1.0.0` pushed; `git ls-tree -r --name-only v1.0.0 plan/checkpoints/` non-empty; `plan\checkpoints\` moved to `.agents-temp\plan-archive-v1.0.0\`; post-tag chore commit pushed with clean `git status`; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S8.1 -> S8.2`:** `importer.service.import_vault(vault_path: Path, sample_only: bool = False) -> ImportReport` (`expected_count`, `imported_count`, `updated_count`, `skipped_excluded`, `skipped_secrets: list[SecretSkipNotice]`, `operator_digest_id`).
- **`S8.2 -> S8.3`:** `importer.parity.verify_parity(sample_paths: list[str]) -> ParityReport`; `scripts\import-vault.ps1 [-SampleParity | -Full]`.
- **`S8.3 -> S8.4`:** `scripts\repoint-agents.ps1 [-Apply | -Rollback]`; verified durable backup manifest under `data\backups\external\s8-repoint\<timestamp>\` (git-ignored, never `.agents-temp\`).
- **`S8.4 -> S8.5`:** `scripts\final-scenario.ps1 -CleanClone`; root `README.md` with setup and rollback instructions.
- **`S8.5 -> S8.6`:** `scripts\real-use-check.ps1` producing `data\real-use-report.json` (`verdict: "PASS" | "FAIL"`, per-criterion counts and evidence references) required by `scripts\retire-vault.ps1`.
- **`S8.6 -> Done`:** Matches locked `01-skeleton.md` S8 exit state and `00-goal.md` DoD verbatim: v1.0.0 tagged and pushed, vault absorbed and read-only, `obsidian-bridge` retired, `plan\checkpoints\` archived in `.agents-temp\plan-archive-v1.0.0\`.

## Coverage Verification Against Locked `01-skeleton.md` & `00-goal.md` (Phase S8)

| Locked S8 Exit Proof / Goal Clause | Owning Checkpoint |
|---|---|
| Excluded paths (`08-sessions/`, `01-law/21-AGENTS.md`, `README.md`, `.obsidian/`, `.trash/`) verified absent after import | `S8.1`, `S8.2`, `S8.6` |
| Sample of vault notes passes parity check (identity, source path, links, search, shared-scope visibility, OpenCode per-turn auto-recall with zero search tool calls) | `S8.2`, `S8.6` |
| Full import matches expected non-excluded vault note count while skipping & reporting any note tripping secret guard (Invariant 2) without aborting or storing secrets | `S8.1`, `S8.2`, `S8.6` |
| Re-running the import produces zero duplicates (idempotent) | `S8.1`, `S8.2`, `S8.6` |
| Imported `01-law/06-operator.md` digest pinned in shared scope; project-less session opens with digest + auto-built cross-project latest-work list | `S8.1`, `S8.2`, `S8.6` |
| OpenCode global rules & web-agent PC-agent bootstrap pointers repointed (each target backed up first per Safety rule 1) and `obsidian-bridge` switched off without deleting it | `S8.3`, `S8.6` |
| Fresh OpenCode session loads yuzmemory hot context with zero vault reads in logs; repointed `AGENT_RULES.md` & `memory.md` no longer instruct vault reads and point at `yuzmemory` | `S8.3`, `S8.6` |
| Fresh clone runs one command and the full v1.0 Definition-of-Done final scenario passes both Auto and Manual modes (including real OpenCode & scripted web-agent CLI wiring lines) | `S8.4`, `S8.6` |
| 7-day real-use check passes on real work (all 5 fixed criteria) while vault stays writable and `obsidian-bridge` stays disabled (not deleted) | `S8.5`, `S8.6` |
| Only after 7-day real-use check passes is `obsidian-bridge` removed and vault set read-only | `S8.6` |
| Tag `v1.0.0` pushed under Citadel-concept version gate and `plan\checkpoints\` archived into `.agents-temp\plan-archive-v1.0.0\` | `S8.6` |
