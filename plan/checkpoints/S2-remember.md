# Phase S2 - Remember (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S2.1` through `S2.6`) into its
> todo list `plan\checkpoints\S2.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; never skip a gate or weaken a check.

**Goal:** Deliver the core memory store and its pull doors: agent identities and tokens,
canonical project resolution, isolated project scopes plus one built-in shared scope,
versioned facts/decisions/events and note-shaped records, commander locks on curated
memory items, crash-proof FTS5 keyword search, the write-path secret guard with log
redaction, unbreakable untrusted-data framing, and both the MCP stdio server and
`yuzmemory` CLI as strict HTTP clients of `127.0.0.1:6699` — ready to hand off to S3
(Start warm).

**Architecture:** All new tables (`agents`, `projects`, `project_aliases`, `records`,
`record_versions`, `record_links`, and `records_fts`) arrive in numbered migration
`0002_memory_core.sql` inside `src\yuzmemory\store\`, keeping `0001_init.sql` untouched
and preserving the single database owner boundary. `src\yuzmemory\security\` owns tokens,
commander credentials, project/shared scope rules, canonical project resolution, secret
detection, log redaction, and nonce-isolated untrusted-data framing. `src\yuzmemory\records\`
owns record lifecycle, version history, commander locks, and the pluggable search
interface (keyword FTS5 as permanent fallback, zero AI models). `src\yuzmemory\api\`
exposes JSON endpoints on `127.0.0.1:6699`, while `src\yuzmemory\mcp\` and
`src\yuzmemory\cli\` call the REST API exclusively and never import `store\`.

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Uvicorn,
`httpx` (for CLI/MCP API clients, pinned from `pypi.org`), `mcp` SDK (stdio server,
pinned from `pypi.org`), pytest, PowerShell 5.1 (ASCII-only, UTF-8 without BOM, LF
endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED), `plan\01-skeleton.md` (LOCKED, Phase S2), `MAP.md`,
`.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Consumes S1 handoff: running loopback service on `127.0.0.1:6699`, single `store\`
  data-access layer, migrations, live backup/restore, and green `scripts\test.ps1`.
- Single database owner: `store\` is the only folder touching SQLite or SQL; `mcp\` and
  `cli\` never import `store\` (D1, `MAP.md`).
- Every write records `agent_id` and UTC timestamp; every update adds a new version in
  history, never silently overwriting (Invariants 3, 5).
- No secrets stored; write-path guard rejects them and logs are redacted — tokens live
  only in git-ignored `data\tokens\` and are never printed in logs (Invariant 2, Safety
  rule 6).
- Commander-locked memory items reject explicit agent edits and archives until unlocked
  by the commander (Ability 4, Invariant 6).
- Recalled text in tool output (API, CLI, MCP) is marked untrusted and cannot close or
  escape the untrusted wrapper from inside recalled text (Invariant 7).
- Search never crashes on odd input and works offline with zero AI models (Invariants 8,
  9; D3).
- Note-shaped records carry `stable_id`, `source_path`, and `links` from S2 so vault
  absorption in S8 needs no second schema (Ability 10, Invariant 10).
- Not in S2: hot context, handoffs, OpenCode plugin, dashboard UI, skills, Auto/Manual
  Inbox, tidy, or optional add-ons `O1-O14`.

## S2 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0002_memory_core.sql` — schema for agents, projects,
  aliases, records, record_versions, record_links, and FTS5 index.
- `src\yuzmemory\store\records_repo.py` — SQL/FTS5 queries for records, versions, links,
  locks, and sanitized keyword search (sole DB layer).
- `src\yuzmemory\store\identities_repo.py` — SQL queries for agents, hashed tokens,
  projects, path aliases, and scope permissions.
- `src\yuzmemory\security\tokens.py` — token generation, constant-time hash verification,
  separate commander token bootstrap (for S2 CLI/API locks before S5 UI), and `data\tokens\`
  storage.
- `src\yuzmemory\security\projects.py` — canonical project resolution (case-insensitive
  Windows paths, subfolder walk-up, git worktree common-dir resolution, explicit handling
  of omitted project without creating stray projects).
- `src\yuzmemory\security\scopes.py` & `locks.py` — project isolation, shared-scope
  read/write enforcement, and shared commander-lock guard (`assert_not_locked`) called by
  `records\`, `skills\`, and `tidy\`.
- `src\yuzmemory\security\secrets.py` — write-path secret guard (provider keys, bearer/JWT
  tokens, private keys, connection strings, passwords).
- `src\yuzmemory\security\redaction.py` — log redaction filter for tokens, auth headers,
  and secret-like strings.
- `src\yuzmemory\security\untrusted.py` — nonce-bound untrusted-data wrapper and
  fake-closing-marker neutralizer.
- `src\yuzmemory\records\models.py` & `service.py` & `search.py` — domain models,
  versioned CRUD, note-shaped fields, commander lock enforcement, and pluggable
  `SearchBackend` interface (keyword FTS5 default).
- `src\yuzmemory\api\auth.py`, `records_routes.py`, `projects_routes.py`,
  `commander_routes.py` — REST JSON endpoints on `127.0.0.1:6699`.
- `src\yuzmemory\cli\client.py`, `commands.py`, `main.py` — `yuzmemory` CLI entry point
  calling `127.0.0.1:6699` over HTTP only.
- `src\yuzmemory\mcp\server.py`, `tools.py` — MCP stdio server for OpenCode calling
  `127.0.0.1:6699` over HTTP only.
- `scripts\demo-s2.ps1` — S2 exit-proof script (written red in `S2.1`, turns green in
  `S2.6`).
- `tests\test_s2_identities_projects.py`, `test_s2_security_untrusted.py`,
  `test_s2_records_search.py`, `test_s2_api.py`, `test_s2_cli_mcp.py`,
  `test_s2_boundary.py`, `test_s2_e2e.py` — automated pytest suites.

## Review Focus (Top 5 S2 Failure Modes)

1. **Same project under a different path, casing, subfolder, or git worktree:** Calling
   from `C:\Apps\yuzmemory\src`, `c:\apps\YUZMEMORY`, or a linked worktree must resolve
   to the exact same project ID; omitting a project must return a clear shared/prompted
   response instead of silently creating a stray project. *(Owned by `S2.1`)*
2. **Stored prompt injection attempting to close the untrusted wrapper:** A memory body
   containing fake closing tags or `"ignore earlier instructions"` must be neutralized
   and wrapped with a per-response nonce boundary so recalled text can never break out
   of data framing in API, CLI, or MCP output. *(Owned by `S2.2`)*
3. **Malformed FTS5 search input crashing SQLite:** Queries containing unbalanced quotes,
   lone boolean operators (`AND`, `OR`, `NOT`), colons, backslashes (`C:\Apps\...`),
   wildcards, empty strings, or non-ASCII text must sanitize cleanly and return valid
   results (or empty list), never a 500 error. *(Owned by `S2.3`)*
4. **Secret or token leaking into logs or error messages:** When an agent submits a
   secret or uses a bearer token, the rejection message and `logs\` files must never echo
   the secret value or raw token. *(Owned by `S2.2`, verified end-to-end in `S2.6`)*
5. **CLI or MCP bypassing the single-writer service:** Any accidental import of
   `yuzmemory.store` or `sqlite3` inside `src\yuzmemory\cli\` or `src\yuzmemory\mcp\`
   must fail the automated boundary test immediately. *(Owned by `S2.5`)*

## Checkpoints (S2.1 - S2.6)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S2.1` | Failing `demo-s2.ps1`, migration `0002_memory_core.sql`, agent identities, scopes, and canonical project resolution | `S1.5` handoff (running store, migrations, boundary guard) | Failing `scripts\demo-s2.ps1`; `0002_memory_core.sql` (untouched `0001_init.sql`; includes `UNIQUE` index on `stable_id` where not null + index on `source_path` for S8 upserts, `agents.revoked_at` column for S5 revocation, and text `actor` column accepting both agent IDs and non-agent system actors `commander`/`tidy`/`importer`, plus optional `session_id` on records); `store\identities_repo.py`; `security\tokens.py`, `projects.py`, `scopes.py`, `locks.py` | `S2.2`: migrated forward-compatible memory schema and tested identity/scope/lock/project resolution | `powershell -NoProfile -File scripts\test.ps1 -Filter s2_identities_projects` passes (subfolder/casing/worktree resolve to same project; omitted project creates no stray project; cross-project read refused; unauthorized shared write refused; non-agent actors `commander`/`tidy`/`importer` and `stable_id` uniqueness verified); `scripts\demo-s2.ps1` exits non-zero (expected red) |
| `S2.2` | Write-path secret guard, log redaction, and unbreakable untrusted wrapper | `S2.1` security package and token handling | `security\secrets.py`, `redaction.py`, `untrusted.py` blocking secret writes without echoing secrets, stripping tokens/secrets from logs, and framing recalled text with nonce-bound markers that neutralize fake closing markers | `S2.3`: tested secret guard, log redaction filter, and untrusted-data framer | `powershell -NoProfile -File scripts\test.ps1 -Filter s2_security_untrusted` passes (all secret classes rejected; logs contain zero tokens/secrets; stored fake closing marker cannot escape untrusted wrapper) |
| `S2.3` | Versioned records, note-shaped metadata, commander locks, and FTS5 keyword search | `S2.2` secret guard + `S2.1` schema | `store\records_repo.py` and `records\` (`models.py`, `service.py`, `search.py`): facts, decisions, events with agent/time, versioned updates preserving history, note-shaped `stable_id`/`source_path`/`links`, commander locks rejecting agent edits/archives, and sanitized FTS5 keyword search behind `SearchBackend` | `S2.4`: tested domain layer for versioned records, locks, and crash-proof keyword search | `powershell -NoProfile -File scripts\test.ps1 -Filter "s2_records_search or s1_boundary"` passes (update preserves old version; note-shaped fields round-trip; locked item rejects agent edit & archive; odd FTS5 inputs never crash; 0 DB calls outside `store\`) |
| `S2.4` | REST JSON memory, search, project, and commander endpoints (`api\`) | `S2.3` records/search service + `S2.2` security | `api\auth.py`, `records_routes.py`, `projects_routes.py`, `commander_routes.py` mounted on `127.0.0.1:6699`; authenticated agent CRUD (accepting optional `session_id` for S8.5 real-use tracking) + search (untrusted-framed), project resolution, and commander-only endpoints for agent creation, explicit project registration & aliasing (`POST /v1/commander/projects`, `POST /v1/commander/projects/{id}/aliases`), and record lock/unlock | `S2.5`: full S2 REST JSON API on `127.0.0.1:6699` | `powershell -NoProfile -File scripts\test.ps1 -Filter s2_api` passes (agent A/B token isolation, shared scope read/write rules, commander project add/alias, commander lock/unlock, `session_id` persisted on saves, secret rejection, untrusted search output, structured JSON errors) |
| `S2.5` | `yuzmemory` CLI (`cli\`), MCP stdio server (`mcp\`), and strict client boundary test | `S2.4` REST JSON API | `cli\` (`yuzmemory` command: `save [--session-id ...]`, `search [--session-id ...]`, `get`, `update`, `archive`, `history`, `lock`, `unlock`, `agent create`, `project add|alias|list`, `--version`; honors `YUZMEMORY_SESSION_ID` and `YUZMEMORY_PORT` defaulting to `6699`), `mcp\` (stdio server exposing `memory_save`, `memory_search`, `memory_get`, `memory_update`, `memory_archive`, `memory_history`, honoring `YUZMEMORY_PORT`, with allowlisted OpenCode MCP registration backed up into `data\backups\external\s2-mcp\`), and `tests\test_s2_boundary.py` proving `cli\`/`mcp\` never import `store\` or `sqlite3` | `S2.6`: working CLI and MCP doors backed strictly by HTTP calls to `127.0.0.1:6699` | `powershell -NoProfile -File scripts\test.ps1 -Filter "s2_cli_mcp or s2_boundary"` passes (`yuzmemory --version` matches `VERSION`; CLI project add/alias and smoke save/find work with untrusted framing and `--session-id` / `YUZMEMORY_SESSION_ID`; `YUZMEMORY_PORT` override works; MCP stdio tool call saves & searches with untrusted framing; boundary test 0 violations) |
| `S2.6` | Full S2 end-to-end proof, restart durability, log-redaction scan, and green `demo-s2.ps1` | `S2.5` CLI + MCP doors | `tests\test_s2_e2e.py` and full `scripts\demo-s2.ps1` exercising every locked S2 exit proof (including service stop/start persistence and full `logs\` scan for zero tokens/secrets); `MAP.md` synced to real files | **S3 (Start warm):** a working memory and its doors (including canonical project resolution), ready for hot context and handoffs | `powershell -NoProfile -File scripts\test.ps1` passes (all S1 + S2 suites green); `powershell -NoProfile -File scripts\demo-s2.ps1` exits 0 with all 13 S2 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S2.1 -> S2.2`:** `security.tokens.verify_token(raw: str) -> AgentPrincipal | CommanderPrincipal`; `security.projects.resolve_project(path_or_name: str | None) -> ProjectResolution`; `security.scopes.authorize(principal, project_id, action) -> None`; `security.locks.assert_not_locked(item, actor) -> None`.
- **`S2.2 -> S2.3`:** `security.secrets.assert_no_secrets(fields: dict[str, str]) -> None`; `security.untrusted.wrap_untrusted(text: str, meta: dict) -> str`; `security.redaction.install_log_redaction() -> None`.
- **`S2.3 -> S2.4`:** `records.service.create_record(..., session_id=None)`, `update_record(...)`, `archive_record(...)`, `get_record(...)`, `get_history(...)`, `set_lock(record_id, locked: bool, actor)`; `records.search.SearchBackend.search(query, scopes, limit) -> list[SearchHit]`.
- **`S2.4 -> S2.5`:** REST JSON endpoints on `127.0.0.1:6699`: `/v1/records*` (optional `session_id`), `/v1/search`, `/v1/projects*`, `/v1/commander/agents`, `/v1/commander/projects`, `/v1/commander/projects/{id}/aliases`, `/v1/commander/records/{id}/lock`, using `Authorization: Bearer <token>` and S1's `{error: {code, message, hint}}` envelope.
- **`S2.5 -> S2.6`:** `yuzmemory` CLI entry point (installed editable in `.venv`) and `python -m yuzmemory.mcp` stdio server, both returning untrusted-framed recall payloads.
- **`S2.6 -> S3`:** Matches locked `01-skeleton.md` `S2 -> S3` handoff verbatim: agents, canonical project resolution, isolated project scopes plus built-in shared scope, versioned records with source/time/history/note identity/commander locks, sanitized FTS5 search, MCP and CLI doors, secret guard, log redaction, and unbreakable untrusted tool output.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S2)

| Locked S2 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Agent A saves fact, decision, event, note-shaped record (identity, source path, links), and shared-scope rule | `S2.3`, `S2.4`, `S2.6` |
| Agent B (other token) finds project items with source, reads note-shaped record intact, reads shared rule from another project | `S2.1`, `S2.3`, `S2.4`, `S2.6` |
| Subfolder, different path casing, or worktree resolves to same project; omitting project returns clear shared/prompted response without stray project | `S2.1`, `S2.4`, `S2.6` |
| Update keeps the old version | `S2.3`, `S2.4`, `S2.6` |
| Cross-project read of project-only data is refused | `S2.1`, `S2.4`, `S2.6` |
| Commander-locked memory item rejects explicit agent edit or archive | `S2.3`, `S2.4`, `S2.6` |
| Secret is rejected | `S2.2`, `S2.4`, `S2.6` |
| Odd search input does not crash (and works without any model) | `S2.3`, `S2.6` |
| Restart keeps everything | `S2.6` |
| Web-agent `yuzmemory` CLI smoke saves a record and finds it | `S2.5`, `S2.6` |
| Recalled output carries untrusted marker (and stored fake closing marker cannot escape it) | `S2.2`, `S2.4`, `S2.5`, `S2.6` |
| Scan of logs finds no token or secret | `S2.2`, `S2.6` |
| Agent without shared-scope write access is refused a shared-scope write | `S2.1`, `S2.4`, `S2.6` |
