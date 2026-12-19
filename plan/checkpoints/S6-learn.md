# Phase S6 - Learn (Checkpoint Map)

> **For agentic workers:** Expand each checkpoint below (`S6.1` through `S6.6`) into its
> todo list `plan\checkpoints\S6.y-<checkpoint>.md` before writing any code. During build,
> execute checkpoints in order; invoke `frontend-design` (`01-law/22-skills.md`) when
> implementing the Inbox and Skills dashboard templates; never skip a gate or weaken a
> check.

**Goal:** Deliver the full agent learning loop: versioned skills with worked/failed
outcomes and commander locks (blocking Auto, tidy, and explicit agent edits/archives), a
bounded lightweight skill index in hot context (names + one-line triggers; full steps
loaded on demand), the Auto/Manual switch on Health (clean-boot default Auto; Manual
queues ALL agent writes — saves, learned items, edits, archives, pins, unpins, and skill
v1/v2 proposals — in the Inbox while keeping handoffs and skill outcomes live
immediately, and never queuing commander or system `importer` writes), the Inbox screen
(Manual approve/reject + Auto learning timeline with undo + duplicate flags), the Skills
screen, citation tracking for recalled facts (`memory_cite` / `yuzmemory cite`), secret
guard on skills and Manual proposals, the three-way agent playbook (including pinning
and ID citation), and live client wiring proofs for OpenCode and web-agent `yuzmemory`
CLI — ready to hand off to S7 (Tidy).

**Architecture:** Numbered migration `0006_skills_and_inbox.sql` inside
`src\yuzmemory\store\` adds `skills`, `skill_versions`, `skill_outcomes`, `citations`,
`inbox_proposals` (with an open-ended `TEXT` `kind` column so S7 cleanly adds `merge`,
`archive`, and `unpin`), and `settings.learning_mode` (default `'auto'`), leaving
`0001`–`0005` untouched. `src\yuzmemory\skills\` owns skill lifecycle, v2 proposals
after failures, outcome tracking, citation recording, duplicate-candidate helpers, and
playbook generation (enforcing commander locks via `security\locks.py`).
`src\yuzmemory\inbox\` (its own folder per `MAP.md`) owns the Auto/Manual mode router
gating all agent writes across `records\` and `skills\` (and later `tidy\`) while
exempting handoffs, skill outcomes, commander actions, and S8's `importer`.
`src\yuzmemory\recall\hot_context.py` extends S3's hot-tier assembler with a fixed-share
bounded skill index. `src\yuzmemory\api\` exposes `/v1/skills*`, `/v1/inbox*`,
`/v1/learn`, `/v1/citations`, and `/v1/settings/mode`; `web\`, `mcp\`, and `cli\` remain
strict HTTP clients of `127.0.0.1:6699` and never import `store\`.

**Tech Stack:** Python 3.12, SQLite 3 + FTS5 (inside `store\` only), FastAPI + Jinja2 +
vendored local `htmx.min.js`, `httpx`, `mcp` SDK, pytest, PowerShell 5.1 (ASCII-only,
UTF-8 without BOM, LF endings, no `&&`).

**Spec:** `plan\00-goal.md` (LOCKED, Abilities 4–5, 8, The learning loop, The habit,
The UI, Invariants 2–7, D4, D8), `plan\01-skeleton.md` (LOCKED, Phase S6), `MAP.md`,
`.opencode\agents\yuzmemory.md`.

## Global Constraints (verbatim from locked spec & manual)

- Consumes S5 handoff: reviewable system with chronological timeline, scope filtering,
  lock/unlock controls, Memory "Test recall" preview, auto-recall pause toggles,
  secret-guarded dashboard edits, undoable edits and archives, permanent confirmed owner
  hard-delete, Health metrics/backup, and token creation (shown once)/revocation.
- Single database owner: `store\` is the only folder touching SQLite or SQL; `web\`,
  `mcp\`, `cli\`, and `plugin\` never import `store\` (D1, `MAP.md`).
- Agents extract; the server only stores, checks (secrets, duplicates, commander locks),
  and applies or queues per the Auto/Manual switch — zero server-side extraction models
  (D4, Invariant 9).
- Auto/Manual switch (default Auto on clean boot, D8; commander-approved 2026-12-19):
  Auto applies agent writes at once into the Inbox learning timeline with undo; Manual
  holds ALL agent writes — saves, learned items, edits, archives, pins, unpins, and
  skill v1/v2 proposals — in the Inbox until commander approval/rejection, while
  **handoffs** and **skill outcomes** (worked/failed) always go live immediately.
  `commander` and system `importer` writes are never queued by Manual mode.
- Commander-locked skills and commander-locked memory rules reject Auto edits, tidy, and
  explicit agent edits or archives until unlocked by the commander (Ability 4, Invariant
  6).
- No secrets stored: secret guard rejects secrets in skills and Manual proposals without
  echoing them to logs or errors (Invariant 2).
- Hot context carries only skill names and one-line triggers bounded within its cap
  share; full steps load on demand (Ability 4, S6 Purpose).
- Web-agent live wiring proof is an agent-run script driving the `yuzmemory` CLI (proves
  the command path; agents never drive the commander's browser; real web sessions are
  checked from logs during the S8 7-day trial).
- Not in S6: tidy merge/archive/unpin automation, vault import/absorption, or optional
  add-ons `O1–O14` (including `O5` `SKILL.md` export).

## S6 File Structure (matching root `MAP.md`)

- `src\yuzmemory\store\migrations\0006_skills_and_inbox.sql` — schema for `skills`,
  `skill_versions`, `skill_outcomes`, `citations` (item/skill ID citations for S8.5
  real-use measurement), `skills_fts`, `inbox_proposals` (open-ended `TEXT` `kind`
  column so S7 adds `merge`/`archive`/`unpin`), and `settings.learning_mode` (default
  `'auto'`).
- `src\yuzmemory\store\skills_repo.py` & `inbox_repo.py` — SQL/FTS5 queries for skills,
  versions, outcomes, citations, locks, retire/undo, duplicate-candidate lookup, and
  Inbox proposals/timeline (sole DB layer; registers `inbox_proposals` and `citations`
  with S5.1's `PurgeRegistry`).
- `src\yuzmemory\skills\models.py`, `service.py`, `duplicates.py`, `citations.py`,
  `playbook.py` — skill CRUD + v2 proposals + outcome tracking + citation recording +
  duplicate-flag detector + canonical playbook text generator (calling
  `security\locks.py` for commander locks and `records\timeline.py` for events).
- `src\yuzmemory\inbox\router.py` — standalone Auto/Manual mode router (own folder per
  `MAP.md`) gating all agent saves, learned items, edits, archives, pins, unpins, and
  skill proposals while exempting handoffs, skill outcomes, `commander`, and S8's
  `importer`.
- `src\yuzmemory\recall\hot_context.py` & `config.py` — adds fixed-share bounded
  lightweight skill index (`name + one-line trigger`, never full steps, never crowding
  out the handoff) into hot context.
- `src\yuzmemory\api\skills_routes.py`, `inbox_routes.py`, `learn_routes.py` — REST JSON
  endpoints on `127.0.0.1:6699` (`/v1/skills*`, `/v1/inbox*`, `/v1/learn`,
  `/v1/citations`, `/v1/settings/mode`) plus Manual-mode routing hooks on agent
  `/v1/records*` write/edit/archive/pin/unpin endpoints.
- `src\yuzmemory\web\routes.py` & `templates\inbox.html`, `skills.html`,
  `partials\inbox_*.html`, `partials\skills_*.html`, plus Auto/Manual toggle on
  `templates\health.html` (all styled using `frontend-design`, calling `api\` only).
- `src\yuzmemory\mcp\server.py` & `tools.py` — embeds playbook in MCP server
  instructions and exposes `skill_find`, `skill_get`, `skill_save`, `skill_outcome`,
  `memory_learn`, and `memory_cite`.
- `src\yuzmemory\cli\commands.py` & `client.py` — adds `yuzmemory skill find|get|save|
  outcome`, `yuzmemory learn`, `yuzmemory cite`, `yuzmemory mode [auto|manual]`, and
  `yuzmemory playbook [--format opencode|web]` (with allowlisted OpenCode playbook block
  registration backed up into `data\backups\external\s6-opencode\`).
- `scripts\demo-s6.ps1` — S6 exit-proof script (written red in `S6.1`, turns green in
  `S6.6`).
- `tests\test_s6_skills.py`, `test_s6_inbox_modes.py`, `test_s6_skill_index_api_doors.py`,
  `test_s6_dashboard_ui.py`, `test_s6_playbook.py`, `test_s6_e2e.py` — automated pytest
  suites.

## Review Focus (Top 5 S6 Failure Modes)

1. **Agent write bypassing Manual mode, or handoff/skill-outcome blocked by Manual:**
   When the switch is on Manual, EVERY agent write (`memory_save`, `memory_learn`,
   `memory_update`, `memory_archive`, `memory_pin`, `memory_unpin`, `skill_save`, skill
   v2 proposal) must wait in the Inbox and remain invisible to search/hot context until
   approved (and never go live if rejected), while `handoff_set` and `skill_outcome`
   must still go live immediately (and `commander` / `importer` writes are never queued).
   *(Owned by `S6.2`)*
2. **Grown skill list crowding out the handoff or leaking full steps into hot context:**
   Even with 50+ active skills, hot context must carry only skill names and one-line
   triggers capped inside its reserved share, keeping the default project handoff intact
   and loading full steps strictly on demand via `skill_get`. *(Owned by `S6.3`)*
3. **Secret smuggled inside a skill step or Manual Inbox proposal:** Submitting a token,
   key, or password inside a skill body, trigger, or queued Manual proposal must be
   rejected by S2's secret guard before persistence or logging. *(Owned by `S6.1`,
   `S6.2`)*
4. **Commander-locked skill or memory rule mutated by Auto or an agent proposal/archive:**
   A locked skill or memory rule must reject Auto-mode updates, explicit agent edits,
   and agent archive/retire calls until unlocked by the commander, while still allowing
   commander actions. *(Owned by `S6.1`, `S6.2`, verified via UI in `S6.4`)*
5. **Stochastic live OpenCode unprompted-save proof flaking or stalling:** The live
   OpenCode wiring proof must run with a bounded retry limit (max 3 clean-session runs
   with deterministic prompt setup and logged evidence) and never fake or weaken the
   pass criterion; the web-agent CLI wiring check runs as a deterministic agent script.
   *(Owned by `S6.6`)*

## Checkpoints (S6.1 - S6.6)

| ID | Checkpoint | Takes from | Creates state | Hands to | Done-when (command-verifiable) |
|---|---|---|---|---|---|
| `S6.1` | Failing `demo-s6.ps1`, migration `0006_skills_and_inbox.sql`, versioned skills, outcomes, citations, locks, purge-registry hooks, secret guard, and duplicate flags | `S5.6` handoff (timeline, undo, `PurgeRegistry`, dashboard foundation, locks) | Failing `scripts\demo-s6.ps1`; `0006_skills_and_inbox.sql` (untouched `0001`–`0005`; open-ended `TEXT` `inbox_proposals.kind` for S7; `citations` table); `store\skills_repo.py`, `store\inbox_repo.py` (registering `inbox_proposals` and `citations` with S5.1's `PurgeRegistry`), and `skills\` (`models.py`, `service.py`, `duplicates.py`, `citations.py`) calling `security\locks.py` | `S6.2`: migrated forward-compatible skills/Inbox/citations schema and tested `skills\` core | `powershell -NoProfile -File scripts\test.ps1 -Filter "s6_skills or s1_boundary"` passes (skill v1 + failure outcome + v2 proposal work; locked skill rejects Auto & explicit agent edits/archives; secret in skill rejected; duplicate flagged; hard-deleting a record purges queued proposals & citations via `PurgeRegistry`; 0 DB calls outside `store\`); `scripts\demo-s6.ps1` exits non-zero (expected red) |
| `S6.2` | Auto/Manual switch (clean-boot default Auto) and standalone `inbox\` mode router | `S6.1` skills/Inbox repos + `S2.3` records + `S3.1` handoffs + `S5.1` timeline/undo | `inbox\router.py`: clean-boot default `'auto'`; enforces strict write pipeline order **`Auth/Scope -> Secret Guard -> Commander Lock -> Auto/Manual Router`** on every write so secrets and locked items fail fast instead of queueing noisy proposals; Auto applies agent writes immediately into the Inbox chronological learning timeline with undo; Manual queues ALL agent writes (saves, learned items, edits, archives, pins, unpins, skill v1/v2) in Inbox with approve/reject (rejected never goes live) and duplicate badges while **handoffs**, **skill outcomes**, `commander`, and S8's `importer` always go live immediately; on Inbox approval, re-checks lock/deleted state (marking invalidated proposals `stale`) and supports `approve_unpinned` if a queued pinned save now exceeds `hot_cap_chars` | `S6.3`: tested standalone `inbox\` Auto/Manual router and Inbox workflow | `powershell -NoProfile -File scripts\test.ps1 -Filter s6_inbox_modes` passes (clean boot defaults to Auto; Auto writes emit timeline events & undo cleanly; Manual queues agent saves/edits/archives/pins/unpins/skills while handoffs, skill outcomes, commander & importer stay live; locked item and secret fail fast before queueing; rejected item never goes live; approval re-checks lock/deleted state and handles over-cap queued pin via `approve_unpinned`) |
| `S6.3` | Bounded lightweight skill index in hot context, REST API routes, citation capture, and MCP/CLI learning doors | `S6.2` `inbox\` router + `S3.2` hot context + `S4.3`/`S5.1` API + `S3.4` CLI/MCP | `recall\hot_context.py` updated with fixed-share bounded lightweight skill index (names + one-line triggers, full steps on demand); REST routes `/v1/skills*`, `/v1/inbox*` (including `approve_unpinned`), `/v1/learn`, `/v1/citations`, `/v1/settings/mode`; MCP tools (`skill_find`, `skill_get`, `skill_save`, `skill_outcome`, `memory_learn`, `memory_cite`) and CLI commands (`skill find/get/save/outcome`, `learn`, `cite`, `mode` — all honoring `--session-id` / `YUZMEMORY_SESSION_ID`) strictly calling `127.0.0.1:6699` | `S6.4`: full S6 backend API, bounded hot skill index, citation capture, and MCP/CLI doors | `powershell -NoProfile -File scripts\test.ps1 -Filter "s6_skill_index_api_doors or s2_boundary"` passes (fresh context shows names + one-line triggers, not full steps; 50+ seeded skills stay bounded without crowding out handoff; `skill_get` loads full steps on demand; `memory_cite` / `yuzmemory cite` records fact/skill citation with `agent_id` & `session_id` via `--session-id`/`YUZMEMORY_SESSION_ID`; MCP & CLI save/find/learn/outcome work; 0 `store\` imports in `cli\`/`mcp\`) |
| `S6.4` | Inbox screen, Skills screen, and Health Auto/Manual switch (`web\`) | `S6.3` S6 REST API + `S5.2` dashboard shell + `frontend-design` skill | `web\` templates & htmx routes for **Inbox** (Manual approve/reject + duplicate badges + `Stale` badge on invalidated proposals + **"Approve unpinned"** fallback when a queued pinned save hits `hot_cap_chars`; Auto chronological learning timeline + undo), **Skills** (versions, worked/failed counts, lock/unlock, retire with undo, approve v2 in Manual), and **Auto/Manual switch** on **Health** (clean-boot default Auto); strictly calling `api\` over HTTP | `S6.5`: all 5 v1.0 dashboard screens live and verified over HTTP/htmx | `powershell -NoProfile -File scripts\test.ps1 -Filter "s6_dashboard_ui or s5_boundary"` passes (Health shows Auto on clean boot and toggles to Manual; Inbox shows Auto timeline with undo, Manual approve/reject, "Possible duplicate" and "Stale" badges, and "Approve unpinned" on over-cap pin; Skills shows versions, worked/failed counts, lock/unlock, retire + undo, and Manual v2 approval; 0 `store\` imports in `web\`) |
| `S6.5` | Canonical three-way agent playbook (MCP instructions, OpenCode block, web-agent paste block) | `S6.3` MCP/CLI doors | `skills\playbook.py` + `yuzmemory playbook [--format opencode|web]` + MCP server instructions embedding the single canonical playbook: when to save, recall, pin (only what every session needs), cite recalled item/skill IDs when used, record worked/failed outcomes, hand off, web-agent recall when a new topic starts, and web-agent CLI reuse of the `session_id` printed by `yuzmemory context` (via `--session-id` / `YUZMEMORY_SESSION_ID`) | `S6.6`: consistent playbook delivered across MCP, OpenCode, and web-agent CLI | `powershell -NoProfile -File scripts\test.ps1 -Filter s6_playbook` passes (all three delivery formats match the single canonical source and include save, recall, pinning limit, ID citation, outcomes, handoff, web-agent new-topic recall, and CLI `session_id` propagation) |
| `S6.6` | Two-run learning proof, live OpenCode + scripted web-agent CLI wiring proofs, and green `demo-s6.ps1` | `S6.4` all 5 screens + `S6.5` playbook + `S4.4` OpenCode plugin | `tests\test_s6_e2e.py` and full `scripts\demo-s6.ps1` running all locked S6 exit proofs: mock two-run task (Run 1 saves skill; Run 2 different agent finds skill, cites ID, avoids problem), v2 after failure in Auto & Manual, lock/secret/duplicate/skill-index checks, live OpenCode wiring line (hot load + auto-recall + unprompted save, bounded max 3 tries), and scripted web-agent `yuzmemory` CLI wiring line (hot load + save); `MAP.md` synced | **S7 (Tidy):** a proven learning loop with all 5 screens and accumulating work data | `powershell -NoProfile -File scripts\test.ps1` passes (all S1–S6 suites green); `powershell -NoProfile -File scripts\demo-s6.ps1` exits 0 with all 10 S6 exit proofs reported PASS; `MAP.md` matches actual files |

## Checkpoint Interfaces (cross-checkpoint contracts)

- **`S6.1 -> S6.2`:** `skills.service.save_skill(...)`, `propose_skill_version(...)`, `record_outcome(skill_id, worked: bool, note, actor)`, `set_skill_lock(skill_id, locked: bool, actor)`, `retire_skill(skill_id, actor)`; `skills.citations.record_citation(target_id, agent_id, session_id, note)`; `skills.duplicates.find_duplicate_flags(title, body, scope) -> list[DuplicateMatch]`.
- **`S6.2 -> S6.3`:** `inbox.router.get_mode() -> Literal['auto','manual']`, `set_mode(mode, actor)`; `submit_agent_write(kind, payload, actor) -> AppliedResult | QueuedProposal` (pipeline order `Auth/Scope -> Secret Guard -> Commander Lock -> Auto/Manual Router`; gates all agent saves/edits/archives/pins/unpins/skills; exempts handoffs, skill outcomes, `commander`, `importer`); `approve_proposal(proposal_id, actor, approve_unpinned: bool = False)` (re-checks lock/deleted state and marks invalidated items `stale`) / `reject_proposal(proposal_id, actor)` / `undo_auto_item(undo_id, actor)`.
- **`S6.3 -> S6.4`:** REST endpoints `/v1/skills`, `/v1/skills/{id}`, `/v1/skills/{id}/versions`, `/v1/skills/{id}/outcomes`, `/v1/skills/{id}/lock`, `/v1/skills/{id}/retire`, `/v1/inbox`, `/v1/inbox/{id}/approve`, `/v1/inbox/{id}/reject`, `/v1/learn`, `/v1/citations`, `/v1/settings/mode`; `recall.hot_context.build_hot_context(...)` now includes `skill_index` within its fixed cap share.
- **`S6.4 -> S6.6`:** Dashboard routes `/inbox`, `/skills`, and `/health-ui/mode` completing all 5 screens of `00-goal.md`.
- **`S6.5 -> S6.6`:** `skills.playbook.render_playbook(channel: Literal['mcp','opencode','web']) -> str`, exposed via MCP `instructions` and `yuzmemory playbook`.
- **`S6.6 -> S7`:** Matches locked `01-skeleton.md` `S6 -> S7` handoff verbatim: skills with outcomes, secret guard on skills/proposals, commander locks (blocking Auto, tidy, and explicit agent edits/archives on skills and memory rules), bounded lightweight skill index in hot context, Auto/Manual switch on Health (default Auto; Manual holds all agent saves except handoffs), Inbox timeline, Skills screen, playbook (including pinning and ID citation), proven OpenCode and web-agent CLI wiring, and accumulating work data.

## Coverage Verification Against Locked `01-skeleton.md` (Phase S6)

| Locked S6 Exit Proof Clause | Owning Checkpoint |
|---|---|
| Clean boot starts with Auto active on the Health screen | `S6.2`, `S6.4`, `S6.6` |
| Mock task run twice: Run 1 hits known problem & saves skill; Run 2 (different agent, new session) finds skill, cites ID, avoids problem | `S6.1`, `S6.3`, `S6.5`, `S6.6` |
| After failure report, agent proposes version 2 (live in Auto, waits in Manual) | `S6.1`, `S6.2`, `S6.3`, `S6.6` |
| Toggle Auto/Manual on Health: Auto goes live in Inbox learning timeline with undo; Manual holds learned items & plain/pinned saves (rejected never goes live) while handoff still goes live immediately | `S6.2`, `S6.4`, `S6.6` |
| Commander-locked skill and commander-locked memory rule both reject Auto edits and explicit agent edits or archives | `S6.1`, `S6.2`, `S6.4`, `S6.6` |
| Secret submitted inside a skill or Manual proposal is rejected | `S6.1`, `S6.2`, `S6.6` |
| Skills screen shows versions & worked/failed counts, locks/unlocks, retires with undo, and approves a new version in Manual | `S6.4`, `S6.6` |
| A duplicate is flagged | `S6.1`, `S6.2`, `S6.4`, `S6.6` |
| Fresh session opens with handoff and lightweight skill index (names + one-line triggers, not full steps) without a search, and a grown skill list stays bounded within its cap share without crowding out the handoff | `S6.3`, `S6.6` |
| Real client wiring proof passes: OpenCode live line (hot load + auto-recall + unprompted save) and scripted web-agent `yuzmemory` CLI line (hot load + save, proving command path) | `S6.5`, `S6.6` |
