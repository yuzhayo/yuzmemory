# Phase S5 - Review (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S5.1` through `S5.6`) into its
> todo list `plan\checkpoints\S5.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; invoke `frontend-design` (`01-law/22-skills.md`) when
> implementing the dashboard templates and styles; never skip a gate or weaken a check.

**Goal:** Deliver the commander's server-rendered web dashboard on `127.0.0.1:6699`: a
chronological plain-language activity timeline, Memory browse/search/scope-filter with
source/history, lock/unlock, undoable edits/archives/unpins, secret-guarded dashboard
edits, confirmed permanent owner hard-delete, and a "Test recall" preview box; Agents
and Projects management (create agent with token shown once, project & shared-scope
write permissions, per-project auto-recall toggle, revoke); and Health & Backup (status,
counts, hot-tier fullness, last backup, "Backup now", global auto-recall pause toggle)
— ready to hand off to S6 (Learn).

**Architecture:** Numbered migration `0005_timeline_and_undo.sql` inside
`src\yuzmemory\store\` adds the chronological `timeline_events` table and undoable
action tracking (`undo_actions`), leaving `0001`–`0004` untouched. `src\yuzmemory\records\`
adds the shared `emit_timeline_event` contract (with S2–S4 backfill), the generic undo
engine for edits/archives/unpins (calling `recall\hot_context.py` cleanly with zero
circular imports), and confirmed permanent owner hard-delete via `store\purge_registry.py`
(`PurgeRegistry`, seeded in S5.1 with 7 tables: `records`, `record_versions`,
`record_links`, `records_fts`, `timeline_events` body text, `undo_actions`, and
`recall_logs` snippets; joined by S6.1 and S7.2). `src\yuzmemory\web\` renders
server-side Jinja2 + vendored local `htmx` (zero Node build, zero runtime CDN calls)
strictly as an HTTP client of `src\yuzmemory\api\` on `127.0.0.1:6699` — `web\` never
imports `store\` or touches SQLite directly. "Test recall" calls S4's `POST /v1/recall`
with `dry_run=True` over HTTP so previews match OpenCode auto-recall verbatim without
polluting `recall_logs` or `context_loads`. Dashboard proofs run over real HTTP and htmx
endpoints (no Playwright browser dependency, which stays optional add-on O8; never
touches the commander's real browser profile).

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Jinja2 +
vendored pinned `htmx.min.js` (one-time checksummed download from `unpkg.com` per Safety
rule 3), `httpx`, pytest, PowerShell 5.1 (ASCII-only, UTF-8 without BOM, LF endings, no
`&&`).

**Spec:** `plan\00-goal.md` (LOCKED, Abilities 1–2, 4–5, 7–8, The UI, Invariants 2–7, D2),
`plan\01-skeleton.md` (LOCKED, Phase S5), `MAP.md`, `.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Consumes S4 handoff: OpenCode V2 plugin delivering hot context + bounded per-turn
  keyword auto-recall (silent on small talk, safe on messy prompts, pausable, fail-open
  with one-line offline notice, unbreakable untrusted framing, structured recall log,
  `dry_run` preview support).
- Single database owner: `store\` is the only folder touching SQLite or SQL; `web\`,
  `mcp\`, `cli\`, and `plugin\` never import `store\` (D1, `MAP.md`).
- Server-rendered dashboard (FastAPI + Jinja2 + htmx), no Node/React/Vite build (D2).
- Works completely offline after setup: `htmx.min.js` is vendored locally with checksum
  from `unpkg.com` (Safety rule 3, Invariant 9); zero external CDN calls at runtime.
- Non-delete corrections (edits, archives, unpins) are undoable; owner hard-delete
  requires explicit confirmation and permanently removes the record and its search-index
  entries (Ability 7, Invariant 4).
- Dashboard edits pass through S2's secret guard and log redaction (Invariant 2).
- Agent tokens are shown **once** on creation and never printed in logs (The UI, Safety
  rule 6).
- Never touch the commander's real browser profile (Safety rule 7).
- Not in S5: skills, Skills screen, Auto/Manual switch, Inbox proposals, tidy, vault
  import, Playwright browser E2E (`O8`), or any optional add-on `O1–O14`.

## S5 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0005_timeline_and_undo.sql` — schema for
  `timeline_events` (chronological plain-language log) and `undo_actions` (undo tokens
  for reversible edit/archive/unpin operations; uses `agents.revoked_at` from `0002`).
- `src\yuzmemory\store\timeline_repo.py` & `purge_registry.py` — SQL queries for
  timeline entries, S2–S4 backfill, undo state, dashboard health counts, and the
  pluggable `PurgeRegistry` for permanent owner hard-delete (sole DB layer).
- `src\yuzmemory\records\timeline.py` & `undo.py` — shared `emit_timeline_event(actor,
  action, target_type, target_id, summary, undo_id=None)` contract used by `records\`,
  `handoffs\`, `skills\`, `inbox\`, `tidy\`, and `importer\`; undoable reversal logic
  for edits, archives, and unpins (single generic undo engine that S7 merge-undo joins;
  unpin undo calls `recall\hot_context.py` cleanly with zero circular import because
  `recall\` reads `store\` repos directly); confirmed permanent owner hard-delete
  invoking `PurgeRegistry` (seeded in S5.1 with 7 tables: `records`, `record_versions`,
  `record_links` [outbound and inbound `stable_id` links], `records_fts`,
  `timeline_events` body text, `undo_actions`, and `recall_logs` snippets; S6.1 and S7.2
  register their tables).
- `src\yuzmemory\api\timeline_routes.py`, `agents_routes.py`, `health_routes.py` — REST
  JSON endpoints on `127.0.0.1:6699` for chronological timeline, undo, hard-delete with
  confirmation, agent create/scope/revoke, project auto-recall toggle, health counts,
  hot-tier fullness, last backup, and "Backup now".
- `src\yuzmemory\web\client.py` — internal loopback HTTP client calling `127.0.0.1:6699`
  with commander credentials (so `web\` never imports `store\`).
- `src\yuzmemory\web\routes.py` — Jinja2 + htmx route handlers for `/`, `/memory`,
  `/agents`, `/health-ui` (plus htmx fragment partials for search, edit, undo, lock,
  hard-delete confirm, Test recall, pause toggles, and Backup now).
- `src\yuzmemory\web\templates\` — `base.html`, `timeline.html`, `memory.html`,
  `agents.html`, `health.html`, and `partials\*.html` (styled using `frontend-design`).
- `src\yuzmemory\web\static\htmx.min.js` & `styles.css` — vendored checksum-verified
  htmx + local CSS (zero runtime CDN dependencies).
- `scripts\demo-s5.ps1` — S5 exit-proof script (written red in `S5.1`, turns green in
  `S5.6`).
- `tests\test_s5_timeline_undo_delete.py`, `test_s5_boundary.py`, `test_s5_memory_ui.py`,
  `test_s5_agents_health_ui.py`, `test_s5_e2e.py` — automated pytest suites.

## Review Focus (Top 5 S5 Failure Modes)

1. **Unconfirmed or partial owner hard-delete:** Hard-delete without the explicit
   confirmation parameter must be refused; confirmed hard-delete must permanently purge
   every table registered in `PurgeRegistry` (seeded in S5.1 with 7 tables: `records`,
   `record_versions`, `record_links` [outbound and inbound `stable_id` links],
   `records_fts`, `timeline_events` body text, `undo_actions`, and `recall_logs`
   snippets; joined by S6.1 `inbox_proposals`/`citations` and S7.2 `record_merges`),
   never undoable, while displaying a clear notice that earlier backup files may still
   hold older snapshots. *(Owned by `S5.1`, verified via UI in `S5.3`)*
2. **Secret smuggled via dashboard edit form:** Submitting a token, API key, or password
   in the Memory edit form must be rejected by S2's secret guard with an inline plain
   error, keeping the prior version intact and logging zero secret text. *(Owned by
   `S5.3`)*
3. **Agent token re-exposed after creation or accepted after revocation:** Reloading the
   Agents screen must never show a created agent's raw token a second time; revoking an
   agent must immediately cause its next API/CLI/MCP call to fail with `401/403`.
   *(Owned by `S5.4`)*
4. **Dashboard failing offline or bypassing `api\` to import `store\`:** All dashboard
   pages must render with zero external network calls (local vendored `htmx.min.js` +
   CSS), and `tests\test_s5_boundary.py` must confirm zero `store\` or `sqlite3` imports
   in `src\yuzmemory\web\`. *(Owned by `S5.2`)*
5. **"Test recall" polluting production recall logs or diverging from OpenCode:** Running
   "Test recall" on the Memory screen must call S4's `POST /v1/recall` with
   `dry_run=True` **over HTTP via `web\client.py`** (never importing `recall\` directly)
   so `web\` stays HTTP-only and shows the exact hot/cold snippets and scores OpenCode
   receives without adding rows to `recall_logs`. *(Owned by `S5.3`)*

## Checkpoints (S5.1 - S5.6)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S5.1` | Failing `demo-s5.ps1`, migration `0005_timeline_and_undo.sql`, shared timeline contract + backfill, generic undo, and `PurgeRegistry` hard-delete | `S4.5` handoff (recall engine, pause state, recall logs, API) | Failing `scripts\demo-s5.ps1`; `0005_timeline_and_undo.sql` (untouched `0001`–`0004`); `store\timeline_repo.py` & `store\purge_registry.py`; `records\timeline.py` (`emit_timeline_event` contract + S2–S4 backfill) & `records\undo.py` (generic undo engine for edits/archives/unpins — calls `recall\hot_context.py` cleanly with zero circular import; confirmed permanent hard-delete invoking `PurgeRegistry` across 7 seeded tables: `records`, `record_versions`, `record_links` [outbound & inbound], `records_fts`, `timeline_events`, `undo_actions`, and `recall_logs`); REST API routes for timeline, undo, hard-delete, extending S2.4's agent/project management routes, health counts, and "Backup now" | `S5.2`: tested timeline, backfill, undo, `PurgeRegistry` hard-delete, and management API layer | `powershell -NoProfile -File scripts\test.ps1 -Filter "s5_timeline_undo_delete or s1_boundary"` passes (timeline orders agent actions chronologically & backfills S2–S4 writes; edit/archive/unpin undo cleanly with zero circular imports; unconfirmed hard-delete refused; confirmed hard-delete permanently purges all 7 seeded tables in `PurgeRegistry` including outbound/inbound `record_links`; 0 DB calls outside `store\`); `scripts\demo-s5.ps1` exits non-zero (expected red) |
| `S5.2` | Server-rendered dashboard shell (`web\`), vendored offline htmx, chronological timeline page, and `web\` boundary check | `S5.1` timeline/management API + `frontend-design` skill | `src\yuzmemory\web\` (`client.py`, `routes.py`, `templates\base.html`, `timeline.html`, `static\htmx.min.js` with checksum verified, `static\styles.css`) mounted on `127.0.0.1:6699`; plain-language chronological timeline view; nav links ready for Memory, Agents & Projects, Health (and S6 placeholders disabled/omitted); `tests\test_s5_boundary.py` proving `web\` never imports `store\` | `S5.3`: working offline-safe dashboard shell and timeline screen strictly backed by `api\` | `powershell -NoProfile -File scripts\test.ps1 -Filter "s5_boundary or s5_timeline_ui"` passes (`GET /` returns 200 HTML with chronological agent actions, zero external CDN URLs, `htmx.min.js` served locally; `web\` has 0 `store\`/`sqlite3` imports) |
| `S5.3` | Memory screen: browse/search/scope filter, history, secret-guarded edit/archive/unpin with undo, lock/unlock, confirmed hard-delete, and "Test recall" | `S5.2` dashboard shell + `S4.2` `dry_run` recall engine | `templates\memory.html` + htmx partials: scope filter (project vs. shared), source & version history drawer, edit form (secret-guarded, new version, undoable), archive + undo, unpin + undo, lock/unlock buttons, two-step confirmed permanent owner hard-delete, and **"Test recall"** preview box displaying exact hot/cold snippets and scores without writing to `recall_logs` | `S5.4`: full Memory screen with controls and "Test recall" preview | `powershell -NoProfile -File scripts\test.ps1 -Filter s5_memory_ui` passes (search & scope filter work; edit + undo and archive + undo work; secret edit rejected cleanly; lock refuses agent edit & archive; "Test recall" returns expected hot/cold snippets with scores and 0 new `recall_logs` rows; confirmed hard-delete permanently removes item from search) |
| `S5.4` | Agents & Projects screen: create agent (token shown once), add/alias project, scope/shared-write permissions, per-project auto-recall toggle, and revoke | `S5.2` dashboard shell + `S2.1`/`S2.4` identities & projects + `S4.3` per-project pause API | `templates\agents.html` + htmx partials: create agent displaying raw token **once** (never re-shown on refresh), add or alias a project (calling S2.4's `/v1/commander/projects` & `/aliases`), assign allowed projects and shared-scope write permission, toggle per-project auto-recall on/off, and revoke agent immediately | `S5.5`: working Agents & Projects management screen | `powershell -NoProfile -File scripts\test.ps1 -Filter s5_agents_ui` passes (new agent token shown once and absent on subsequent GET; add/alias project works via UI; project & shared-scope write permissions enforced; per-project auto-recall toggle pauses/resumes recall; revoked agent's next API call is refused) |
| `S5.5` | Health & Backup screen: status, counts, hot-tier fullness, last backup, "Backup now", and global auto-recall pause toggle | `S5.2` dashboard shell + `S1.4` live backup + `S3.2` fullness meter + `S4.3` global pause API | `templates\health.html` + htmx partials: live service status, record/project/agent counts, hot-tier fullness meter, last backup timestamp, **"Backup now"** button invoking live online backup, and global auto-recall pause/resume switch | `S5.6`: working Health & Backup screen | `powershell -NoProfile -File scripts\test.ps1 -Filter s5_health_ui` passes (Health renders status, counts, fullness meter, and last backup; clicking "Backup now" creates a verified backup file and updates last-backup timestamp; global auto-recall toggle pauses and resumes recall) |
| `S5.6` | Full S5 end-to-end exit proof and green `demo-s5.ps1` | `S5.3`–`S5.5` three S5 screens + `S5.1`–`S5.2` foundation | `tests\test_s5_e2e.py` and full `scripts\demo-s5.ps1` verifying all 12 locked S5 exit-proof clauses over real HTTP/htmx against `127.0.0.1:6699` (no real browser profile touched); `MAP.md` synced to real files | **S6 (Learn):** a reviewable, controllable system with chronological timeline, Memory, Agents & Projects, and Health screens ready for Skills, Inbox, and the Auto/Manual switch | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S5 suites green); `powershell -NoProfile -File scripts\demo-s5.ps1` exits 0 with all 12 S5 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S5.1 -> S5.2`:** `records.timeline.emit_timeline_event(...)`; `store.purge_registry.PurgeRegistry.register(table, handler)`; `GET /v1/timeline`, `POST /v1/undo/{undo_id}` (generic undo engine), `DELETE /v1/records/{id}?confirm=DELETE`, extended S2.4 `/v1/commander/agents*` & `/v1/commander/projects*` routes (`PUT /v1/commander/agents/{id}/scopes`, `POST /v1/commander/agents/{id}/revoke`), `GET /v1/health/details`, `POST /v1/commander/backup`.
- **`S5.2 -> S5.3/S5.4/S5.5`:** Shared Jinja2 `base.html` layout, local `htmx.min.js`, commander `web\client.py` helper, and `test_s5_boundary.py` guard.
- **`S5.3 -> S5.6`:** `/memory` screen + `/memory/search`, `/memory/{id}/edit`, `/memory/{id}/archive`, `/memory/{id}/unpin`, `/memory/{id}/lock`, `/memory/{id}/hard-delete`, `/memory/test-recall` (calling `/v1/recall` with `dry_run=True`).
- **`S5.4 -> S5.6`:** `/agents` screen + `/agents/create`, `/agents/{id}/permissions`, `/agents/{id}/revoke`, `/projects/{id}/auto-recall`.
- **`S5.5 -> S5.6`:** `/health-ui` screen + `/health-ui/backup-now`, `/health-ui/auto-recall`.
- **`S5.6 -> S6`:** Matches locked `01-skeleton.md` `S5 -> S6` handoff verbatim: a reviewable system with chronological timeline, scope filtering, lock/unlock controls, Memory "Test recall" preview, auto-recall pause toggles, secret-guarded dashboard edits, undoable edits and archives, permanent confirmed owner hard-delete, Health metrics/backup, and token creation (shown once)/revocation.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S5)

| Locked S5 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Open the dashboard and read what agents did in chronological order | `S5.1`, `S5.2`, `S5.6` |
| Search and filter by scope (project vs. shared) | `S5.3`, `S5.6` |
| Edit (new version) and undo | `S5.1`, `S5.3`, `S5.6` |
| Attempt to save a secret via dashboard edit and confirm it is rejected | `S5.3`, `S5.6` |
| Archive and undo (plus unpin and undo) | `S5.1`, `S5.3`, `S5.6` |
| Lock a rule and verify an agent edit or archive is refused | `S5.3`, `S5.6` |
| Run "Test recall" on a sample prompt and see expected hot/cold snippets with scores | `S5.3`, `S5.6` |
| Toggle auto-recall off (global & per-project) and confirm recall pauses, then toggle back on | `S5.4`, `S5.5`, `S5.6` |
| Confirm and perform an owner hard-delete (permanently gone from search) | `S5.1`, `S5.3`, `S5.6` |
| Create a new agent (confirm token is shown once) and set project + shared-scope write permissions | `S5.1`, `S5.4`, `S5.6` |
| Revoke an agent and confirm its next call is refused | `S5.1`, `S5.4`, `S5.6` |
| Check Health shows counts, hot-tier fullness, and last backup, then press Backup now | `S5.1`, `S5.5`, `S5.6` |
