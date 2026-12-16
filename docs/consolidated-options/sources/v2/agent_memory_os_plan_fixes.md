# Agent Memory OS — Plan Mismatch & Contradiction Fix Guide

**Target files to edit (active v2 bundle only):**
1. `00-skeleton-plan.md`
2. `01-execution-protocol.md`
3. `02-shared-specifications.md`
4. `03-tasklist.md`

> **Do not edit or include archive files** (`03-tasklist-review.md`, `phase-*.md`, `04-build-kickoff.md`). Keep them in `archive/` only.

**Goal:** Eliminate every contradiction, broken command, and test deadlock so an autonomous agent can execute `P0`–`P13` sequentially without overengineering.

---

## 1. Global / Cross-File Fixes

Apply these structural rules across the four files first.

### G1. Fold top-of-phase override paragraphs into inline tasks
* **What is wrong:** `01-execution-protocol.md` states that top-of-phase override paragraphs (*Check details*, *Owned test descriptors*, *Canonical contract*, *Evaluation check corrections*, etc.) silently override legacy clauses inside the numbered task bullets below. An agent executing task-by-task follows the literal bullet text and fails the phase gate.
* **How to fix:** Apply every phase-specific inline edit listed in Section 2 below, then remove the redundant override clauses so each `P<n>.C<n>.T<n>` bullet is the single source of truth.

### G2. Define Immutable vs. Mutable files for `verify-history.ps1`
* **What is wrong:** `01-execution-protocol.md` Rule 10 says *"scripts of passed phases are immutable during the build"*, but P2, P4, P6, P7, P8, P12, and P13 all modify `scripts/start.ps1`, `stop.ps1`, `doctor.ps1`, `env.ps1`, `test.ps1`, `verify-phase.ps1`, `verify-history.ps1`, and `scan-secrets.ps1`.
* **How to fix:** In `01-execution-protocol.md` Rule 10 (and `02-shared-specifications.md` §9), explicitly split files into two lists:
  * **Immutable once passed:** `BUILD_PLAN.md`, `docs/plan-manifest.json`, `docs/autonomy-policy.json`, `docs/decisions/ADR-*.md` of passed phases, `evals/thresholds.json`, `evals/extraction-v1/thresholds.json`, `evals/recall-v1/thresholds.json`, `docs/evidence/<passed-phase>/{gate.json,self-audit.txt}`, `scripts/probe/verify-p0.ps1`, and `scripts/gates/gate-p<passed>.ps1`.
  * **Mutable (evolving across phases):** `scripts/start.ps1`, `stop.ps1`, `doctor.ps1`, `env.ps1`, `test.ps1`, `verify-phase.ps1`, `verify-history.ps1`, `scripts/lib/scan-secrets.ps1`, `scripts/lib/layout.json`, and living docs (`API.md`, `ARCHITECTURE.md`, `DATA_MODEL.md`, `SECURITY.md`, `OPERATIONS.md`, `RUNBOOK.md`, `TEST_STRATEGY.md`, `MCP_TOOLS.md`, `CHANGELOG.md`, `AGENTS.md`).

### G3. Remove references to excluded archive material
* **What is wrong:** `01-execution-protocol.md` Kickoff Step 3 requires recording `reconciliation ids R01–R18` in `docs/plan-manifest.json`, and `P1.C4.T5` requires writing `ADR-0007 (layout changes from v1)`. Both refer to archived/excluded material.
* **How to fix:**
  * In `01-execution-protocol.md` Kickoff Step 3: remove `reconciliation ids R01–R18` from `docs/plan-manifest.json`.
  * In `03-tasklist.md` `P1.C4.T5`: rename `ADR-0007` to `ADR-0007-repository-layout.md` (documenting the v2 layout itself, not a diff from v1).

### G4. Clarify release-tag commit targets
* **What is wrong:** `01-execution-protocol.md` Rule 5 implies version tags and phase tags always point to different commits, while `P6.C8`, `P8.C7`, and `P11.C8` place both `phase-X-pass` and `v0.X.0` on the same close-out commit.
* **How to fix:** In `01-execution-protocol.md` Rule 5, state explicitly: `v0.1.0`, `v0.2.0`, and `v0.3.0` share the phase close-out commit with `phase-6-pass`, `phase-8-pass`, and `phase-11-pass`; only `P13` separates `v1.0.0` (the frozen candidate commit) from `phase-13-pass` (the evidence-only descendant commit).

### G5. Replace empty-`main` checks with preservation-baseline checks
* **What is wrong:** `S-P3-15`, `S-P4-17`, `S-P5-17`, `P6.C8.T2`, `P7.C7.T5(f)` assert that `main` holds zero memories / only the owner principal, contradicting `02-shared-specifications.md` §9 and P8–P13 which compare `main` against a before/after preservation baseline.
* **How to fix:** In `P3`–`P7`, replace every `"main holds no memories"` / `"only the owner principal"` check with: capture a pre-migration baseline of `main` (counts/hashes) and assert only the phase's documented migration/bootstrap additions changed.

### G6. Replace the growing `--ignore=` chain in `scripts/test.ps1`
* **What is wrong:** `P8`–`P13` tell the agent to keep appending `--ignore=tests/graph`, `--ignore=tests/ingestion`, `--ignore=tests/recall`, `--ignore=tests/consolidation`, `--ignore=tests/skills`, `--ignore=tests/security`, `--ignore=tests/reliability` to generic `backend`/`infra` pytest runs.
* **How to fix:** From `P8.C3.T3` onward, configure generic `backend` / `infra` stages to target explicit base directories (`tests/unit`, `tests/integration`, `tests/api`, `tests/workers`, `tests/mcp`, `tests/contract`, `tests/retrieval`, `tests/providers`, `tests/evals`), and run each feature stage (`graph`, `ingestion`, `recall`, `consolidation`, `security`, `reliability`, `bundles`) on its own directory once.

---

## 2. Phase-by-Phase Fixes

### Kickoff & Phase 0

1. **Workspace chicken-and-egg (`01-execution-protocol.md` Kickoff Steps 1–3 vs. `P0.C1.T1`)**
   * *Wrong:* Kickoff Steps 2–3 populate `C:\VSCODE\agent-memory-os` with `docs/planning-source/`, `BUILD_PLAN.md`, and `docs/plan-manifest.json` before `P0.C1.T1` runs. `P0.C1.T1` then treats any non-empty folder without `docs/journal.md` as an unknown folder and switches to `C:\VSCODE\agent-memory-os-2`.
   * *Fix:* Update `P0.C1.T1` to recognize a directory containing only `docs/planning-source/`, `BUILD_PLAN.md`, and `docs/plan-manifest.json` as an authorized fresh kickoff workspace (do not switch paths).

2. **Username leak into append-only journal (`P0.C1.T2` vs. `P0.C6.T3`)**
   * *Wrong:* `P0.C1.T2` logs *"the chosen workspace path"* in a journal NOTE. If fallback `#3` (`%USERPROFILE%\agent-memory-os`) is used, the Windows username is written into immutable `docs/journal.md`, permanently failing `P0.C6.T3` / `S-P0-9`.
   * *Fix:* Change `P0.C1.T2` to log `workspace_alias=.` only (never the absolute path).

3. **Naive redaction regex false positives (`P0.C6.T3`)**
   * *Wrong:* Scanning `docs/` and `scripts/` for *"any 32+ character hex or base64 string on a line without the word `sha256`"* triggers false positives on PowerShell identifiers, URLs, and JSON keys.
   * *Fix:* Limit `P0.C6.T3` to: Windows username, computer name, `C:\Users\<name>`, non-loopback IPv4, MAC addresses, and known secret prefixes (`-----BEGIN`, `sk-`, `ghp_`, `AKIA`, `amos_`). Leave entropy scanning to P1's `scan-secrets.ps1`.

4. **P0 gate JSON schema mismatch (`P0.C6.T4` vs. `P1.C4.T1`)**
   * *Wrong:* `P1.C4.T1` validates `docs/evidence/p0/gate.json` against `gate-result.schema.json` with `additionalProperties: false`. If P0 omits fields from `01-execution-protocol.md`'s gate schema (`plan_manifest_sha256`, `script_sha256`, `source_input_sha256`, `profile_id`), P1 fails.
   * *Fix:* Explicitly require `P0.C6.T4` to emit every field in `01-execution-protocol.md`'s Gate result format (with `profile_id: "bootstrap"`).

---

### Phase 1

5. **Invalid `npm install --before=...` flag (`P1.C3.T4`, `P4.C1.T2`, `P7.C1.T4`)**
   * *Wrong:* Modern `npm` CLI does not support a `--before` flag to filter package publish dates.
   * *Fix:* Keep `uv lock --exclude-newer <UTC date 14 days ago>` for Python. For npm, query `npm view <pkg> time --json`, select the newest stable version published >= 14 days ago, write exact versions into `package.json`, and run `npm install --save-exact`.

6. **Untracked P1 evidence fails audit (`P1.C6.T4` vs. `P1.C6.T1`–`T2`)**
   * *Wrong:* `P1.C6.T1` commits `P1.C6: Baseline`, `P1.C6.T2` writes untracked `docs/evidence/p1/fresh-clone.txt`, and `P1.C6.T4` requires `git ls-files --others --exclude-standard` to be empty.
   * *Fix:* In `P1.C6.T4`, require `git ls-files --others --exclude-standard` to have zero entries **outside** `docs/evidence/p1/`.

---

### Phase 2

7. **Fixed `amos_test` names vs. dynamic `amos_test_<run-id>` descriptors (`P2.C1.T4`, `C1.T6`, `C2.T3`, `C3.T3`, `C4.T5`, `C5.T4`, `S-P2-10`, `S-P2-14`)**
   * *Wrong:* `02-shared-specifications.md` §10 and the P2 header mandate unique per-run `amos_test_<run-id>` resources and separate secret files, while the inline tasks hardcode fixed `amos_test`, `amos_test_pgdata`, `data/amos_test_postgres`, `pg-test-*.pass`, and a standing `amos_test_db`.
   * *Fix:* Standardize all P2 inline tasks on one simple model: `start.ps1 -Instance test` creates a run descriptor at `data/infra/test-<run-id>.json` with `amos_test_<run-id>` project/volume/folder/secret paths and a free loopback port; `stop.ps1 -Instance test -Destroy -RunId <run-id>` verifies ownership from that descriptor and removes only it. Ignore `AMOS_TEST_MODE=1` unless `-Instance test`.

8. **Docker digest required when container tier is unavailable (`P2.C1.T2`)**
   * *Wrong:* `P2.C1.T2` Done-when requires a 64-hex `digest`, blocking native-only machines when Docker/registry is unreachable.
   * *Fix:* Structure `infra/postgres/image.lock.json` with independent `container` (`status: pinned|not-ready`) and `native` (`status: pinned|not-ready`) objects; require `digest` only when `container.status == "pinned"` and require at least one tier to be `pinned`.

9. **Skipped tier checkpoint uses `CHECKPOINT-PASS` (`P2.C2`, `P2.C3` vs. Protocol Rule 3)**
   * *Wrong:* `P2.C2` and `P2.C3` append `CHECKPOINT-PASS` when skipped, contradicting `01-execution-protocol.md` Rules 3–4.
   * *Fix:* On skip, write `tier-<name>.json` (`result: skipped`), append `NOTE`, and commit `<checkpoint id>: Skipped (<reason>)`—no `CHECKPOINT-PASS`.

10. **Mutating frozen ADRs from earlier phases (`P2.C4.T1`, `P3.C1.T2`)**
    * *Wrong:* `P2.C4.T1` amends P0's `ADR-0001` (already redundant since `P0.C5.T3` records WSL unavailable), and `P3.C1.T2` amends P1's `ADR-0005`, violating `C-PROTECTED-FILES` and `verify-history.ps1`.
    * *Fix:* Remove the `ADR-0001` edit from `P2.C4.T1`. In `P3.C1.T2`, if the Python pin changes, record it in a new ADR instead of editing `ADR-0005`.

11. **Unnamed internal restore helper (`P2.C5.T1` vs. `P2.C5.T2`)**
    * *Wrong:* `P2.C5.T1` creates an internal restore helper before `scripts/restore.ps1` exists in `C5.T2`, without naming its file.
    * *Fix:* Name it explicitly: `P2.C5.T1` creates `scripts/lib/restore-helper.ps1`, and `P2.C5.T2` wraps it in `scripts/restore.ps1`.

---

### Phase 3

12. **Idempotency key on `memories` instead of independent receipt table (`P3.C4.T2`, `C4.T5`)**
    * *Wrong:* `P3.C4.T2` puts `idempotency_key` and a unique index directly on `memories`, contradicting `02-shared-specifications.md` §4 (two distinct keys that deduplicate to the same `memory_id` cannot both be stored on `memories`).
    * *Fix:* Remove `idempotency_key` from `memories` in `0004_memory_core` and add `idempotency_receipts (id, creator_principal_id, idempotency_key, operation, scope_id, request_fingerprint, result_memory_id, status, created_utc)` with `UNIQUE(creator_principal_id, idempotency_key)`.

13. **Supersession timestamp `>=` vs. strict `>` (`P3.C4.T1` vs. Shared §4/§7)**
    * *Wrong:* `P3.C4.T1` allows `new.valid_from_utc` *"not before"* the old one (`>=`), violating `valid_until_utc > valid_from_utc` and Shared §4/§7 (`InvalidTemporalOrder` on equality).
    * *Fix:* Update `P3.C4.T1` inline to require `new.valid_from_utc > old.valid_from_utc` strictly.

14. **Exact dedup criteria too narrow (`P3.C4.T1`, `C4.T5` vs. Shared §7)**
    * *Wrong:* `P3.C4.T1` deduplicates on `(scope, type, content_hash)` alone.
    * *Fix:* Update `P3.C4.T1` and `P3.C4.T5` inline to require matching scope, type, canonical identity/content, `fact_key`, validity, authority, and typed details (episode occurrence/outcome or skill version).

15. **Overbroad empty-text CHECK constraint (`P3.C4.T2`)**
    * *Wrong:* *"text columns may be empty only when the status is `tombstoned`"* rejects valid active rows where nullable fields (`fact_key`, `indexing_error`) are empty/null.
    * *Fix:* Scope the constraint to `content`: non-empty when `status != 'tombstoned'`; `content = ''`, `title = ''`, `payload = '{}'`, `tags = '{}'` when `status = 'tombstoned'`.

---

### Phase 4

16. **Single global worker stop file (`P4.C1.T3`, `P4.C5.T3`)**
    * *Wrong:* Hardcoding `data/run/worker.stop` lets a test teardown stop a running `main` worker.
    * *Fix:* Change both tasks to `data/run/<instance>-worker.stop` (or `<run-dir>/worker.stop` from the run descriptor).

17. **Outbox `last_error` format contradiction (`P4.C1.T3` vs. `P4.C5.T2`)**
    * *Wrong:* ADR-0016 (`P4.C1.T3`) stores redacted exception text up to 500 chars, while `P4.C5.T2` forbids raw exception text and requires structural error codes only.
    * *Fix:* Update `P4.C1.T3` and `P4.C6.T4` to store structured error codes only (e.g., `handler_error:<ErrorCode>`, max 128 chars).

---

### Phase 5

18. **500-char `budget_chars` minimum envelope (`P5.C2.T3`, `P5.C3.T3`, `P5.C4.T1`)**
    * *Wrong:* The mandatory `data_notice` plus JSON envelope and item provenance can exceed 500 characters for even one item.
    * *Fix:* Specify in `P5.C3.T3` (`budget.py`): when the envelope plus one item exceeds `budget_chars`, return `items: []`, `truncated: true`, `omitted.over_budget`, and the required `data_notice`, and assert the minimal empty envelope is `< 500` chars.

19. **`view=full` on 20,000-char memory vs. default 12,000 cap (`P5.C6.T2` vs. `P5.C3.T1`)**
    * *Wrong:* `P5.C6.T2` expects a 20,000-char memory to return in full, but `AMOS_MCP_MAX_CHARS` defaults to `12,000`.
    * *Fix:* In `P5.C6.T2`, pass `max_chars=30000` for the full-content assertion, and separately assert that default `max_chars=12000` truncates it with `truncated: true`.

---

### Phase 6

20. **2-way `dev/test` split vs. 3-way `dev/validation/test` split (`P6.C2.T1`–`T3`, `C5.T5`, `C6.T1`)**
    * *Wrong:* Inline tasks `C2.T1`–`T3` define a 30/70 `dev/test` split and run `test` in `C2.T3`, contradicting Shared §8 and the P6 header (20/20/60 `dev/validation/test` split, no `test` access until `C6.T1`).
    * *Fix:* Rewrite `C2.T1`–`T3` and `C6.T1` inline: (1) `C2.T1` creates 20% `dev`, 20% `validation`, 60% `test` grouped splits; (2) `C2.T2` supports `--split dev|validation|test`; (3) `C2.T3` runs P5 keyword baseline on `dev` and `validation` only; (4) `C5.T5` tunes on `dev` only; (5) `C6.T1` selects on `validation`, freezes the winner, and runs both the locked P5 baseline and the frozen winner once on `test` to produce `retrieval-v1.derived.json` and the held-out report.

21. **P6 SQL modules break P3's AST architecture test (`P6.C4.T3`, `C4.T5`, `C5.T2`)**
    * *Wrong:* `P3.C1.T3` / `P3.C6.T2` enforce that only `app.services` and tests may import `app.repositories`, but P6 puts DB-accessing `models.py`, `indexing.py`, and `service.py` in `app/retrieval/`.
    * *Fix:* Move SQL-coordinating modules in P6 Deliverables and tasks to `app/services/` (`embedding_models.py`, `indexing.py`, `retrieval.py`). Keep `app/retrieval/` pure (`chunking.py`, `fusion.py`, `dedupe.py`, `stopwords.txt`).

22. **`system_context()` violates Shared §3 (`P6.C4.T5`)**
    * *Wrong:* `P6.C4.T5` introduces a broad read-everything `system_context()`.
    * *Fix:* Replace `system_context()` with a narrow `IndexJobCapability(job_id, memory_id)` accepted only by the embedding/indexing repository methods.

23. **ADR-0019 deduplication hides contradictions (`P6.C1.T4`, `P6.C5.T2`)**
    * *Wrong:* Collapsing hits by `fact_key` or cosine >= 0.97 hides open disagreements and contradicts Shared §7.
    * *Fix:* Update `P6.C1.T4` and `P6.C5.T2` to collapse only multiple chunks of the same `memory_id` (best chunk wins) and exact typed-equivalent records—never distinct conflicting memories with the same `fact_key`.

24. **G1 Agent A missing `update` grant (`P6.C7.T1`)**
    * *Wrong:* Setup grants Agent A only `read` and `write` on `project:alpha`, so Step S3 (`supersede`, which requires `update`) fails with 403.
    * *Fix:* Update `P6.C7.T1` inline to grant Agent A `read`, `write`, and `update` on `project:alpha`.

25. **Missing inline creators for G1 release files (`P6.C8.T1`)**
    * *Wrong:* `P6.C8.T1` adds `verify-release.ps1` to `AGENTS.md` and `S-P6-16` checks `docs/releases/v0.1.0.md`, but no inline task creates `VERSION` (`0.1.0`), `scripts/verify-release.ps1`, `scripts/gates/gate-g1.ps1`, or `docs/releases/v0.1.0.md`.
    * *Fix:* Add those four files explicitly to `P6.C8.T1` before its Done-when command-existence check runs.

---

### Phase 7

26. **Writing `dist/config.json` and fixed `e2e/.stack.json` corrupts live state (`P7.C3.T5`, `P7.C6.T1`)**
    * *Wrong:* Writing `dist/config.json` inside shared `apps/dashboard/dist/` and using a fixed `apps/dashboard/e2e/.stack.json` overwrites a running `main` dashboard when `test` starts.
    * *Fix:* Add a small Vite preview middleware in `vite.config.ts` that serves `/config.json` directly from the `AMOS_API_URL` process env var (zero files written into `dist/`). Write the UI stack descriptor to `.agents-temp/<run-id>/ui-stack.json` and pass its path via `AMOS_UI_STACK_FILE`.

27. **100,000-character hostile memory exceeds 20,000-char cap (`P7.C6.T5` (4))**
    * *Wrong:* `P3.C4.T1` caps memory `content` at 20,000 characters, so seeding a 100,000-char memory fails with 422.
    * *Fix:* Seed a **20,000-character** unbroken line for UI rendering, and separately assert that submitting 20,001+ characters is rejected with 422.

28. **UI artifact path and screenshot scan (`P7.C7.T5` (a))**
    * *Wrong:* `P7.C7.T5` (a) searches screenshots under `data/logs/ui/`, while the P7 header disables traces/video/screenshots on sign-in/token flows and places UI artifacts under `.agents-temp/<run-id>/`.
    * *Fix:* Put Playwright artifacts in `.agents-temp/<run-id>/ui-artifacts/`, verify 0 capture files exist for auth/token specs, and scan that folder plus logs and `dist/` in `P7.C7.T5` (a).

29. **Backup worker script path (`P7.C2.T5`)**
    * *Wrong:* Invoking relative `scripts/backup.ps1` from the worker depends on CWD.
    * *Fix:* Resolve via `Path(settings.amos_root) / "scripts" / "backup.ps1"` and pass `-RunId` when running on the test instance.

---

### Phase 8

30. **Browser smoke check on `main` (`P8.C6.T3`)**
    * *Wrong:* *"Run a read-only Graph screen/API smoke check using the existing owner credential"* conflicts with P7's ban on entering `main` credentials in Playwright.
    * *Fix:* Change `P8.C6.T3` to a non-browser HTTP smoke check (`POST /v1/graph/traverse` + `GET /` 200 on the dashboard).

---

### Phase 9

31. **New `outbox` columns must be nullable (`P9.C2.T1`)**
    * *Wrong:* `0010_ingestion` adds `outbox.claim_token` and `lease_expires_utc` in `P9.C2.T1`, before `P9.C4.T1` updates the worker. If `NOT NULL`, all P3/P4 outbox tests break during C2–C3.
    * *Fix:* Explicitly specify `claim_token` and `lease_expires_utc` as **nullable** in `P9.C2.T1`.

32. **Scope `docs/extraction-profile.json` input hash (`P9.C7.T4`)**
    * *Wrong:* Hashing all of `services/backend/app/` invalidates `extraction-profile.json` on any unrelated P10–P13 edit.
    * *Fix:* Scope the runtime input digest strictly to extraction-relevant files (`app/domain/extraction.py`, `app/providers/extraction.py`, `app/services/extraction.py`, `packages/contracts/secret-patterns.json`, and the serving model identity).

33. **Multi-dataset `evals/run.ps1 -ValidateOnly` (`P9.C1.T3`–`T4`, `P10.C1.T3`–`T4`)**
    * *Fix:* Update `evals/run.ps1 -ValidateOnly` so omitting `-Dataset` validates all registered datasets and threshold files (`retrieval-v1`, `extraction-v1`, `recall-v1`), while `-Dataset <name>` validates that dataset only.

---

### Phase 10

34. **Graph work-budget parameter missing in P8 (`P10.C2.T2`, `P10.C3.T2`)**
    * *Wrong:* P10 passes a `750 ms` / `8 statements` budget into P8's `GraphMemoryAdapter.traverse`, which has no budget parameter and hardcodes `2 s` / `20 statements`.
    * *Fix:* In `P10.C2.T2`, add an optional `work_budget: WorkBudget | None = None` parameter to `GraphMemoryAdapter.traverse` (defaulting to P8's `2 s` / `20 statements` so P8 tests stay green).

35. **Scope `docs/recall-profile.json` input hash (`P10.C6.T3`)**
    * *Fix:* Scope the runtime input digest strictly to recall-relevant files (`app/retrieval/context/*`, `app/services/recall.py`, `app/repositories/recall.py`, and the serving model identity).

36. **Unchecked budget reachability in synthetic eval dataset (`P10.C1.T4`)**
    * *Wrong:* Freezing `evals/datasets/recall-v1/` by hand without checking whether each standard-budget task's `expected` keys actually fit within `max_items=8` and `budget_chars=6000` can make the `>= 0.90` threshold mathematically impossible.
    * *Fix:* Add a mechanical check in `P10.C1.T4` (`evals/run.ps1 -ValidateOnly`) asserting every standard-budget task's expected evidence group fits in `8` items / `6,000` chars before freezing.

---

### Phase 11

37. **Dry-run checksum breaks on `tokens.last_used_utc` and `worker_heartbeats` (`P11.C2.T5`, `P11.C5.T2`, `G3.4`)**
    * *Wrong:* Authenticated `POST /v1/admin/consolidation/preview` must leave DB checksums unchanged even when `last_used_utc` is stale, yet `IdentityService.verify()` updates `tokens.last_used_utc` / `principals.last_seen_utc`, and a running worker updates `worker_heartbeats` every 10 s.
    * *Fix:* (1) Add `IdentityService.verify(token, *, touch_usage: bool = True)` and a `require_owner_readonly` FastAPI dependency in `P11.C2.T5` / `P11.C5.T2` (also reused by P13 bundle preview). (2) Exclude `worker_heartbeats` from the preview logical checksum (or pause the test worker during the checksum step).

38. **P3 skill test breaks after P11 verification tightening (`P11.C4.T1`, `P11.C5.T3`)**
    * *Wrong:* P11 updates `tests/api/test_skills.py` and `tests/recall/test_procedure_source.py`, but forgets `tests/integration/test_skills.py` (from `P3.C5.T4`), which asserts 1 success episode verifies a skill.
    * *Fix:* Explicitly update `tests/integration/test_skills.py` in `P11.C4.T1` (and `tests/api/endpoint_map.py` in `P11.C5.T3` so agents get `403` on `/v1/skills/versions/{id}/verification`), keeping the legacy 1-success case strictly inside `tests/consolidation/test_migration.py` and `test_upgrade_preservation.py`.

---

### Phase 12

39. **New API rate limits break existing bulk-matrix tests (`P12.C3.T3`)**
    * *Wrong:* Default limits (`120 read / 60 write / 30 expensive per 60 s`) will trigger `429` in `test_api_matrix.py` (210+ calls), `test_scope_matrix.py` (410+ calls), and Playwright UI runs.
    * *Fix:* Put the five limits in `app/core/settings.py` with the exact P12 production defaults (`120 / 60 / 30 / 2 / 8`). In-process bulk-matrix test fixtures pass higher limits or an injectable `Clock`; `test_request_limits.py` and real-process `start.ps1` runs always enforce the production defaults.

40. **CORS dev-origin removal breaks `P4.C2.T3`'s middleware test (`P12.C3.T2`)**
    * *Wrong:* `P4.C2.T3` includes Vite dev port `5173` in default `cors_origins`, while `P12.C3.T2` moves it behind an explicit dev flag.
    * *Fix:* Explicitly update `tests/api/test_middleware.py` in `P12.C3.T2` to assert `5173` is excluded by default and allowed only when `AMOS_DEV_CORS_ENABLED=true`.

41. **Missing `-GitRange` mode in `scan-secrets.ps1` (`P12.C4.T3`)**
    * *Wrong:* `P12.C4.T3` scans Git commit history using `scripts/lib/scan-secrets.ps1`, which only supports `-All | -Staged | -Paths`.
    * *Fix:* Add `-GitRange <range>` to `scripts/lib/scan-secrets.ps1` in `P12.C4.T3`.

42. **Offline upgrade checkouts need shared `.tools` and `.cache` (`P12.C6.T4`)**
    * *Fix:* Explicitly pass `AMOS_TOOLS_DIR` and `AMOS_CACHE_DIR` pointing at the main workspace's verified `.tools` and `.cache` when running commands inside temporary `v0.3.0` and `phase-10-pass` checkouts.

---

### Phase 13

43. **Packaged `setup-toolchain.ps1` demands Git & Node (`P13.C2.T2`, `P13.C2.T3`, `G4.01`)**
    * *Wrong:* The bootstrap ZIP excludes `.git`, ships prebuilt `apps/dashboard/dist/`, and replaces `vite preview` with Python `app/dashboard_server/`, yet `setup-toolchain.ps1` fails without `git` and `node`, and `tests/infra/dashboard.tests.ps1` expects `vite preview`.
    * *Fix:* (1) In `P13.C2.T2`, update `tests/infra/dashboard.tests.ps1` to verify the Python `app.dashboard_server` process. (2) In `P13.C2.T3`, add `-RuntimeOnly` (auto-enabled when `.git` is absent and `apps/dashboard/dist` exists) to `setup-toolchain.ps1` so packaged installs only provision `uv` and `python`.

44. **Missing CORS allow-headers & raw-byte duplicate-key parsing for bundle import (`P13.C4.T5`, `P13.C6.T3`)**
    * *Wrong:* Bundle import sends `X-Amos-Target-Scope`, `X-Amos-Preview-Hash`, and `X-Amos-Confirm`, which are missing from `P4.C2.T3`'s CORS `allow_headers` (breaking browser preflight). Also, FastAPI's default JSON parser silently collapses duplicate JSON keys.
    * *Fix:* In `P13.C4.T5`: (1) read raw bytes via `await request.body()` and parse with `json.loads(..., object_pairs_hook=reject_duplicate_keys)` before Pydantic validation; (2) add the three `X-Amos-*` headers to CORS `allow_headers` in `app/api/middleware.py` and update `tests/security/test_http_boundaries.py`.

45. **Ambiguous optional migration `0012` (`P13.C4.T1`, `P13.C5.T1`)**
    * *Wrong:* Leaving whether migration `0012` exists as a runtime decision creates unnecessary branching across `C1.T2`, `C4.T1`, `C5.T1`, and `G4.15`.
    * *Fix:* Commit to one clean migration `0012_bundles_and_restores.py` in `P13.C4.T1` with two tables (`bundle_import_receipts` and `restore_requests`, including the unique partial index for 1 active restore per instance).

46. **Candidate-freeze circularity on `docs/handoff/P13.md` (`P13.C7`–`P13.C9`)**
    * *Wrong:* `P13.C9.T4` updates/verifies `docs/handoff/P13.md` after `P13.C7` already froze the `v1.0.0` candidate commit.
    * *Fix:* Exclude `docs/handoff/`, `docs/evidence/`, `docs/journal.md`, `docs/STATUS.md`, `docs/status.json`, and `artifacts/releases/` from both the release source-input hash and the ZIP payload.

---

## 3. Post-Fix Verification Checklist (Run Before Freezing `BUILD_PLAN.md`)

After applying all edits to the 4 planning files, verify:
- [ ] Zero references to `npm install --before`, `R01–R18`, `dist/config.json`, `e2e/.stack.json`, `data/run/worker.stop`, `system_context()`, or `"main holds no memories"` remain.
- [ ] `01-execution-protocol.md` Rule 10 lists exact Immutable vs. Mutable files and Rule 5 clarifies `v0.1.0`–`v0.3.0` vs. `v1.0.0` tag targets.
- [ ] `P2`, `P3`, `P6`, `P7` inline task bullets match their top-of-phase rules, and redundant override paragraphs are removed.
- [ ] `03-tasklist.md` has continuous, unbroken phases from `P0.C1.T1` through `P13.C9.T4` and `G1`–`G4`.
- [ ] All Markdown links between the 4 files resolve cleanly.