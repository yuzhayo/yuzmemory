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
      S1-foundation.md            Phase S1 checkpoint map (S1.1-S1.5)
      S2-remember.md              Phase S2 checkpoint map (S2.1-S2.6)
      S3-start-warm.md            Phase S3 checkpoint map (S3.1-S3.5)
      S4-push.md                  Phase S4 checkpoint map (S4.1-S4.5)
      S5-review.md                Phase S5 checkpoint map (S5.1-S5.6)
      S6-learn.md                 Phase S6 checkpoint map (S6.1-S6.6)
      S7-tidy.md                  Phase S7 checkpoint map (S7.1-S7.5)
      S8-absorb-and-ship.md       Phase S8 checkpoint map (S8.1-S8.6)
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
    store\                THE ONLY data-access layer: SQLite, FTS5, numbered migrations, live backup (S1)
    security\             Agent tokens, project/shared scopes, canonical project resolution, commander locks, secret guard, unbreakable untrusted wrapper (S2-S6)
    records\              Facts, decisions, events, note-shaped metadata, version history, undo, confirmed owner hard-delete (S2, S5)
    handoffs\             Default project handoff, name-only optional task handoffs, auto-built cross-project latest-work list (S3)
    recall\               Hot-tier cap/meter, keyword auto-recall ranking, small-talk filter, structured recall log, Test recall preview (S3-S5)
    skills\               Skill versions, worked/failed outcomes, bounded hot skill index, Auto/Manual Inbox queue (S6)
    tidy\                 Duplicate detection, lock-safe merge/archive with undo, stale hot-item unpinning with undo (S7)
    importer\             Idempotent filtered Obsidian vault importer and parity checker (S8)
    api\                  Local REST JSON service on 127.0.0.1:6699 - the single write owner (S1-S8)
    web\                  Server-rendered dashboard (Jinja + htmx, five screens), calling api\ only (S5-S6)
    mcp\                  MCP stdio server for OpenCode - HTTP client of api\, never imports store\ (S2-S6)
    cli\                  The yuzmemory command for web agents & commander - HTTP client of api\, never imports store\ (S2-S8)
  plugin\                 OpenCode V2 plugin source (installed into allowlisted OpenCode slot in S4)
  scripts\                PowerShell 5.1 scripts: setup, start/stop, login auto-start, backup/restore, version, test, demo-s1..s8
  tests\                  Automated unit, boundary, crash/live-backup, and exit-proof tests (throwaway DBs only)
  docs\                   Runtime build journal (journal.md) and blocker record (BLOCKED.md) during build
  data\                   [git-ignored] Runtime main.db, backups, tokens\
  logs\                   [git-ignored] Redacted service and structured auto-recall logs
  .agents-temp\           [git-ignored] Scratch test DBs and post-build archived plan files
```

## Ownership boundaries (enforced by tests)

1. **Single database owner (`store\`):** Only `src\yuzmemory\store\` opens SQLite or writes
   SQL. S1's boundary test enforces this so a future PostgreSQL swap (O11) stays one
   contained change.
2. **Strict API clients (`web\`, `mcp\`, `cli\`, `plugin\`):** Every client talks only to
   the local REST JSON service on `127.0.0.1:6699` (`api\`). None may import `store\` or
   touch `data\main.db` directly.
3. **Single recall engine (`recall\`):** `recall\` owns hot-tier assembly, cap enforcement,
   keyword ranking, small-talk filtering, and recall logging so OpenCode auto-recall,
   Memory "Test recall", CLI, and future O14 produce identical results.
4. **Post-build plan cleanup:** After `v1.0.0` ships, `plan\checkpoints\` moves out of
   tracked `plan\` into `.agents-temp\plan-archive-v1.0.0\` (retained on disk until the
   commander says to delete it; permanent copy preserved in git tag `v1.0.0`).
