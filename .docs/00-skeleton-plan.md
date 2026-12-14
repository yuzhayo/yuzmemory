# YuzMemory — Autonomous Build Plan (v2)

*Product and phase outline · Sequential local build on Windows 10/11 · Single-repository build workspace `C:\Apps\yuzmemory`*

## 1. Planning files

This outline fixes phase scope, release lines and operating assumptions. The active v2 bundle is self-contained; the original v1 text is not an input.

| Planning file | Owns |
| --- | --- |
| `00-skeleton-plan.md` | Product scope, operating assumptions, phase roadmap and milestones |
| [Execution protocol](01-execution-protocol.md) | Build kickoff, plan freeze, task execution, evidence and resume |
| [Shared specifications](02-shared-specifications.md) | Common product, ownership, data and compatibility contracts |
| [Tasklist](03-tasklist.md) | P0–P13 in order, including tasks, checks, fallbacks, gates and handoffs |

### Changes from v1

| Area | v1 | v2 | Reason |
| --- | --- | --- | --- |
| Execution | Owner approvals and ask-the-owner rules | Written policy, fallbacks and automated gates | No human is involved |
| Review | Phase reports | Scripted gates plus a sequential same-agent self-audit | Completion claims must be machine-checkable |
| Shape | One sequence of 13 phases | 14 phases in four stop-safe release lines | An early stop still leaves a working product |
| Order | Dashboard before MCP | MCP before dashboard; dashboard before auto-writing | Agents are the primary users; auto-written memory must be inspectable |
| Graph | Graphiti and Neo4j by default | PostgreSQL-native default behind an adapter; Graphiti and Neo4j optional (X1) | One fewer heavy service and no implicit model calls on a resource-limited machine |
| Identity | Mentioned, no mechanism | Token and permission model settled before the domain (P3) | The schema depends on it |
| Secrets | Asserted late | Write-path guard in P3, extended in P9, verified in P12 | Cannot be bolted on at the end |
| Embeddings | Model and dimension metadata | Storage keyed by memory and model, with per-model indexes | Vector dimensions are fixed per index |
| Quality | Qualitative retrieval checks | Eval sets with recorded thresholds (P6, P9, P10) | Makes quality measurable |
| Environment | Port and RAM checks | Adds network probe, resumable cached downloads, infrastructure tiers, no-admin assumption | Unreliable link and nobody to approve elevation |

## 2. Operating assumptions (fixed for v2)

1. **No human in the loop except at BLOCKED, which is an explicit hand-off to the owner.** Agents follow written policy, resolve routine implementation choices and record consequential design changes in the existing ADR sequence. On BLOCKED the agent writes `docs/BLOCKED.md` (task id, cause, what was tried, smallest action needed from the owner, resume command) and stops. No build step depends on an owner review.
2. **Resolve blockers within scope.** Diagnose and repair the owning task, then use its written fallback. Preserve failed evidence. If a mandatory prerequisite remains unavailable, record PARTIAL/BLOCKED and stop dependent work; continue only explicitly independent work within the current phase. Never use destructive, elevated or risky actions to get unblocked.
3. **Gates replace reviews.** P0 has a bootstrap gate; the common `scripts/verify-phase.ps1` starts in P1. Each phase emits machine-readable results and the same agent runs its adversarial self-audit sequentially. Start dependent work only after the required phase has verified finalization. If a dependency is PARTIAL, leave dependent work unstarted and record it; independent work may continue under the written scope.
4. **Stop-safe releases.** Each completed G1–G4 release line leaves a usable, documented product. Earlier phase gates prove intermediate work, not a complete application. Preserve the last passed release while checking a later candidate.
5. **No administrator rights assumed.** Anything needing elevation uses a supported fallback. If no supported alternative works, report the affected prerequisite as blocked.
6. **Unreliable network assumed.** Downloads are resumable, checksum-verified and cached locally; setup is safe to re-run after an interruption; the runtime works fully offline once set up.
7. **Data safety.** Automated tests use isolated throwaway databases and compose project names and never touch real data volumes. Destructive scripts require explicit flags and refuse to run against non-test targets.
8. **Local-first.** Loopback binding only; remote LLM or embedding providers are used only through explicit configuration, never by default.
9. **Reference environment (measure in P0, do not hard-code).** Windows 10/11 with PowerShell, about 32 GB RAM, a consumer NVIDIA GPU with limited VRAM, and an unreliable internet link. Model sizes, service counts and memory budgets derive from P0 measurements.
10. **Source of implementation detail:** `02-shared-specifications.md` states the product, ownership and memory rules; each phase names its required scripts. The v1 checklist is unavailable; the 16-step G4 scenario is derived from this bundle.

## 3. Release lines and gates

| Release | Phases | Gate | What exists when the gate passes |
| --- | --- | --- | --- |
| v0.1 Core | P0-P6 | G1 | Agents save and recall memory across sessions through MCP with provenance, hybrid search, backup and restore |
| v0.2 Control | P7-P8 | G2 | Owner dashboard and relationship exploration |
| v0.3 Intelligence | P9-P11 | G3 | Controlled auto-extraction, adaptive context assembly, consolidation and skills |
| v1.0 | P12-P13 | G4 | Hardened, packaged, and the full acceptance scenario passes |
| Extensions | X1-X3 | own gates | Optional; never required for v1.0 |

Gates G1-G4 are automated acceptance scenarios, not human reviews. Each release line extends the previous scenario: cross-agent save and recall, history preservation, scope rejection, restart persistence, backup and restore round trip.

Two release profiles are supported: `hybrid` (default) and `keyword`. In P6, if hybrid thresholds are met, `profile_id` is `hybrid` and G1 tags `v0.1.0`; if hybrid is unavailable or misses hybrid thresholds while keyword-profile thresholds pass, `profile_id` is `keyword`, P6 still passes, G1 runs and tags `v0.1.0-keyword`, and P7+ proceed on the recorded profile. Security, scope isolation, backup/restore and deletion criteria are mandatory in both profiles. Hybrid may be qualified later with a new held-out group by re-running retrieval evals only. At G4, `v1.0.0` requires `hybrid`; on `keyword` the tag is `v1.0.0-keyword`. Optional generation/router models are separate. The full eligibility table is in `02-shared-specifications.md`.

## 4. Phase skeletons

Each entry gives the goal, key outputs, hard dependencies and the gate headline: the single claim the detailed success criteria must prove. P0–P7 in `03-tasklist.md` are authoritative; P8–P13 in `03-tasklist.md` are a draft reference whose binding scope is this section, expanded just-in-time as an ADR after the previous release gate passes. All phase development and tests run on owned test instances; the `main` database is touched only at release lines (`G1.M`, `G2.M`, `G3.M`, and G4).

### P0 — Preflight, Environment Probe and Autonomy Baseline

- **Goal:** Learn what this machine can run and settle infrastructure and model choices by rule, before any code or large download.
- **Key outputs:** `docs/ENVIRONMENT_REPORT.md` and machine-readable `env.json`; infrastructure tier ADR (container or native portable; WSL unavailable in this bundle); resource budget; network-quality probe and download policy; local-model mode sized to measured RAM and VRAM; `docs/AUTONOMY_POLICY.md` (what agents may do automatically, under which preconditions, and what is forbidden).
- **Depends on:** none
- **Gate headline:** The probe runs with no side effects, every missing prerequisite is classified (user-level installable, fallback available, unsupported), and each decision follows from recorded measurements.

### P1 — Repository Scaffold, Contracts and Verification Harness

- **Goal:** Create the monorepo, operating documents and the gate machinery every later phase relies on.
- **Key outputs:** monorepo layout; autonomous-mode root `AGENTS.md`; documentation set and first ADRs; pinned toolchain with lockfiles and a checked-on date; `scripts/test.ps1` and `scripts/verify-phase.ps1`; `docs/STATUS.md` plus machine-readable `docs/status.json`; secret scanning and `.gitignore`; contracts package and `evals/` conventions; Git baseline.
- **Depends on:** P0
- **Gate headline:** A fresh clone runs the full test and gate commands green on the empty scaffold, and no secrets or runtime data are tracked.

### P2 — Local Infrastructure and Database Foundation

- **Goal:** Start, stop, back up and restore PostgreSQL with pgvector reliably on the chosen tier and over a flaky network.
- **Key outputs:** database service on the selected tier (persistent storage, loopback only, health checks); migration framework and baseline migration; `doctor`, `setup`, `start`, `stop`, `backup` and `restore` scripts; resumable cached downloads with checksums; isolated test database; offline-start verification.
- **Depends on:** P1
- **Gate headline:** Data survives stop and start; migrations apply from empty; a backup restores into a scratch database with matching checksums; setup recovers from an interrupted download; startup works with the network disabled.

### P3 — Identity, Access Model and Canonical Domain

- **Goal:** Define who may do what, and the canonical data model, before any API or MCP surface exists.
- **Key outputs:** agent identity and token model (hashed at rest, issued once, revocable, rotatable) plus an owner credential for the dashboard; projects and scopes (user, project, agent, shared) with a permission evaluator; canonical schema and migrations (memories, sources, episodes, entities, relationships, skills and versions, audit, outbox, ingestion policies); lifecycle and temporal rules (status, validity, supersession, tombstones); idempotency; write-path secret guard; domain services.
- **Depends on:** P2
- **Gate headline:** Permission matrix, supersession, tombstone, idempotency and secret-guard tests pass, and no domain operation can leak across scopes.

### P4 — Service Layer and REST API

- **Goal:** Expose the domain through a typed, authenticated, paginated API with audit and background-job plumbing.
- **Key outputs:** thin FastAPI routes over services; auth middleware; pagination and bounds; error model; audit hooks; OpenAPI plus generated client types; outbox worker (claim, retry with backoff, visible failures); health endpoints.
- **Depends on:** P3
- **Gate headline:** Create, read, update, archive, supersede and list work; scope isolation holds through the API; retried writes are idempotent; a failing job is retried without losing the canonical record; the OpenAPI snapshot is current.

### P5 — MCP Server and Agent Interoperability

- **Goal:** An agent can save and recall memory without the dashboard.
- **Key outputs:** stdio MCP server (official SDK, pinned) as a thin client of the backend API, one token per agent; the 13 v1 tools with typed schemas, bounded outputs and provenance; search and recall start keyword-only and are upgraded behind the same contract in P6; retrieved memories returned as untrusted data (prompt-injection defense); MCP test harness; generated host configs with smoke tests for generic stdio, Codex and Claude Code.
- **Depends on:** P4
- **Gate headline:** Agent process A saves and a separate process B with a different identity retrieves with provenance; unauthorized scope and destructive calls are rejected; tool schemas are snapshot-tested; a clear error is returned when the backend is down.

### P6 — Hybrid Retrieval v1 and Evaluation Set

- **Goal:** Search that combines exact wording and meaning, with measurable quality.
- **Key outputs:** provider interfaces and adapters (Ollama-compatible local default, optional OpenAI-compatible, remote only by explicit configuration); embedding storage keyed by memory and model with per-model indexes; PostgreSQL full-text search; rank fusion, filters, deduplication and explain-why metadata; re-embed and re-index jobs; golden retrieval eval set with recorded thresholds; graceful degradation to keyword search.
- **Depends on:** P5
- **Gate headline:** Eval thresholds are met; indexes rebuild from canonical data with the same results; a provider outage loses no memory and keyword search keeps working; vectors from different models are never compared.

**Gate G1 (v0.1 Core).** Automated scenario plus release-line main verification (`G1.M`: owner bootstrap, verified backup, forward migration, read-only smoke, prior component state restored): agent A saves a fact, a decision and an event through MCP; agent B in a separate process recalls them with provenance; a fact is updated and the old version stays historical; cross-project access is rejected; services restart with data intact; a backup restores into a clean test environment. Tag `v0.1.0` (`hybrid`) or `v0.1.0-keyword` (`keyword`).

### P7 — Dashboard Core

- **Goal:** The owner can inspect and control memory without touching the database. This exists before any auto-writing (P9).
- **Key outputs:** app shell and contract-generated API client; Overview, Memory Explorer (search, filter, edit, archive, supersede, delete, provenance), Timeline, Projects and Scopes, Agent Management (tokens shown once, revocation), Settings and Operations (provider status, health, jobs, backup, telemetry off); loading, empty and error states; confirmations; accessibility basics. The Graph and Skills screens ship with their backends (P8, P11).
- **Depends on:** P6
- **Gate headline:** Playwright critical flows pass against the real backend; keyboard and automated accessibility checks pass; deleting in the UI removes derived-index entries; no demo data in production mode.

### P8 — Graph Exploration (PostgreSQL-native)

- **Goal:** Relationship and temporal exploration without a separate graph database.
- **Key outputs:** `GraphMemoryAdapter` interface with a contract test suite; PostgreSQL implementation (bounded recursive traversal, temporal filters, evidence links); deterministic entity resolution (normalized names and aliases); `memory_link` and `memory_get_entity` on the graph service; Knowledge Graph screen with bounded expansion and a table fallback.
- **Depends on:** P7
- **Gate headline:** A seeded project returns the expected entities, typed edges, evidence and validity periods; depth and node limits are enforced; scope filters hold; request-local graph projections reflect canonical changes and restart without a persisted second graph.

**Gate G2 (v0.2 Control).** The G1 scenario re-run, plus `G2.M` (release-line main migration/smoke), the owner flows in the dashboard against the real backend and a relationship question answered from the graph with evidence. Tag `v0.2.0` (`hybrid`) or `v0.2.0-keyword` (`keyword`).

### P9 — Controlled Extraction and Write Pipeline

- **Goal:** Turn explicitly submitted, opted-in events into structured memory without noise; ordinary explicit saves retain their synchronous contract.
- **Key outputs:** staged pipeline (classify, extract, validate, secret and sensitivity check, deduplicate, detect contradiction, commit with outbox); provenance classes that keep user-stated, agent-observed and inferred apart; per-project and per-agent ingestion policies; extraction provider with a deterministic rule-based fallback when no model is available; proposals queue (pending proposals never block agents, and retrieval flags unresolved conflicts); extraction eval set.
- **Depends on:** P8
- **Gate headline:** Controlled sessions yield typed, traceable memories; chatter is rejected or kept episode-only per policy; contradictions become proposals, never silent overwrites; an adversarial corpus produces zero stored credentials.

### P10 — Adaptive Recall and Context Assembly

- **Goal:** Return the right small bundle for a task.
- **Key outputs:** deterministic intent routing (project task, history, procedure, dependency, entity) with optional model routing and a fallback; blended retrieval across semantic, episodic, relational and procedural sources; current-versus-historical handling; configurable ranking features; context budget packing; per-item reasons; contradiction warnings; upgraded `memory_recall`; routing eval set.
- **Depends on:** P9
- **Gate headline:** Each intent selects the expected sources; scope is never crossed; bundles fit the budget with provenance; adaptive recall meets the frozen baseline and validation-selected single-source comparisons on held-out tasks.

### P11 — Consolidation and Procedural Learning

- **Goal:** Keep memory organized as it grows and capture reusable procedures with evidence.
- **Key outputs:** duplicate detection and merge proposals; repeated-event summaries that preserve originals; supersession sweeps and stale-memory policies; skill extraction proposals, versioning, verification status and evidence; dry-run, audit and rollback; scheduler plus manual run; Skills Library screen; final `memory_save_skill` and `memory_get_skill`.
- **Depends on:** P10
- **Gate headline:** A dry run mutates nothing (logical database and sequence checksums unchanged); applying keeps originals and is reversibly guarded; verification needs an owner review with at least two independent eligible successes; every persisted action is audited.

**Gate G3 (v0.3 Intelligence).** The G2 scenario re-run, plus `G3.M` (release-line main migration/smoke), a controlled session that auto-extracts typed memories, adaptive recall that returns a bounded bundle, consolidation dry run and apply behaving as specified, and a skill saved and retrieved with its evidence. Tag `v0.3.0` (`hybrid`) or `v0.3.0-keyword` (`keyword`).

### P12 — Hardening, Security and Reliability Verification

- **Goal:** Prove the safety, privacy and recovery claims already built in.
- **Key outputs:** authorization matrix fuzzing and injection fixtures (including prompt injection through stored memory); path-traversal and secret-leak checks across logs, errors and exports; loopback exposure scan; CORS allowlist, rate and size limits; fault-injection tests (database outage, provider outage, worker crash mid-job, disk full, interrupted backup); upgrade rehearsal with data; retention, export and deletion documentation.
- **Depends on:** P11
- **Gate headline:** All security and fault-injection suites are green; the exposure scan shows loopback only; no secrets appear in logs, exports or Git; a clean-volume restore and an N to N+1 upgrade preserve data.

### P13 — Packaging and Final Acceptance

- **Goal:** A repeatable one-command product and the end-to-end acceptance scenario.
- **Key outputs:** one-command setup, start and stop with a first-run self-check; verified MCP onboarding snippets per host; memory bundle import and export; backup and restore-to-copy dashboard controls; final architecture, runbook and troubleshooting docs; the 16-step acceptance scenario derived from this bundle; a local bootstrap package, version tags and changelog.
- **Depends on:** P12
- **Gate headline (G4):** The acceptance script passes from a clean state, every suite is green, and `v1.0.0` (`hybrid`) or `v1.0.0-keyword` (`keyword`) is tagged.

### Extensions (outside the v1.0 critical path)

- **X1 Graphiti and Neo4j adapter:** optional and off by default; must pass the P8 adapter contract suite; reconciliation jobs; resource-budget check; never implicitly uses a cloud model. Runs only after G4 and only if the resource budget allows.
- **X2 Streamable HTTP MCP transport:** loopback only, token authenticated.
- **X3 Additional MCP hosts:** Cursor, VS Code and others, each with a smoke test.
- **Out of scope for this revision:** multi-PC sync and hosting.

### Decisions resolved by the detailed tasks

- P0 ranks installed container infrastructure and native portable PostgreSQL; P2 qualifies them independently. WSL is unavailable in this bundle.
- Default local embedding model and vector dimension: chosen from the P0 resource budget, specified in P6.
- How the dashboard authenticates the owner to the API: specified in P3.
- MCP is a separate runtime and thin REST client, as specified in P5; it has no direct database access.
- Numeric thresholds for downloads, eval recall and performance budgets: set in the detailed phases and recorded in the gate configuration.
