# S5 - Tidy and Ship

Goal: memory stays organized as it grows, the Obsidian vault moves into YuzMemory, and a fresh clone sets up with one command.
Depends on: S4 passed.
Protocol: `..\02-protocol.md`.

## Commander demo (about 8 minutes)

1. `yuzmem import-vault C:\Apps\obsidian\vault`, then search for a decision you know is in `01-decisions` - it is found, with the vault path as source.
2. `yuzmem tidy --dry-run` changes nothing and prints what it would propose; the real run puts proposals in the Inbox; approve a merge, then undo it.
3. Fresh clone in a temp folder: `scripts\setup.ps1`, then `scripts\demo-final.ps1` passes.

## Tasks

| ID | Task | Done when |
|---|---|---|
| S5.0 | Write `scripts\demo-final.ps1` first: the final scenario in `00-goal.md`, from a clean clone | Runs and fails until S5 is built |
| S5.1 | `yuzmem tidy --dry-run` and `--apply`: near-duplicate memories, stale items (not read or updated for N days, never pinned), skills with repeated failures. Output is proposals only | Dry run leaves table checksums unchanged; apply creates proposals only and never edits memories directly |
| S5.2 | Approve of merge or archive keeps originals and links them; Inbox gets an Undo for the last decisions | Test: approve a merge, undo, both items active again |
| S5.3 | `yuzmem import-vault <path>`: `05-now` becomes the project handoff; decision rows become decision memories; session notes become events; other notes become notes; idempotent by path and hash; source is the vault path | Run twice, no duplicates; a known decision phrase is found by search; item count equals note count |
| S5.4 | `scripts\setup.ps1`: `uv sync`, create database, owner token and first agent tokens (printed once), start, health check, print connect snippets. Safe to re-run | Fresh clone in a temp folder: setup then `/health` 200; second run damages nothing |
| S5.5 | Docs: `README.md` (run it), `docs\RUNBOOK.md` (backup, restore, rotate tokens, troubleshooting), `docs\ARCHITECTURE.md` (one page, from `docs\MAP.md`) | A test confirms every script name written in the docs exists |
| S5.6 | Run `demo-final.ps1` on a clean clone, write `CHANGELOG.md`, tag `v1.0.0` | Green; tag exists |
| S5.7 | Retire the scaffolding: append a vault decision "vault migrated to YuzMemory", update `memory.md` pointer, keep the vault read-only as archive | Decision row exists; commander confirms |
