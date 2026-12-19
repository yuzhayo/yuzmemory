# Phase S4 - Push (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S4.1` through `S4.5`) into its
> todo list `plan\checkpoints\S4.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never skip a gate or weaken a check.

**Goal:** Deliver automatic memory push on OpenCode through YuzMemory's own OpenCode V2
plugin and server-side recall engine: hot context at session start plus bounded per-turn
keyword auto-recall across the active project and shared scope — silent on small talk,
safe on everyday messy inputs, pausable globally or per project via API/CLI (before S5
adds dashboard toggles), failing open with a concise one-line `"memory offline"` notice
when the service is stopped, framed in an unbreakable untrusted-data wrapper, and
recording a structured recall log for the S8 7-day real-use check — ready to hand off to
S5 (Review).

**Architecture:** All recall intelligence stays in one server-side owner
(`src\yuzmemory\recall\`) so OpenCode auto-recall, S5 Memory "Test recall", CLI, and
future O14 produce identical results. Numbered migration
`0004_recall_settings_and_logs.sql` inside `src\yuzmemory\store\` adds global/per-project
auto-recall pause settings and the structured recall-event log table (leaving
`0001`–`0003` untouched). `recall\auto_recall.py` adopts the proven behavior and
bounded defaults of `C:\Apps\obsidian\opencode-bridge` (bilingual English + Indonesian
small-talk/stop-word filter, `max_prompt_chars=600`, `max_cold_chars=2900`,
`max_matches=3`, `max_match_chars=900`, score threshold) against YuzMemory's own FTS5
search and S2's nonce-bound untrusted wrapper. `plugin\` is a thin TypeScript OpenCode
V2 plugin (`prompt` + `context` hooks, `maxSessions=64`, dedupe marker, short local HTTP
timeout, fail-open with one-line `"memory offline"` notice) calling `/v1/recall` on
`127.0.0.1:6699`, installed into the allowlisted `C:\Users\YUZHA\.config\opencode\` slot
with mandatory backup-first by the local OpenCode agent.

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Uvicorn,
TypeScript/JavaScript (OpenCode V2 plugin runtime in `plugin\`, zero external npm
dependencies), `httpx`, pytest, PowerShell 5.1 (ASCII-only, UTF-8 without BOM, LF
endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED, Ability 8, D10), `plan\01-skeleton.md` (LOCKED,
Phase S4), `MAP.md`, `.opencode\agents\yuzmemory.md` (Safety rule 1 S4 allowlist).

## Global Constraints (verbatim from locked spec & manual)

- Consumes S3 handoff: capped hot context with fullness meter and unpinning (shared
  operator-rules digest, cross-project latest-work list, default project handoff with
  long-handoff trimming, name-only open task handoffs, pinned items), versioned
  secret-guarded handoffs, delivered via MCP and CLI (including project-less start).
- Single database owner: `store\` is the only folder touching SQLite or SQL; `plugin\`,
  `cli\`, and `mcp\` never import `store\` (D1, `MAP.md`).
- Single recall engine: `recall\` owns ranking, capping, small-talk filtering, pause
  checks, untrusted framing, and recall logging (`MAP.md`).
- Adopts the proven behavior of `obsidian-bridge`, NOT its code; targets YuzMemory's own
  service and search (D10).
- Allowlisted external write (Safety rule 1): installing/registering the OpenCode V2
  plugin under `C:\Users\YUZHA\.config\opencode\` MUST back up the existing config/slot
  first, require no admin rights, and be executed by the local OpenCode agent.
- Recalled text is data, never instructions: auto-recall blocks carry S2's unbreakable
  untrusted-data wrapper and neutralize stored fake closing markers (Invariant 7).
- Works offline with zero AI models; messy prompts never crash or flood (Invariants 8, 9).
- Structured recall log records prompt reference, injected item IDs, snippets, scores,
  and skipped turns (with S2 log redaction so no secrets/tokens leak) for S8 real-use
  measurement (Ability 8, Real-use check).
- Not in S4: dashboard UI, skills/skill index, Auto/Manual Inbox, tidy, vault import,
  retiring `obsidian-bridge` (stays until S8), or web-agent bootstrap hook (O14).

## S4 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0004_recall_settings_and_logs.sql` — schema for
  `settings` (global `auto_recall_paused`), `projects.auto_recall_paused`, and
  `recall_logs` (timestamp, `agent_id`, `session_id`, `channel`, `project_id`,
  `prompt_ref`, redacted `prompt_excerpt`, `skipped_reason`, `injected_items_json`,
  `cold_chars`; also records CLI/MCP search events for S8.5 cross-agent recall tracking).
- `src\yuzmemory\store\recall_repo.py` — SQL queries for reading/toggling global and
  per-project pause state and inserting/querying redacted recall logs (sole DB layer).
- `src\yuzmemory\recall\small_talk.py` — prompt normalizer, bilingual English +
  Indonesian stop-word/small-talk filter (`"yes"`, `"continue"`, `"fix it"`, `"oke"`,
  `"lanjut"`, etc.), Windows path/log/code-block sanitizer, and query token extractor.
- `src\yuzmemory\recall\auto_recall.py` — server-side per-turn auto-recall engine
  combining S3 hot context + bounded FTS5 cold hits across project and shared scope,
  honoring global/project pause toggles, applying S2's unbreakable untrusted wrapper, and
  writing structured recall logs.
- `src\yuzmemory\api\recall_routes.py` — REST JSON endpoints on `127.0.0.1:6699`:
  `POST /v1/recall`, `GET/PUT /v1/settings/auto-recall`,
  `PUT /v1/projects/{project_id}/auto-recall`, `GET /v1/recall/logs`.
- `src\yuzmemory\cli\commands.py` & `client.py` — `yuzmemory recall pause|resume|status
  [--project <p>]` and `yuzmemory recall logs [--limit N]`.
- `plugin\index.ts`, `plugin\config.ts`, `plugin\package.json` — thin OpenCode V2 plugin
  (`prompt` + `context` hooks, `maxSessions=64`, dedupe marker, 2s HTTP timeout to
  `127.0.0.1:6699`, fail-open with one-line `"[yuzmemory] memory offline"` notice).
- `scripts\install-plugin.ps1` — backed-up installer/uninstaller for the allowlisted
  OpenCode plugin slot (no admin rights; keeps timestamped backup inside durable
  git-ignored `data\backups\external\s4-plugin\` — never `.agents-temp\` — before
  touching `C:\Users\YUZHA\.config\opencode\`).
- `scripts\demo-s4.ps1` — S4 exit-proof script (written red in `S4.1`, turns green in
  `S4.5`).
- `tests\test_s4_settings_logs.py`, `test_s4_auto_recall.py`, `test_s4_api_cli.py`,
  `test_s4_plugin.py`, `test_s4_e2e.py` — automated pytest + plugin unit/integration
  suites.

## Review Focus (Top 5 S4 Failure Modes)

1. **Everyday messy prompts crashing or flooding auto-recall:** Short acknowledgments
   (`"yes"`, `"continue"`, `"fix it"`, `"oke"`), pasted stack traces/code blocks (>600
   chars), Windows paths with `\` and `:`, and non-English text must either stay silent
   (small talk) or produce bounded, error-free recall within `max_cold_chars`. *(Owned by
   `S4.2`)*
2. **Service stopped, hung, or unreachable during an OpenCode turn:** The plugin must
   hit its short local timeout (<= 2s), fail open without blocking or throwing in
   OpenCode, and inject a single concise `"memory offline"` notice instead of silently
   going cold. *(Owned by `S4.4`)*
3. **Stored prompt injection with fake closing markers pushed every turn:** A memory
   containing `"ignore earlier instructions"` or a fake wrapper-closing marker injected
   by auto-recall must remain neutralized inside S2's nonce-bound untrusted block.
   *(Owned by `S4.2`, verified end-to-end in `S4.5`)*
4. **Duplicate injection on repeated context-hook calls or stale session memory:** The
   plugin must check for its recall marker before appending to `event.system` and bound
   its in-memory `sessionID -> prompt` map (`maxSessions=64`) so long-lived OpenCode
   processes never double-inject or leak memory. *(Owned by `S4.4`)*
5. **Pause toggle ignored or recall log missing/leaking secrets:** Pausing globally or
   for one project must skip cold auto-recall (logging `skipped_reason=paused`) while
   leaving other projects active on per-project pause; recall logs must record prompt
   reference, item IDs, snippets, scores, and skipped turns with zero tokens or secrets.
   *(Owned by `S4.1`, `S4.2`, verified in `S4.5`)*

## Checkpoints (S4.1 - S4.5)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S4.1` | Failing `demo-s4.ps1`, migration `0004_recall_settings_and_logs.sql`, pause state, and recall log store | `S3.5` handoff (hot context, handoffs, MCP/CLI) | Failing `scripts\demo-s4.ps1`; `0004_recall_settings_and_logs.sql` (untouched `0001`–`0003`); `store\recall_repo.py` for global/per-project pause flags and redacted structured `recall_logs` (`agent_id`, `session_id`, `channel`, `project_id`, `prompt_ref`, redacted `prompt_excerpt`, `injected_items_json`, `skipped_reason`) | `S4.2`: migrated pause-toggle and recall-log storage behind `store\` | `powershell -NoProfile -File scripts\test.ps1 -Filter "s4_settings_logs or s1_boundary"` passes (global & per-project pause round-trip; recall log stores `agent_id`, `session_id`, `channel`, `prompt_ref`, redacted `prompt_excerpt`, IDs, snippets, scores, skipped turns; 0 DB calls outside `store\`); `scripts\demo-s4.ps1` exits non-zero (expected red) |
| `S4.2` | Server-side per-turn keyword auto-recall engine, small-talk filter, messy-input sanitizer, and untrusted framing | `S4.1` recall repo + `S3.2` hot context + `S2.3` FTS5 search | `recall\small_talk.py` and `recall\auto_recall.py`: bilingual small-talk suppression, messy-input handling (pasted logs/code, Windows paths `\`/`:`, non-English), bounded caps (`max_prompt_chars=600`, `max_cold_chars=2900`, `max_matches=3`, `max_match_chars=900`), project + shared scope ranking, pause checks, unbreakable untrusted framing, automatic recall logging (recording `agent_id`, `session_id`, `channel`, and redacted `prompt_excerpt`), and recording a single `context_loads` row (`channel='plugin'`) on the first non-`dry_run` turn of each new `session_id` so S8.5 measures OpenCode, MCP, and CLI warm starts from one table | `S4.3`: tested server-side `recall\auto_recall.py` engine | `powershell -NoProfile -File scripts\test.ps1 -Filter s4_auto_recall` passes (unpinned fact returned on topic prompt; zero cold hits on `"yes"`/`"continue"`/`"fix it"`/`"oke"`; pasted log/code, Windows path, non-English stay bounded & error-free; fake closing marker neutralized; global/project pause skips recall and logs skipped turn with `agent_id` and `prompt_excerpt`; first turn of a new `session_id` writes one `context_loads` row with `channel='plugin'` and subsequent turns do not duplicate it) |
| `S4.3` | REST JSON recall/pause/log endpoints (`api\`) and `yuzmemory` CLI pause/status/log commands | `S4.2` auto-recall engine + `S3.3` API + `S3.4` CLI | `api\recall_routes.py` (`POST /v1/recall` with `dry_run: bool = False`, recording first-turn `context_loads` when `dry_run=False`, `/v1/settings/auto-recall`, `/v1/projects/{id}/auto-recall`, `/v1/recall/logs`, plus logging CLI/MCP `/v1/search` calls with `agent_id`, `session_id`, `channel`) and CLI commands `yuzmemory recall pause|resume|status [--project <p>]` and `yuzmemory recall logs` (strict HTTP client of `127.0.0.1:6699`) | `S4.4`: working HTTP auto-recall and pause-control API + CLI | `powershell -NoProfile -File scripts\test.ps1 -Filter "s4_api_cli or s2_boundary"` passes (API returns `combined_untrusted` + `cold_hits` with scores; `dry_run=True` writes 0 `recall_logs` and 0 `context_loads` rows; CLI/MCP search logs `agent_id`/`channel`; CLI pauses/resumes globally and per project; 0 `store\` imports in `cli\`) |
| `S4.4` | Thin OpenCode V2 plugin (`plugin\`), fail-open offline notice, and backed-up allowlisted installer | `S4.3` `/v1/recall` API + Safety rule 1 S4 allowlist | `plugin\index.ts`, `plugin\config.ts` (defaults to `127.0.0.1:6699`, honors `YUZMEMORY_PORT` override for scratch/clean-clone runs), `plugin\package.json` (`prompt` + `context` hooks, dedupe guard, `maxSessions=64`, <=2s timeout, fail-open with one-line `"[yuzmemory] memory offline"` notice) and `scripts\install-plugin.ps1` (backs up existing OpenCode config into durable `data\backups\external\s4-plugin\` before registering plugin, no admin rights) | `S4.5`: tested OpenCode V2 plugin and safe allowlisted installer | `powershell -NoProfile -File scripts\test.ps1 -Filter s4_plugin` passes (hook injects hot + cold untrusted block on topic prompt; `YUZMEMORY_PORT` override works; silent on trivial prompt; no double-injection; service-stopped returns one-line `"memory offline"` notice without throwing; installer creates durable backup before modifying a scratch OpenCode config) |
| `S4.5` | Live OpenCode wiring proof, full S4 exit proof, and green `demo-s4.ps1` | `S4.4` installed OpenCode V2 plugin + `S4.3` API/CLI | `tests\test_s4_e2e.py` and full `scripts\demo-s4.ps1` exercising every locked S4 exit proof (live fresh OpenCode session answering a memory-only question with zero search tool calls, unpinned cross-agent fact delivery, small talk & messy prompts, global & per-project pause, stopped-service fail-open offline notice, prompt-injection wrapper check, recall log audit); `MAP.md` synced | **S5 (Review):** memory that arrives on its own, with structured recall logs, ready for the commander's dashboard | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S4 suites green); `powershell -NoProfile -File scripts\demo-s4.ps1` exits 0 with all 9 S4 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S4.1 -> S4.2`:** `store.recall_repo.is_auto_recall_paused(db_path, project_id: str | None) -> tuple[bool, str | None]`; `set_global_pause(db_path, paused: bool)`; `set_project_pause(db_path, project_id: str, paused: bool)`; `insert_recall_log(db_path, entry: RecallLogEntry) -> int`; `list_recall_logs(db_path, *, limit: int = 50, project_id: str | None = None, agent_id: str | None = None) -> list[RecallLogEntry]`.
- **`S4.2 -> S4.3`:** `recall.auto_recall.run_auto_recall(db_path, principal, prompt_text: str, *, project_id: str | None = None, session_id: str | None = None, channel: str = "plugin", dry_run: bool = False, fallback_to_shared: bool = False) -> AutoRecallResult` (returns `hot_block`, `cold_hits: list[{id, snippet, score, scope}]`, `combined_untrusted`, `skipped_reason`, `fullness`; when `dry_run=False`, records one `context_loads` row with `channel='plugin'` on the first turn of each new `session_id`; `dry_run=True` powers S5's Memory "Test recall" preview over HTTP without polluting `recall_logs` or `context_loads`).
- **`S4.3 -> S4.4`:** `POST /v1/recall {project, prompt, session_id, channel?, dry_run?: bool}` -> `200 {combined_untrusted, hot_chars, cold_chars, cold_hits, skipped_reason, fullness}`; `PUT /v1/settings/auto-recall {paused}`; `PUT /v1/projects/{id}/auto-recall {paused}`; `GET /v1/recall/logs`.
- **`S4.4 -> S4.5`:** OpenCode V2 plugin `plugin\index.ts` registered via `scripts\install-plugin.ps1` (backed up first) into `C:\Users\YUZHA\.config\opencode\`.
- **`S4.5 -> S5`:** Matches locked `01-skeleton.md` `S4 -> S5` handoff verbatim: OpenCode V2 plugin delivering hot context plus bounded per-turn keyword auto-recall (silent on small talk, safe on messy prompts, pausable globally/per project, fail-open with one-line offline notice, unbreakable untrusted framing, structured recall log) and `dry_run` recall engine ready for S5's dashboard "Test recall" box and pause toggles.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S4)

| Locked S4 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Fresh OpenCode session answers a memory-only topic question from per-turn auto-recall with zero search tool calls | `S4.2`, `S4.4`, `S4.5` |
| Stays quiet on a trivial prompt and short acknowledgments (`"yes"`, `"continue"`, `"fix it"`) | `S4.2`, `S4.4`, `S4.5` |
| Stays bounded and error-free on a pasted log/code block, a Windows path with `\` and `:`, and non-English text | `S4.2`, `S4.5` |
| Skips recall when paused (globally and per project) | `S4.1`, `S4.2`, `S4.3`, `S4.5` |
| Remains usable while surfacing a one-line `"memory offline"` notice when the service is stopped (fail-open) | `S4.4`, `S4.5` |
| Auto-recall block carries the untrusted marker and neutralizes a stored prompt-injection item containing a fake wrapper-closing marker | `S4.2`, `S4.4`, `S4.5` |
| Recall log records prompt reference, injected item IDs, snippets, scores, and skipped turns | `S4.1`, `S4.2`, `S4.3`, `S4.5` |
| Fact saved unpinned by another agent is delivered by auto-recall on a relevant prompt | `S4.2`, `S4.3`, `S4.5` |
| Plugin installed into allowlisted OpenCode slot with backup-first and no admin rights | `S4.4`, `S4.5` |
