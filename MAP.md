# MAP - YuzMemory folder tree and file ownership

Structure is a contract (`01-law/15-ownership-first-modular-structure.md`). Update this file
in the same commit as any file or folder move. Every folder owns one coherent job; no
dumping grounds (`utils`, `common`, `manager`).

## Current repository layout (pre-build)

```text
C:\Apps\yuzmemory\
  AGENTS.md                       Local restriction layer, read order, and latest-change line
  HANDOFF.md                      Live project handoff (overwritten each session)
  MAP.md                          This file: root folder tree and ownership contract
  .gitignore                      Keeps runtime data, logs, caches, dist, and .agents-temp out of git
  .opencode\agents\yuzmemory.md   Plan expansion brief, build loop, version/archive/safety rules
  assets\icons\                   Application icons
  plan\
    00-goal.md                    LOCKED (read-only): goal, abilities 1-10, invariants 1-11, D1-D11
    01-skeleton.md                LOCKED (read-only): phases S1-S8, handoffs, proofs, coverage, O1-O14
    checkpoints\
      S1-foundation.md                  Phase S1 checkpoint map (S1.1-S1.5)
      S1.1-scaffold-version-demo.md     S1.1 todo list (9 todos: S1.1.1-S1.1.9)
      S1.2-store-migrations-boundary.md S1.2 todo list (8 todos: S1.2.1-S1.2.8)
      S1.3-api-health-lifecycle.md      S1.3 todo list (9 todos: S1.3.1-S1.3.9)
      S1.4-crash-backup-restore.md      S1.4 todo list (8 todos: S1.4.1-S1.4.8)
      S1.5-autostart-s1-demo.md         S1.5 todo list (8 todos: S1.5.1-S1.5.8)
      S2-remember.md                    Phase S2 checkpoint map (S2.1-S2.6)
      S2.1-schema-identities-projects.md S2.1 todo list (9 todos: S2.1.1-S2.1.9)
      S2.2-secrets-redaction-untrusted.md S2.2 todo list (8 todos: S2.2.1-S2.2.8)
      S2.3-records-locks-fts5.md        S2.3 todo list (9 todos: S2.3.1-S2.3.9)
      S2.4-rest-api-doors.md            S2.4 todo list (9 todos: S2.4.1-S2.4.9)
      S2.5-cli-mcp-boundary.md          S2.5 todo list (10 todos: S2.5.1-S2.5.10)
      S2.6-e2e-restart-s2-demo.md       S2.6 todo list (8 todos: S2.6.1-S2.6.8)
      S3-start-warm.md                  Phase S3 checkpoint map (S3.1-S3.5)
      S3.1-handoffs-schema-service.md   S3.1 todo list (9 todos: S3.1.1-S3.1.9)
      S3.2-hot-context-cap-pins.md      S3.2 todo list (9 todos: S3.2.1-S3.2.9)
      S3.3-rest-api-context-parallel.md S3.3 todo list (9 todos: S3.3.1-S3.3.9)
      S3.4-cli-mcp-warm-start.md        S3.4 todo list (9 todos: S3.4.1-S3.4.9)
      S3.5-e2e-parallel-s3-demo.md      S3.5 todo list (8 todos: S3.5.1-S3.5.8)
      S4-push.md                        Phase S4 checkpoint map (S4.1-S4.5)
      S4.1-settings-logs-store.md       S4.1 todo list (9 todos: S4.1.1-S4.1.9)
      S4.2-auto-recall-engine.md        S4.2 todo list (9 todos: S4.2.1-S4.2.9)
      S4.3-rest-api-cli-recall.md       S4.3 todo list (9 todos: S4.3.1-S4.3.9)
      S4.4-opencode-plugin-installer.md S4.4 todo list (9 todos: S4.4.1-S4.4.9)
      S4.5-e2e-live-opencode-s4-demo.md S4.5 todo list (8 todos: S4.5.1-S4.5.8)
      S5-review.md                      Phase S5 checkpoint map (S5.1-S5.6)
      S5.1-timeline-undo-purge-api.md   S5.1 todo list (10 todos: S5.1.1-S5.1.10)
      S5.2-web-shell-htmx-timeline.md   S5.2 todo list (9 todos: S5.2.1-S5.2.9)
      S5.3-memory-screen-test-recall.md S5.3 todo list (9 todos: S5.3.1-S5.3.9)
      S5.4-agents-projects-screen.md    S5.4 todo list (9 todos: S5.4.1-S5.4.9)
      S5.5-health-backup-screen.md      S5.5 todo list (9 todos: S5.5.1-S5.5.9)
      S5.6-e2e-dashboard-s5-demo.md     S5.6 todo list (8 todos: S5.6.1-S5.6.8)
      S6-learn.md                       Phase S6 checkpoint map (S6.1-S6.6)
      S6.1-skills-schema-outcomes-locks.md S6.1 todo list (10 todos: S6.1.1-S6.1.10)
      S6.2-auto-manual-inbox-router.md  S6.2 todo list (9 todos: S6.2.1-S6.2.9)
      S6.3-skill-index-api-doors.md     S6.3 todo list (10 todos: S6.3.1-S6.3.10)
      S6.4-inbox-skills-health-ui.md    S6.4 todo list (10 todos: S6.4.1-S6.4.10)
      S6.5-canonical-playbook.md        S6.5 todo list (9 todos: S6.5.1-S6.5.9)
      S6.6-e2e-learning-s6-demo.md      S6.6 todo list (8 todos: S6.6.1-S6.6.8)
      S7-tidy.md                        Phase S7 checkpoint map (S7.1-S7.5)
      S7.1-tidy-schema-lock-safe-detectors.md S7.1 todo list (9 todos: S7.1.1-S7.1.9)
      S7.2-history-preserving-ops-and-undo.md S7.2 todo list (9 todos: S7.2.1-S7.2.9)
      S7.3-auto-manual-tidy-runner.md   S7.3 todo list (9 todos: S7.3.1-S7.3.9)
      S7.4-tidy-api-cli-mcp-inbox-ui.md S7.4 todo list (9 todos: S7.4.1-S7.4.9)
      S7.5-e2e-tidy-s7-demo.md          S7.5 todo list (8 todos: S7.5.1-S7.5.8)
      S8-absorb-and-ship.md             Phase S8 checkpoint map (S8.1-S8.6)
      S8.1-vault-importer-filter-digest.md S8.1 todo list (9 todos: S8.1.1-S8.1.9)
      S8.2-parity-full-import-warm-start.md S8.2 todo list (9 todos: S8.2.1-S8.2.9)
      S8.3-repoint-agents-disable-bridge.md S8.3 todo list (9 todos: S8.3.1-S8.3.9)
      S8.4-readme-clean-clone-final-scenario.md S8.4 todo list (9 todos: S8.4.1-S8.4.9)
      S8.5-real-use-eval-harness-gate.md S8.5 todo list (9 todos: S8.5.1-S8.5.9)
      S8.6-retire-vault-release-v1-archive-plan.md S8.6 todo list (10 todos: S8.6.1-S8.6.10)
  .agents-temp\                   [git-ignored] Scratch test DBs and post-build archived checkpoints
```

## Target application layout (built across S1-S8)

```text
C:\Apps\yuzmemory\
  VERSION                 Single checked-in X.Y.Z version source (read dynamically everywhere)
  MAP.md                  This file: live folder-and-file ownership map
  AGENTS.md               Local restriction layer and latest-change line
  HANDOFF.md              Live project handoff
  README.md               Setup, daily use, backup/restore, troubleshooting (S8)
  pyproject.toml          Python package metadata reading VERSION dynamically (S1)
  plan\                   Locked 00-goal.md, 01-skeleton.md, and checkpoints\ (during build)
  src\yuzmemory\
    store\                THE ONLY data-access layer: SQLite, FTS5, numbered migrations, live backup, purge registry, and all repos incl. S8 import/eval (S1-S8)
    security\             Agent & commander tokens, project/shared scopes, canonical project resolution, commander-lock guard policy, secret guard, unbreakable untrusted wrapper (S2-S6)
    records\              Facts, decisions, events, note-shaped metadata, version history, shared timeline emitter, undo, confirmed owner hard-delete (S2, S5)
    handoffs\             Default project handoff, optional named task handoffs (with close/expire), principal-scoped cross-project latest-work list (S3)
    recall\               Hot-tier cap/meter (all auto-built sections bounded incl. hot skill index), keyword auto-recall ranking, small-talk filter, structured recall/context log, Test recall preview (S3-S6)
    skills\               Skill versions, worked/failed outcomes, duplicate candidate helpers, citations, three-way canonical playbook (S6)
    inbox\                Auto/Manual mode router (gates agent saves/edits/archives/pins/unpins/skills; keeps handoffs, skill outcomes, commander & importer live), Inbox proposals & timeline (S6-S7)
    tidy\                 Within-scope duplicate detection, lock-safe merge/archive with undo, stale hot-item unpinning with undo, merged-ID survivor resolution (S7)
    importer\             Idempotent filtered Obsidian vault importer (system actor `importer`) and sample parity checker (S8)
    eval\                 7-day real-use check evaluator querying context/recall/citation/timeline logs via `store\eval_repo.py` (S8)
    api\                  Local REST JSON service on 127.0.0.1:6699 - the single write owner (S1-S8)
    web\                  Server-rendered dashboard (Jinja + htmx, five screens), calling api\ over HTTP only (S5-S6)
    mcp\                  MCP stdio server for OpenCode - HTTP client of api\, never imports store\ (S2-S6)
    cli\                  The yuzmemory command for web agents & commander - HTTP client of api\, never imports store\ (S2-S8)
  plugin\                 OpenCode V2 plugin source (installed into allowlisted OpenCode slot in S4)
  scripts\                PowerShell 5.1 scripts: setup, start/stop, login auto-start, backup/restore, version, test, demo-s1..s8
  tests\                  Automated unit, boundary, crash/live-backup, and exit-proof tests (throwaway DBs only)
  docs\                   Runtime build journal (journal.md) and blocker record (BLOCKED.md) during build
  data\                   [git-ignored] Runtime main.db, backups\ (incl. durable backups\external\ for rollback), tokens\
  logs\                   [git-ignored] Redacted service and structured auto-recall logs
  .agents-temp\           [git-ignored] Scratch test DBs and post-build archived plan files
```

## Ownership boundaries (enforced by tests)

1. **Single database owner (`store\`):** Only `src\yuzmemory\store\` opens SQLite or writes
   SQL (including S8 `import_repo.py` and `eval_repo.py`). S1's boundary test enforces this
   so a future PostgreSQL swap (O11) stays one contained change.
2. **Strict API clients (`web\`, `mcp\`, `cli\`, `plugin\`):** Every client talks only to
   the local REST JSON service on `127.0.0.1:6699` (`api\`). None may import `store\` or
   touch `data\main.db` directly.
3. **Single recall engine (`recall\`):** `recall\` owns hot-tier assembly (including the
   bounded lightweight skill index), cap enforcement across all auto-built sections,
   keyword ranking, small-talk filtering, and recall logging so OpenCode auto-recall,
   Memory "Test recall" (via HTTP `dry_run=True`), CLI, and future O14 produce identical
   results.
4. **Shared guards & mode router (`security\`, `inbox\`):** `security\` owns commander-lock
   guards (`assert_not_locked`) called by `records\`, `skills\`, and `tidy\`; `inbox\` owns
   Auto/Manual gating for all agent writes (holding saves, learned items, edits, archives,
   pins, unpins, and skill proposals in Manual while keeping handoffs, skill outcomes,
   commander actions, and `importer` live).
5. **Durable external backups (`data\backups\external\`):** Backups of allowlisted
   out-of-repo files (S1/S2/S4/S6/S8) live in git-ignored `data\backups\external\`, never
   in scratch `.agents-temp\`, so rollback survives the entire 7-day trial.
6. **Post-build plan cleanup:** After `v1.0.0` is tagged and pushed (verified to contain
   `plan\checkpoints\`), `plan\checkpoints\` moves out of tracked `plan\` into
   `.agents-temp\plan-archive-v1.0.0\` (retained on disk until the commander says to delete
   it; permanent copy preserved in git tag `v1.0.0`).
