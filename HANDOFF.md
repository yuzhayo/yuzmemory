# HANDOFF - YuzMemory

The project's handoff. **Overwrite this file; do not append to it.** Whoever finishes a
chunk of work rewrites it, so the next session - different chat, different agent,
different day - knows what to do without the commander explaining.

The vault at `C:\Apps\obsidian\vault` holds memory and engineering law. Its `02-state\05-now.md`
is the latest-work board across all projects (this project owns one row there), not this
project's handoff. Read this file for what yuzmemory is doing; read the vault for how to
work and who the commander is (`01-law\06-operator.md`).

_Last updated: 2026-12-19 by Gemini Web_

## Product in one line

A shared brain for the commander's agents (OpenCode local; Gemini, GPT, Claude on the web
through the PC agent) on this PC. Agents save and recall memory and skills so they improve
with use; the commander reviews from a web dashboard at `http://127.0.0.1:6699`. At the
end it absorbs the Obsidian vault, which then retires. Command and tool name: `yuzmemory`.

## Current state (build has NOT started)

- **Specs LOCKED (`+R`):** `plan\00-goal.md` and `plan\01-skeleton.md` (8 phases `S1`–`S8`,
  all decisions `D1`–`D11` commander-approved, add-ons `O1`–`O14` outside v1.0). Never edit.
- **Plan expansion COMPLETE:** All 8 phase maps (`S1-foundation.md`..`S8-absorb-and-ship.md`)
  and all **44/44 checkpoint todo lists (`S1.1`–`S8.6`, 392 single-action todos)** are
  expanded, dry-run hardened, and tracked under `plan\checkpoints\`.
- **Independent audits CLOSED:** All **8 verified Blockers** (`82501f5`) and all **14
  Should-Fix items** across Phases S2–S7 (`ea8b87d`) and Phase S8 (`1950e71`) from the
  independent Claude + Gemini audits are patched and verified on disk.
- **Zero source code written:** No `src\`, `scripts\`, `tests\`, `data\`, or `VERSION` yet.
  Stale `.agents-temp\` scratch leftovers were cleaned; the repo holds only `plan\` plus
  essential repo files (`AGENTS.md`, `HANDOFF.md`, `MAP.md`, `.gitignore`,
  `.opencode\agents\yuzmemory.md`, `assets\icons\`).

## Decisions summary (all settled)

- **D1–D3:** SQLite (`store\` sole SQL owner), server-rendered Jinja + htmx dashboard,
  keyword FTS5 first (no model on critical path).
- **D4–D7:** Local REST JSON backend on `127.0.0.1:6699`; command `yuzmemory`; `web\`,
  `mcp\`, `cli\`, and `plugin\` are HTTP-only clients.
- **D8 Auto/Manual:** Default Auto. Manual holds all agent writes (saves, edits, archives,
  pins, unpins, skill v1/v2 proposals) in Inbox while handoffs, skill outcomes, commander,
  and system `importer` stay live.
- **D9–D10:** OpenCode V2 plugin delivers hot context + bounded per-turn auto-recall; S8
  imports vault idempotently, disables (not deletes) `C:\Apps\obsidian\opencode-bridge`
  while keeping the vault writable through the 7-day real-use check, and retires the vault
  read-only (`+R`) only after `scripts\real-use-check.ps1` returns `PASS`.
- **D11:** `O1`–`O14` stay outside v1.0.

## Next

1. **Start Phase S1 build at `S1.1.1` on commander `"go"`:** Follow
   `.opencode\agents\yuzmemory.md` and `plan\checkpoints\S1.1-scaffold-version-demo.md`
   (`S1.1.1`–`S1.1.9`), create `docs\journal.md` on the first `START`, bump `VERSION` per
   checkpoint via `scripts\version.ps1`, and stop at the end of every phase demo (`demo-s1.ps1`
   ..`demo-s8.ps1`) to report to the commander.

## Blocked

- Nothing.

## Files that matter right now

- `AGENTS.md` — local restriction layer, read order, and `Latest change` line.
- `MAP.md` — root folder tree and file ownership contract.
- `.opencode\agents\yuzmemory.md` — the `yuzmemory` agent manual (task loop, version/archive/safety rules).
- `plan\00-goal.md` & `plan\01-skeleton.md` — locked commander specs (read-only `+R`).
- `plan\checkpoints\S1-foundation.md` & `S1.1-scaffold-version-demo.md` — first build phase & checkpoint.
- Vault `01-law\06-operator.md` & `01-law\12`–`23` — operator profile, engineering law, skills, and expansion playbook.
- Git tag `plan-archive-2026-12-18` — old pre-v3 plan archive (reference only; never execute).

## How to continue without asking the operator

Read this file, then open only the current phase map and checkpoint todo list (`S1.1` first).
Do not ask "what should I do next", and do not hand the commander technical choices. Rewrite
this file cleanly at the end of each session.
