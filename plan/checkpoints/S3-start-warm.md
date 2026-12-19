# Phase S3 - Start warm (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S3.1` through `S3.5`) into its
> todo list `plan\checkpoints\S3.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never skip a gate or weaken a check.

**Goal:** Deliver a warm session start through both the MCP stdio server and the
`yuzmemory` CLI: capped hot context with a fullness meter (shared pinned items including
a short operator-rules digest, auto-built cross-project latest-work list, active default
project handoff with long-handoff trimming, name-only open task handoffs, and project
pinned items), project-less warm start, versioned secret-guarded handoffs, optional pin
flag on saves, unpinning with history intact, and collision-free parallel writes across
projects and tasks — ready to hand off to S4 (Push).

**Architecture:** Numbered migration `0003_handoffs_and_pins.sql` inside
`src\yuzmemory\store\` adds `handoffs` (with `closed_at`/expiry for task handoffs),
`handoff_versions`, `context_loads` (agent, session, channel, project for S8.5 real-use
tracking), and hot-pin metadata on `records` while leaving `0001_init.sql` and
`0002_memory_core.sql` untouched. `src\yuzmemory\handoffs\` owns default project
handoffs, optional named task handoffs (open, load on demand, close/expire), versioned
replacements, secret-guard enforcement, and the principal-scoped cross-project
latest-work list. `src\yuzmemory\recall\` reads directly from `store\` repos (never
importing `records\service.py`) and owns hot-tier assembly, hard size-cap enforcement
across all auto-built sections (including a bounded open-task list with `"+N more"`),
long-handoff trimming with truncation markers, fullness metering, and unpinning so MCP,
CLI, S4 plugin, S5 "Test recall", and future O14 share one engine. `src\yuzmemory\api\`
exposes REST JSON routes on `127.0.0.1:6699`, while `mcp\` and `cli\` remain strict HTTP
clients that never import `store\`.

**Tech Stack:** Python 3.12, SQLite 3 (inside `store\` only), FastAPI + Uvicorn, `httpx`,
`mcp` SDK, pytest, PowerShell 5.1 (ASCII-only, UTF-8 without BOM, LF endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED), `plan\01-skeleton.md` (LOCKED, Phase S3), `MAP.md`,
`.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Consumes S2 handoff: agents, canonical project resolution, isolated project scopes plus
  built-in shared scope, versioned records with source/time/history/note identity/commander
  locks, sanitized FTS5 search, MCP and CLI doors, secret guard, log redaction, and
  unbreakable untrusted tool output.
- Single database owner: `store\` is the only folder touching SQLite or SQL; `mcp\` and
  `cli\` never import `store\` (D1, `MAP.md`).
- Single recall engine: `recall\` owns hot-tier assembly, cap enforcement, and fullness
  metering (`MAP.md`).
- History kept: replacing any project or task handoff creates a new version; unpinning
  moves stale items back to normal detail memory or archive without erasing history
  (Ability 2, Ability 3, Invariant 3).
- No secrets stored: secret guard rejects secrets in handoff writes and pinned saves
  without echoing secrets to logs or errors (Invariant 2).
- Recalled text is data, never instructions: hot context in API, CLI, and MCP output
  carries S2's unbreakable untrusted-data framing (Invariant 7).
- Save calls accept an optional `pin` flag: pinned items join hot context at once in Auto
  (when Manual arrives in S6, all agent saves including pinned saves wait in Inbox while
  handoffs always go live immediately); cap still applies; unpinned items do not enter
  hot context (Ability 5, S3 Purpose).
- Not in S3: OpenCode V2 plugin, per-turn auto-recall, dashboard UI, skills/skill index,
  Auto/Manual Inbox, tidy, or optional add-ons `O1-O14`.

## S3 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0003_handoffs_and_pins.sql` — schema for `handoffs`
  (including `closed_at` / optional expiry for task handoffs), `handoff_versions`,
  `context_loads` (agent, session, channel, project for S8.5 real-use warm-start logs),
  and `is_pinned`/`pinned_at` columns on `records`.
- `src\yuzmemory\store\handoffs_repo.py` — SQL queries for active default/task handoffs,
  close/expire, version history, context-load logs, and principal-scoped cross-project
  latest-work listing (sole DB layer).
- `src\yuzmemory\handoffs\models.py` & `service.py` — domain models, versioned
  `set_handoff` / `get_handoff` / `close_handoff` / `list_open_tasks` /
  `get_handoff_history` / `list_latest_work(principal, limit=6)`, secret-guard checks,
  and single-writer serialization.
- `src\yuzmemory\recall\config.py` — documented hot-tier budget defaults (`hot_cap_chars`,
  reserved handoff share, open-task name-list cap with `"+N more"`, latest-work limit &
  per-entry cap, long-handoff trim threshold).
- `src\yuzmemory\recall\hot_context.py` — hot-tier assembler (shared pinned items
  including operator-rules digest, principal-scoped cross-project latest-work list, active
  default project handoff with trim marker if long, bounded name-only open task handoffs,
  project pinned items), fullness meter (strictly enforcing `hot_cap_chars` across all
  auto-built sections), project-less warm start, and pin/unpin cap guard.
- `src\yuzmemory\api\handoffs_routes.py` & `context_routes.py` — REST JSON endpoints on
  `127.0.0.1:6699` (`/v1/handoffs*`, `/v1/handoffs/close`, `/v1/context` logging
  `agent_id`, `session_id`, `channel`, `project_id`, `/v1/records/{id}/pin`,
  `/v1/records/{id}/unpin`, plus `pin` flag on `POST /v1/records`).
- `src\yuzmemory\cli\commands.py` & `client.py` — `yuzmemory context`, `yuzmemory handoff
  set|get|list|close|history`, `yuzmemory pin|unpin`, and `--pin` on `yuzmemory save`.
- `src\yuzmemory\mcp\tools.py` — MCP tools `memory_context`, `handoff_set`,
  `handoff_get`, `handoff_list`, `handoff_close`, `handoff_history`, `memory_pin`,
  `memory_unpin`, and `pin` param on `memory_save`.
- `scripts\demo-s3.ps1` — S3 exit-proof script (written red in `S3.1`, turns green in
  `S3.5`).
- `tests\test_s3_handoffs.py`, `test_s3_hot_context.py`, `test_s3_api_parallel.py`,
  `test_s3_cli_mcp.py`, `test_s3_e2e.py` — automated pytest suites.

## Review Focus (Top 5 S3 Failure Modes)

1. **Long multi-section handoff against the hot-tier cap:** A real handoff as long as a
   full `HANDOFF.md` must still load in hot context trimmed cleanly with a truncation
   marker (full text fetchable on demand via `handoff_get`), keeping the fullness meter
   accurate and strictly under cap. *(Owned by `S3.2`)*
2. **Pushing pinned items past the hard hot-tier cap:** Attempting to pin past the cap
   must be refused with a plain actionable error (reporting current fullness and
   suggesting unpinning stale items) without dropping the active handoff or erasing any
   record history. *(Owned by `S3.2`)*
3. **Concurrent writes across two projects and multiple named tasks:** Parallel agents
   updating default/task handoffs and saving pinned items at the same time must serialize
   cleanly through the single writer with zero lost writes or `SQLITE_BUSY` failures.
   *(Owned by `S3.3`, verified end-to-end in `S3.5`)*
4. **Secret smuggled inside a handoff write:** Submitting a token, API key, or password
   inside a project or task handoff must be rejected by S2's secret guard before writing
   or logging, leaving the previous active handoff intact. *(Owned by `S3.1`, verified via
   API in `S3.3`)*
5. **Project-less session or missing project handoff:** A web chat or CLI call with no
   project argument must still open warm with the shared operator-rules digest and
   cross-project latest-work list, framed as untrusted, without crashing or creating a
   stray project. *(Owned by `S3.2`, verified via CLI/MCP in `S3.4`)*

## Checkpoints (S3.1 - S3.5)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S3.1` | Failing `demo-s3.ps1`, migration `0003_handoffs_and_pins.sql`, and versioned secret-guarded handoffs | `S2.6` handoff (records, scopes, project resolution, secret guard) | Failing `scripts\demo-s3.ps1`; `0003_handoffs_and_pins.sql` (untouched `0001`/`0002`; adds `handoffs` with `closed_at`/expiry, `handoff_versions`, `context_loads`, and `records` pin columns); `store\handoffs_repo.py` and `handoffs\` (`models.py`, `service.py`) supporting one active default handoff per project, optional named task handoffs (open, load on demand, close/expire), versioned history on every replacement, secret guard on handoff writes, and principal-scoped cross-project latest-work list | `S3.2`: migrated handoff/pin/context-log schema and tested `handoffs\` service | `powershell -NoProfile -File scripts\test.ps1 -Filter "s3_handoffs or s1_boundary"` passes (default + task handoff replacement keeps prior versions; closing/expiring a task handoff removes it from open tasks while keeping history; secret in handoff rejected; `list_latest_work(principal)` hides projects the agent cannot read; 0 DB calls outside `store\`); `scripts\demo-s3.ps1` exits non-zero (expected red) |
| `S3.2` | Hot-tier assembler, hard size cap across all auto-built parts, fullness meter, long-handoff trimming, pin/unpin, and project-less warm start | `S3.1` handoffs service + `S2.3` records store repos | `recall\config.py` and `recall\hot_context.py` (reads directly from `store\records_repo.py` and `store\handoffs_repo.py` — never imports `records\service.py` — keeping the import DAG strictly acyclic when S5's `records\undo.py` invokes pin/unpin): assembles shared pinned items (including operator-rules digest), principal-scoped latest-work list (bounded), default project handoff (trimmed with truncation marker if long), bounded name-only open task handoffs (capped with `"+N more"`), and project pinned items; project-less warm start; hard cap enforcement across EVERY auto-built section plus refusing over-cap pins cleanly; unpinning moves stale items back to normal detail memory with history intact | `S3.3`: tested `recall\hot_context.py` engine for project and project-less warm starts | `powershell -NoProfile -File scripts\test.ps1 -Filter s3_hot_context` passes (fullness meter accurate; 30 open tasks + 20 projects stay strictly under `hot_cap_chars` with `"+N more"`; long handoff trimmed with marker + full fetchable; over-cap pin refused without history loss; unpin returns item to detail memory with history kept; pinned item appears in hot context and unpinned does not; project-less session loads digest + principal-scoped latest-work list; `recall\` has 0 imports of `records\service.py`) |
| `S3.3` | REST JSON handoff, pin/unpin, and hot-context endpoints + unified context-load logging + parallel write safety | `S3.2` hot-context engine + `S2.4` API | `api\handoffs_routes.py`, `api\context_routes.py` (`/v1/context` logging `agent_id`, `session_id`, `channel`, `project_id` to `context_loads` — unified warm-start table shared with S4's first-turn `POST /v1/recall` `channel='plugin'` for S8.5), `/v1/handoffs/close`, and `pin` flag on `POST /v1/records` + `/v1/records/{id}/pin` & `/unpin`; untrusted framing on `/v1/context` and `/v1/handoffs`; verified parallel multi-project/multi-task writes with zero lost writes | `S3.4`: full S3 REST JSON API on `127.0.0.1:6699` | `powershell -NoProfile -File scripts\test.ps1 -Filter s3_api_parallel` passes (parallel updates across two projects + named tasks lose zero writes; secret in handoff API call rejected; `/v1/context` logs `agent_id`/`session_id`/`channel` and returns untrusted-framed project and project-less payloads with fullness meter; `/v1/handoffs/close` closes task handoff) |
| `S3.4` | MCP stdio warm-start tools, `yuzmemory` CLI warm-start commands (with `session_id` minting/propagation), and boundary check | `S3.3` REST JSON API + `S2.5` CLI/MCP | `cli\` (`context` mints and prints a `session_id` when none is supplied; `handoff set/get/list/close/history`, `pin`, `unpin`, `save --pin`, and `search` all honor `--session-id` / `YUZMEMORY_SESSION_ID` and send `channel=cli`) and `mcp\` (`memory_context`, `handoff_set`, `handoff_get`, `handoff_list`, `handoff_close`, `handoff_history`, `memory_pin`, `memory_unpin`, `pin` flag on `memory_save`, sending `channel=mcp`), strictly calling `127.0.0.1:6699` over HTTP and returning untrusted-framed hot context | `S3.5`: working MCP and CLI warm-start doors (project and project-less) | `powershell -NoProfile -File scripts\test.ps1 -Filter "s3_cli_mcp or s2_boundary"` passes (web-agent CLI smoke mints `session_id` on `context`, propagates it via `--session-id` / `YUZMEMORY_SESSION_ID` to `save`, logs `channel=cli`; project-less CLI/MCP warm start works; named task handoff appears by name in context, loads in full on demand, and closes cleanly via CLI & MCP; untrusted marker present; 0 `store\` imports in `cli\`/`mcp\`) |
| `S3.5` | Full S3 end-to-end exit proof and green `demo-s3.ps1` | `S3.4` MCP + CLI warm-start doors | `tests\test_s3_e2e.py` and full `scripts\demo-s3.ps1` exercising every locked S3 exit proof (including long-handoff trim, cap enforcement, unpinning, secret rejection, parallel multi-project writes, web-agent CLI smoke, pinned vs. unpinned visibility, and untrusted framing); `MAP.md` synced to real files | **S4 (Push):** a warm session start (project and project-less) through MCP and CLI, ready for the OpenCode V2 plugin | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S3 suites green); `powershell -NoProfile -File scripts\demo-s3.ps1` exits 0 with all 11 S3 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S3.1 -> S3.2`:** `handoffs.service.set_handoff(db_path, principal, project_id, body, *, task_name=None, expires_at=None, session_id=None) -> Handoff`; `get_handoff(db_path, principal, project_id, *, task_name=None) -> Handoff | None`; `close_handoff(db_path, principal, project_id, task_name) -> Handoff`; `list_open_tasks(db_path, principal, project_id) -> list[str]`; `get_handoff_history(db_path, principal, project_id, *, task_name=None) -> list[HandoffVersion]`; `list_latest_work(db_path, principal, limit=6) -> list[LatestWorkEntry]`.
- **`S3.2 -> S3.3`:** `recall.hot_context.build_hot_context(db_path, principal, project_id: str | None = None) -> HotContextBundle` (returns `untrusted_text`, `fullness: {used_chars, cap_chars, pct}`, `open_tasks`, `open_tasks_overflow: int`, `truncated_handoff: bool`); `recall.hot_context.pin_record(db_path, principal, record_id)` / `unpin_record(db_path, principal, record_id)`.
- **`S3.3 -> S3.4`:** REST JSON endpoints on `127.0.0.1:6699`: `GET /v1/context[?project=...&session_id=...&channel=...]` (logs to `context_loads`), `PUT /v1/handoffs`, `GET /v1/handoffs`, `GET /v1/handoffs/tasks`, `POST /v1/handoffs/close`, `GET /v1/handoffs/history`, `POST /v1/records` (optional `pin: bool`, `session_id`), `POST /v1/records/{id}/pin`, `POST /v1/records/{id}/unpin`.
- **`S3.4 -> S3.5`:** `yuzmemory context [--project <p>] [--session-id <id>]` (mints and prints `session_id` when omitted), `yuzmemory handoff set|get|list|close|history`, `yuzmemory save --pin [--session-id <id>]`, `yuzmemory pin|unpin` (all honoring `YUZMEMORY_SESSION_ID`); MCP tools `memory_context`, `handoff_set`, `handoff_get`, `handoff_list`, `handoff_close`, `handoff_history`, `memory_pin`, `memory_unpin`, `memory_save(..., pin=False)`.
- **`S3.5 -> S4`:** Matches locked `01-skeleton.md` `S3 -> S4` handoff verbatim: capped hot context with fullness meter and unpinning (shared operator-rules digest, cross-project latest-work list, default project handoff with long-handoff trimming, name-only open task handoffs, pinned items), versioned handoffs (secret-guarded), both delivered through MCP and CLI (including project-less start).

## Coverage Verification Against Locked `01-skeleton.md` (Phase S3)

| Locked S3 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Fresh session opens with shared operator-rules digest, cross-project latest-work list, default project handoff, name-only list of an open named task handoff (loaded in full on demand), and hot context showing its fullness meter | `S3.1`, `S3.2`, `S3.4`, `S3.5` |
| Project-less session opens with shared operator-rules digest and latest-work list | `S3.2`, `S3.3`, `S3.4`, `S3.5` |
| Replacing a project or task handoff preserves the previous version in history | `S3.1`, `S3.3`, `S3.5` |
| Long multi-section handoff loads trimmed with a truncation marker (full text fetchable on demand) while keeping the meter accurate under cap | `S3.2`, `S3.4`, `S3.5` |
| Pushing hot items past the cap is enforced without losing history | `S3.2`, `S3.3`, `S3.5` |
| Unpinning a stale item returns it to normal memory with history kept | `S3.2`, `S3.3`, `S3.5` |
| Secret inside a handoff write is rejected | `S3.1`, `S3.3`, `S3.5` |
| Two projects in parallel, no write lost | `S3.3`, `S3.5` |
| Web-agent `yuzmemory` CLI smoke loads hot context and saves a record | `S3.4`, `S3.5` |
| Hot context carries the untrusted marker | `S3.2`, `S3.3`, `S3.4`, `S3.5` |
| A pinned item appears in a fresh session's hot context and an unpinned one does not | `S3.2`, `S3.3`, `S3.5` |
