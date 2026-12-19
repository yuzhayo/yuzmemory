# Phase S7 - Tidy (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S7.1` through `S7.5`) into its
> todo list `plan\checkpoints\S7.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never skip a gate or weaken a check.

**Goal:** Deliver automated, lock-safe memory hygiene: detect duplicate and stale items,
merge duplicates and archive stale records while preserving full version history, unpin
stale hot-tier items when hot-tier space runs low, skip all commander-locked skills and
memory items, apply changes with undo in Auto mode or queue them as Inbox proposals in
Manual mode, and expose reusable merge/archive semantics — ready to hand off to S8
(Absorb and ship).

**Architecture:** Numbered migration `0007_tidy_runs_and_merges.sql` inside
`src\yuzmemory\store\` adds `tidy_runs` and `record_merges` (linking canonical survivor,
absorbed record, preserved version history, and merge undo snapshots) while leaving
`0001`–`0006` untouched. `src\yuzmemory\tidy\` owns configurable thresholds (staleness
age, duplicate similarity, hot-tier pressure percentage), candidate detection (always
excluding commander-locked skills and locked memory items), history-preserving
merge/archive/unpin operations with full undo support, and Auto/Manual execution through
S6's Inbox router (`actor='tidy'`). `src\yuzmemory\api\` exposes `/v1/tidy/*` on
`127.0.0.1:6699`; `web\` (Inbox tidy proposals & undo cards), `cli\` (`yuzmemory tidy`),
and `mcp\` remain strict HTTP clients that never import `store\`.

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Jinja2 +
vendored local `htmx.min.js`, `httpx`, `mcp` SDK, pytest, PowerShell 5.1 (ASCII-only,
UTF-8 without BOM, LF endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED, Ability 6, Ability 2, Invariants 3–6, D8),
`plan\01-skeleton.md` (LOCKED, Phase S7), `MAP.md`, `.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Consumes S6 handoff: skills with outcomes, secret guard on skills/proposals, commander
  locks (blocking Auto, tidy, and explicit agent edits/archives on skills and memory
  rules), bounded lightweight skill index in hot context, Auto/Manual switch on Health
  (default Auto; Manual holds all agent writes — saves, learned items, edits, archives,
  pins, unpins, and skill proposals — while keeping handoffs, skill outcomes, `commander`,
  and S8's `importer` live immediately), Inbox timeline, Skills screen, playbook
  (including pinning and ID citation), proven OpenCode and web-agent CLI wiring, and
  accumulating work data.
- Single database owner: `store\` is the only folder touching SQLite or SQL; `web\`,
  `mcp\`, `cli\`, and `plugin\` never import `store\` (D1, `MAP.md`).
- History kept: every merge, archive, and unpin preserves complete prior version history;
  nothing is silently overwritten or lost (Ability 6, Invariant 3).
- Reversible non-delete corrections: tidy merges, stale archives, and cap-pressure
  unpins are all undoable with full history intact (Ability 7, Invariant 4).
- Commander-locked skills and commander-locked memory items are left completely untouched
  by tidy (never merged, archived, retired, or unpinned) until unlocked by the commander
  (Ability 4, Ability 6, Invariant 6).
- Auto/Manual switch applies to tidy: Auto applies merges, archives, and unpins
  immediately into the Inbox chronological timeline with undo; Manual queues them as
  Inbox proposals for commander approve/reject (Ability 5, Ability 6, Invariant 6).
- Every tidy write records `actor='tidy'` and UTC timestamp (Invariant 5).
- Works offline with zero AI models (Invariants 8, 9; D3).
- Not in S7: vault import/absorption, packaging, or weekly tidy Windows Task Scheduler
  (`O6` stays outside v1.0).

## S7 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0007_tidy_runs_and_merges.sql` — schema for
  `tidy_runs` (run metadata, mode, counts, timestamps) and `record_merges` (survivor ID,
  absorbed ID, preserved versions/links JSON, undo token, reversed flag).
- `src\yuzmemory\store\tidy_repo.py` — SQL queries for tidy run logs, merge lineage,
  stale candidate lookups, and hot-tier pin age lookups (sole DB layer).
- `src\yuzmemory\tidy\config.py` — documented tidy defaults (`stale_days=30`,
  `duplicate_threshold=0.82`, `hot_pressure_pct=80`, `hot_stale_days=14`).
- `src\yuzmemory\tidy\detector.py` — deterministic keyword/token duplicate detector
  (building on S6's `duplicates.py`), stale record/skill detector, and cap-pressure
  stale-hot-item detector, strictly filtering out commander-locked skills and locked
  memory items plus active handoffs.
- `src\yuzmemory\tidy\operations.py` — history-preserving `merge_records`,
  `archive_stale_item`, `unpin_stale_hot_item`, merged-ID survivor alias resolution
  (`resolve_survivor_id` so citations/logs referencing a merged-away ID still resolve to
  the survivor for S8.5), and reversible `undo_merge` / `undo_archive` / `undo_unpin`
  (registering `record_merges` with S5.1's `PurgeRegistry`, refusing `undo_merge` if
  either record was hard-deleted, and delegating to S5's generic undo engine).
- `src\yuzmemory\tidy\runner.py` — Auto/Manual tidy orchestrator: runs detectors
  (respecting `security\locks.py`), applies actions with undo tokens in Auto mode
  (emitting timeline events via `records\timeline.py`), or queues typed
  `merge`/`archive`/`unpin` proposals in Manual mode via S6's `inbox\router.py`.
- `src\yuzmemory\api\tidy_routes.py` — REST JSON endpoints on `127.0.0.1:6699`:
  `POST /v1/tidy/run`, `POST /v1/tidy/preview`, `GET /v1/tidy/runs`,
  `POST /v1/tidy/merges/{merge_id}/undo`.
- `src\yuzmemory\web\routes.py` & `templates\partials\inbox_*.html` — Inbox rendering
  and htmx approve/reject/undo handlers for tidy merge, archive, and unpin items.
- `src\yuzmemory\cli\commands.py` & `client.py` — `yuzmemory tidy run|preview|status`
  (strict HTTP client of `127.0.0.1:6699`).
- `src\yuzmemory\mcp\tools.py` — MCP tools `tidy_preview` and `tidy_run` (strict HTTP
  client of `127.0.0.1:6699`).
- `scripts\demo-s7.ps1` — S7 exit-proof script (written red in `S7.1`, turns green in
  `S7.5`).
- `tests\test_s7_detector.py`, `test_s7_operations_undo.py`, `test_s7_modes_inbox.py`,
  `test_s7_api_cli_ui.py`, `test_s7_e2e.py` — automated pytest suites.

## Review Focus (Top 5 S7 Failure Modes)

1. **Tidy touching a commander-locked skill or locked memory item (including pinned
   shared operator rules):** Even when a locked memory item looks stale or duplicates
   another note, or hot-tier fullness exceeds the pressure threshold, tidy must skip all
   commander-locked skills and locked memory items completely (never merge, archive,
   retire, or unpin). *(Owned by `S7.1`, verified end-to-end in `S7.5`)*
2. **Merge losing the absorbed record's version history, note links, or failing on
   undo:** Merging record B into record A must keep A's survivor record plus B's prior
   versions, source metadata, and note-shaped links in history; undoing the merge must
   restore both A and B to their pre-merge active states with zero lost versions or
   broken FTS5 entries. *(Owned by `S7.2`)*
3. **Cap-pressure unpin dropping history, unpinning the wrong item, or failing undo:**
   Under hot-tier pressure, tidy must unpin the stalest unlocked pinned item back to
   normal detail memory (never hard-deleting it, never touching active handoffs or
   locked items), lower hot-tier fullness, and allow clean undo that restores the pin.
   *(Owned by `S7.2`)*
4. **Re-running tidy in Manual mode flooding the Inbox with duplicate proposals:** Running
   `tidy` twice while the switch is on Manual must deduplicate already-pending merge,
   archive, or unpin proposals so the Inbox does not accumulate identical pending cards.
   *(Owned by `S7.3`)*
5. **Cross-project duplicate false positive:** Two similarly worded notes in different
   isolated projects must never be merged across project boundaries; duplicate detection
   runs strictly within the same project scope (or within shared scope). *(Owned by
   `S7.1`)*

## Checkpoints (S7.1 - S7.5)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S7.1` | Failing `demo-s7.ps1`, migration `0007_tidy_runs_and_merges.sql`, and lock-safe duplicate, stale & hot-pressure detectors | `S6.6` handoff (skills, Inbox, Auto/Manual switch, commander locks, hot fullness) | Failing `scripts\demo-s7.ps1`; `0007_tidy_runs_and_merges.sql` (untouched `0001`–`0006`); `store\tidy_repo.py`; `tidy\config.py` and `tidy\detector.py` detecting within-scope duplicates, stale items, and stale hot pins under cap pressure while strictly skipping commander-locked skills, locked memory items, and active handoffs | `S7.2`: migrated tidy schema and tested lock-safe candidate detectors | `powershell -NoProfile -File scripts\test.ps1 -Filter "s7_detector or s1_boundary"` passes (seeded within-scope duplicates found; cross-project notes never paired; stale item and cap-pressure hot item detected; locked skill & locked memory item skipped; 0 DB calls outside `store\`); `scripts\demo-s7.ps1` exits non-zero (expected red) |
| `S7.2` | History-preserving merge, stale archive, cap-pressure hot unpin, purge-registry hook, survivor-ID resolution, and unified undo | `S7.1` detectors + `S5.1` generic undo & `PurgeRegistry` + `S3.2` pin/unpin | `tidy\operations.py`: `merge_records` (keeps one canonical survivor + absorbed history/links, re-indexes FTS5) + `resolve_survivor_id` (merged-away IDs resolve to survivor for S8.5 citations) + `undo_merge` (integrated with S5's generic undo engine; refused cleanly if either record was hard-deleted); registers `record_merges` with S5.1's `PurgeRegistry`; `archive_stale_item` + `undo_archive`; `unpin_stale_hot_item` + `undo_unpin` (returns stale hot item to detail memory under cap pressure with history kept and reversible) | `S7.3`: tested lock-safe tidy operations with unified undo & purge-safe merge lineage | `powershell -NoProfile -File scripts\test.ps1 -Filter s7_operations_undo` passes (merge keeps 1 record + full history & undo restores both cleanly; hard-deleting a merged record purges `record_merges` and refuses `undo_merge`; merged-away ID resolves to survivor; stale archive & undo work; stale hot unpin lowers fullness, keeps history, & undo restores pin; locked items refused via `security\locks.py`) |
| `S7.3` | Auto/Manual tidy runner integrated with standalone `inbox\` router (timeline + undo in Auto; deduplicated proposals in Manual) | `S7.2` tidy operations + `S6.2` `inbox\router.py` | `tidy\runner.py`: in Auto, applies detected merges, archives, and unpins immediately with `actor='tidy'` and emits undoable timeline entries; in Manual, queues deduplicated `merge`/`archive`/`unpin` proposals in `inbox\router.py` where commander approval executes them cleanly with history and undo, and rejection leaves records untouched | `S7.4`: tested Auto/Manual tidy orchestrator integrated with Inbox | `powershell -NoProfile -File scripts\test.ps1 -Filter s7_modes_inbox` passes (Auto applies & undoes cleanly; Manual queues proposals without mutating live data; repeated Manual runs do not duplicate pending proposals; approving a Manual merge proposal applies it cleanly; rejecting leaves records untouched) |
| `S7.4` | REST tidy endpoints (`api\`), `yuzmemory tidy` CLI, MCP tools, and Inbox UI tidy cards (`web\`) | `S7.3` tidy runner + `S6.3`/`S6.4` API, CLI, MCP, and Inbox UI | `api\tidy_routes.py` (`/v1/tidy/run`, `/v1/tidy/preview`, `/v1/tidy/runs`, `/v1/tidy/merges/{id}/undo` delegating to S5's generic `POST /v1/undo/{undo_id}` engine); CLI `yuzmemory tidy run|preview|status`; MCP `tidy_preview` & `tidy_run`; Inbox UI rendering merge/archive/unpin proposals & Auto undo actions over htmx; boundary tests verified | `S7.5`: full S7 API, CLI, MCP, and Inbox UI doors strictly backed by `api\` | `powershell -NoProfile -File scripts\test.ps1 -Filter "s7_api_cli_ui or s2_boundary or s5_boundary"` passes (CLI & MCP trigger preview/run; Inbox UI approves Manual merge proposal and undoes Auto tidy action via unified undo over HTTP/htmx; 0 `store\` imports in `web\`/`cli\`/`mcp\`) |
| `S7.5` | Full S7 end-to-end exit proof and green `demo-s7.ps1` | `S7.4` tidy API, CLI, MCP, and Inbox UI | `tests\test_s7_e2e.py` and full `scripts\demo-s7.ps1` exercising all 8 locked S7 exit proofs (duplicate detection, merge + history + merge undo, stale archive + undo, stale hot-item unpin under cap pressure + history + undo, locked skill & locked memory item skipped, Manual merge proposal approve & apply, switch behavior in both modes); `MAP.md` synced | **S8 (Absorb and ship):** clean data and reusable lock-safe merge/archive semantics for the Obsidian vault import | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S7 suites green); `powershell -NoProfile -File scripts\demo-s7.ps1` exits 0 with all 8 S7 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S7.1 -> S7.2`:** `tidy.detector.scan_candidates(db_path, *, project_id: str | None = None) -> TidyPlan` (`duplicates: list[DuplicatePair]`, `stale_items: list[StaleCandidate]`, `hot_unpins: list[HotUnpinCandidate]`, `skipped_locked: list[str]`).
- **`S7.2 -> S7.3`:** `tidy.operations.merge_records(db_path, survivor_id, absorbed_id, *, actor="tidy", actor_role="agent", session_id=None) -> MergeResult`; `resolve_survivor_id(db_path, record_id) -> str`; `undo_merge(db_path, principal, merge_id) -> dict`; `archive_stale_item(db_path, record_id, *, actor="tidy", actor_role="agent") -> str` (returns `undo_id`); `retire_stale_skill(db_path, skill_id, *, actor="tidy", actor_role="agent") -> str` (returns `undo_id`); `unpin_stale_hot_item(db_path, record_id, *, actor="tidy", actor_role="agent") -> str` (returns `undo_id`, all lock-checked and history-preserving).
- **`S7.3 -> S7.4`:** `tidy.runner.run_tidy(db_path, principal, *, project_id: str | None = None, dry_run: bool = False) -> TidyRunSummary` (routes via S6 `inbox.router.get_mode()` to apply-with-undo in Auto or queue-proposal in Manual).
- **`S7.4 -> S7.5`:** REST endpoints `/v1/tidy/run`, `/v1/tidy/preview`, `/v1/tidy/runs`, `/v1/tidy/merges/{id}/undo`; CLI `yuzmemory tidy run|preview|status`; MCP `tidy_preview`/`tidy_run`; Inbox UI htmx approve/reject/undo controls for tidy items.
- **`S7.5 -> S8`:** Matches locked `01-skeleton.md` `S7 -> S8` handoff verbatim: duplicate detection, lock-respecting merge and archive with undo, hot-tier unpinning under cap pressure with undo, and clean data ready for S8's idempotent filtered vault import.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S7)

| Locked S7 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Seeded duplicates are found | `S7.1`, `S7.5` |
| A merge keeps one record plus history | `S7.2`, `S7.5` |
| A stale item is archived and undone | `S7.1`, `S7.2`, `S7.5` |
| A stale hot item is unpinned under cap pressure with history kept and undone | `S7.1`, `S7.2`, `S7.5` |
| A commander-locked skill and a commander-locked memory item are both skipped by tidy | `S7.1`, `S7.2`, `S7.5` |
| A merge is undone with history intact | `S7.2`, `S7.4`, `S7.5` |
| In Manual a merge proposal is approved and applied | `S7.3`, `S7.4`, `S7.5` |
| The switch behaves in both modes (Auto applies with undo; Manual proposes) | `S7.3`, `S7.4`, `S7.5` |
