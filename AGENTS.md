# AGENTS.md — YuzMemory (Autonomous Build v2)

> **Workspace note:** `C:\Apps\yuzmemory` is the single-repository build workspace. Canonical planning sources live under `.docs/` (strictly read-only during build execution). Micro-task playbooks live under `.docs/micro-tasks/`. At `P1.C4.T7`, update this `AGENTS.md` in-place with P1+ script commands and create `CLAUDE.md` importing `@AGENTS.md`.

## 1. Post-Compaction & Session Re-Anchor (RUN FIRST EVERY SESSION)
Never trust a compacted summary or memory for current build state. Before doing any work after a fresh session or context compaction:
1. Read `docs/journal.md` in full (not just the tail) and the latest close-out record in `docs/evidence/`.
2. Identify the exact current phase, checkpoint, and task using Rule 6 (Resume Rule) of `docs/planning-source/01-execution-protocol.md`.
3. Open **only** the single current micro-task file in `.docs/micro-tasks/<Phase>/` (plus `docs/planning-source/02-shared-specifications.md` if checking a contract).
4. Resume from the exact next pending step—never re-run completed tasks with valid evidence, and never skip pending close-out commits or tags.

## 2. What This Is & The Goal
**YuzMemory** is a local-first, offline-capable memory service for coding agents on Windows 10/11 (PostgreSQL + pgvector/fallback, FastAPI REST `/v1`, stdio MCP server with 13 tools, React/Vite owner dashboard).
- **Goal:** Execute the autonomous v2 build plan sequentially from **P0 through P13** across four stop-safe release lines:
  - **v0.1 Core (P0–P6 / G1):** MCP save/recall, provenance, hybrid search, backup/restore.
  - **v0.2 Control (P7–P8 / G2):** Owner dashboard and PostgreSQL-native graph exploration.
  - **v0.3 Intelligence (P9–P11 / G3):** Controlled auto-extraction, adaptive recall, consolidation, and skills.
  - **v1.0 (P12–P13 / G4):** Hardening, security/reliability verification, bootstrap packaging, and 16-step acceptance.

## 3. Where to Build & Workspace Boundaries
- **Single-repo workspace:** `C:\Apps\yuzmemory` (pre-existing owned items allowed: `.git/`, `.docs/`, `AGENTS.md`, `assets/`, `.opencode/`, and gitignored `desktop.ini`).
- **Canonical planning sources (READ-ONLY during execution):** `.docs/00-skeleton-plan.md`, `.docs/01-execution-protocol.md`, `.docs/02-shared-specifications.md`, `.docs/03-tasklist.md`. Never modify `.docs/` during build execution.
- **Scratch & temp:** `C:\Apps\yuzmemory\.agents-temp\<run-id>\` only. Clean up only resources owned by the current run.
- **Kickoff freeze:** Import the 4 active planning files byte-for-byte from `.docs/` into `docs/planning-source/`, assemble `BUILD_PLAN.md` (LF, UTF-8 without BOM), write `docs/plan-manifest.json`, and set both read-only before starting `P0.C1.T1`.

## 4. How to Execute (Strict Single-Task Loop)
1. **One agent, one task at a time.** No sub-agents, no parallel sessions, no batching multiple tasks. Follow `.docs/micro-tasks/<Phase>/<Task>.md` one file at a time.
2. **Task loop:** Read task + Done-when check -> append `START` (with new attempt id) to `docs/journal.md` -> do the work -> run the exact check -> save command + redacted output to `docs/evidence/<phase>/<task-id>.txt` -> append `DONE`, `FAIL`, or `BLOCKED` before opening another task.
3. **Failure & repair loop (max 3 attempts):** Try written task -> diagnosed repair -> written fallback. After 3 failures, record `BLOCKED`. If a later check finds an earlier defect, close the check's attempt, append a `NOTE` naming the owning task, open a repair attempt on that owner, preserve old evidence, rerun affected checks, commit the repair, then return.
4. **Checkpoint close-out:** Only when zero `START`s remain and the checkpoint Exit check passes -> retain close-out record -> append `CHECKPOINT-PASS` once -> commit `<checkpoint id>: <title>`.
5. **Phase close-out:** Run phase gate -> same-agent adversarial self-audit -> release gate (G1–G4) if applicable -> handoff validation -> final Exit check -> append `CHECKPOINT-PASS` and `PHASE-PASS` -> commit -> create required local tags (`phase-<n>-pass`, `vX.Y.Z`). Never append `DONE` after `PHASE-PASS`.

## 5. High-Level File Structure & Architecture Boundaries
Do not hardcode a full tree here—use `scripts/lib/layout.json` and `docs/ARCHITECTURE.md` (created in P1) as the live structure truth.
- `services/backend/app/`: `core`, `domain`, `repositories`, `services`, `api`, `mcp`, `graph`, `retrieval`, `providers`, `workers`.
- `apps/dashboard/`: React/TypeScript/Vite owner UI (`src/app`, `src/api`, `src/features`).
- `packages/contracts/`: JSON Schemas and generated TypeScript API types (`@yuzmemory/contracts`).
- `scripts/`, `evals/`, `tests/`, `docs/`, `assets/`: Automation, gates, frozen eval corpora, evidence, ADRs, icons.
- **Hard import boundaries:** Only `app/services` and tests may import `app/repositories`. `app/domain` has no DB imports. `app/mcp` is a thin loopback REST client and must never import `sqlalchemy`, `psycopg`, or backend service/repo layers.

## 6. Must Do (Non-Negotiable Invariants)
- **Windows PowerShell 5.1 safety:** All `.ps1` scripts must be **ASCII-only**, format/parse dates and numbers with `[Globalization.CultureInfo]::InvariantCulture`, use `ConvertTo-Json -Depth 10`, and write data files as **UTF-8 without BOM, LF line endings**.
- **Isolation & data safety:** All automated tests run against uniquely owned `yuzmemory_test_<run-id>` DBs, ports, credentials, and processes. Never mutate `main` in tests.
- **Loopback & offline:** Bind all services to `127.0.0.1` / `localhost` / `[::1]`. Keep remote LLM/embedding providers disabled by default. All tests must pass offline (dead proxy outside loopback).
- **Redaction:** Never print, log, or commit tokens, passwords, raw user/computer names, or secrets.
- **Time limits:** Query commands <= 20 s; ordinary tasks <= 15 min; approved downloads <= 45 min.
- **P1+ command rule:** Only list scripts in `AGENTS.md` once they actually exist on disk (`S-P1-9` validates every named command).

## 7. Forbidden to Do (Class C & Anti-Drift Rules)
- **NEVER** request admin elevation, change system/machine settings, disable security software, or modify files outside `C:\Apps\yuzmemory`.
- **NEVER** bind non-loopback addresses, enable remote providers, push to Git remotes, or publish packages.
- **NEVER** download from hosts outside `docs/autonomy-policy.json` (`download_allowlist`) or run unverified binaries.
- **NEVER** weaken a test assertion, lower a frozen eval threshold, edit expected eval answers, or fake a `PASS` / release tag.
- **NEVER** edit frozen files (`BUILD_PLAN.md`, `docs/plan-manifest.json`, `docs/autonomy-policy.json`, frozen thresholds, accepted original evidence, or past journal lines) or move an existing Git tag.
- **NEVER** touch the user's real browser profile or use Chrome fallback (UI tests use installed Microsoft Edge with an isolated `.agents-temp/<run-id>/` profile).

## 8. Completion Proof & Milestone Report Format
A task is complete **only** when its named check has been executed and its redacted evidence is saved. At every checkpoint/phase boundary (or blocker), report concisely:
- **Phase / Checkpoint / Task:** Current ID and state (`DONE`, `CHECKPOINT-PASS`, `PHASE-PASS`, `PARTIAL`, `BLOCKED`).
- **Observed Checks & Evidence:** Exact commands run and paths under `docs/evidence/`.
- **Verified Source / Config:** Commit hash, profile/tier, and any active fallbacks vs. full capabilities.
- **Owned Resources:** Retained vs. cleaned up test resources.
- **Blockers & Next Action:** Exact blocker (if any) or the next task ID / verified close-out state.
