# Agent Memory OS — Agent-Executable Build Plan

**Document type:** Product blueprint + phased implementation plan  
**Target environment:** Windows 10/11, local PC  
**Default workspace:** `C:\VSCODE\agent-memory-os`  
**Product name:** Agent Memory OS  
**Status:** Build specification; implementation has not started  
**Primary rule:** AI coding agents own implementation, testing, documentation, and maintenance. The human owner should only be asked to perform actions that genuinely require human authorization or physical/account access.

---

## 0. Mission

Build a standalone, local-first memory platform that lets multiple AI agents preserve, share, search, connect, update, and explain knowledge across projects and sessions.

The product is an **external long-term knowledge system for AI agents**, not another chatbot and not merely a conversation-history viewer.

### Final outcome

An authorized agent can:

1. Save useful facts, decisions, events, sources, and reusable procedures.
2. Retrieve relevant context from previous work, even when a different agent or model is used.
3. Understand relationships between projects, files, tools, decisions, errors, and entities.
4. Distinguish current facts from historical facts and superseded decisions.
5. Explain why a memory was retrieved and show its original evidence.
6. Update or correct knowledge without silently destroying history.
7. Share knowledge with other authorized agents while respecting project boundaries.

The human owner gets a web dashboard to inspect and control the system. Agents primarily interact through MCP tools and a documented local API.

### Non-goals for the first complete release

- Do not build a new LLM or train a foundation model.
- Do not build a general-purpose autonomous agent platform.
- Do not require cloud hosting, cloud database, or a paid API.
- Do not synchronize across PCs in the first release.
- Do not automatically execute arbitrary code, shell commands, or project changes from stored memories.
- Do not treat generated summaries or model guesses as verified facts.
- Do not make the dashboard the only way to access memory.

---

## 1. Product principles — do not violate these

1. **Local-first:** application services and canonical memory data run on the owner's PC. Bind network services to loopback (`127.0.0.1`) by default.
2. **Agent-independent:** no dependency on Codex, Claude Code, Cursor, OpenAI, Anthropic, or one particular model. Use standard interfaces and provider adapters.
3. **One canonical record:** PostgreSQL is the source of truth for application records, provenance, events, and memory lifecycle. Search indexes and graph representations are derived indexes/projections that can be rebuilt.
4. **Evidence before confidence:** each extracted fact must retain source references. A confidence score is not proof.
5. **History is not overwritten:** when a fact changes, preserve the old record and mark its validity/status appropriately.
6. **Scope isolation:** user-wide, project-specific, agent-specific, and explicitly shared memories must not leak across scopes.
7. **Human control:** the owner can inspect, edit, export, archive, and delete memories. Deletion must propagate to derived indexes.
8. **No silent cloud usage:** remote LLM or embedding providers must be opt-in, clearly disclosed, and configurable. Local mode must be supported.
9. **Small verified steps:** every phase ends with tests and a working checkpoint. Do not implement all features in one giant change.
10. **Recoverability:** backups, migrations, logs, and restore procedures are part of the product, not optional polish.

---

## 2. Recommended technical direction

Use this as the default unless the implementation agent finds a concrete incompatibility and records an Architecture Decision Record (ADR) explaining the alternative.

| Layer | Default | Responsibility |
|---|---|---|
| Web dashboard | React + TypeScript + Vite | Human-facing application |
| Backend/API | Python 3.11+ + FastAPI | Canonical memory operations and business logic |
| Agent integration | Official MCP Python SDK | MCP tools/resources for coding agents |
| Primary database | PostgreSQL | Canonical records, projects, sources, events, audit, skills |
| Vector index | pgvector | Semantic similarity retrieval |
| Keyword search | PostgreSQL full-text search | Exact terms and lexical retrieval |
| Knowledge graph | Graphiti + Neo4j | Entity relationships and temporal graph retrieval |
| Local model option | Ollama-compatible provider adapter | Local embedding and optional extraction/reasoning inference |
| Local infrastructure | Docker Compose | Repeatable database and graph services |
| Frontend tests | Playwright + component/unit tests | UI and end-to-end verification |
| Backend tests | pytest | Unit, integration, API, and MCP tests |

### Integration order matters

Do **not** add every dependency on day one.

- Start with PostgreSQL and the backend's canonical data model.
- Add core API and MCP memory operations.
- Add pgvector and PostgreSQL full-text retrieval.
- Add Graphiti/Neo4j behind a replaceable graph adapter.
- Add automated extraction and consolidation after the basic write/read path works.

This makes the first usable version testable before graph and LLM complexity are introduced.

### Model/provider policy

Create provider interfaces instead of hard-coding a model vendor:

- `EmbeddingProvider`
- `ExtractionProvider`
- `SummarizationProvider` (may share implementation with extraction provider)

Support a local provider configuration, preferably through Ollama where compatible. Also allow an optional OpenAI-compatible endpoint or other supported provider through configuration. At startup, show which providers are configured and whether they are local or remote.

Do not assume the PC can run a large local model. Check available RAM, disk space, GPU/VRAM where detectable, and model requirements. Do not automatically download multi-gigabyte models without reporting the size and obtaining authorization if the action is destructive, costly, or unusually large.

### Graph engine policy

Use Graphiti as the first graph integration candidate and Neo4j as the default documented backend. Keep all graph-specific code behind `GraphMemoryAdapter` so the core system does not depend directly on Graphiti data structures. Verify current official Graphiti compatibility and installation requirements at implementation time.

### Runtime ports

Choose configurable ports that avoid common conflicts with the owner's other development projects:

| Service | Default host address |
|---|---|
| Dashboard | `http://127.0.0.1:4173` |
| Backend API | `http://127.0.0.1:8300` |
| PostgreSQL | `127.0.0.1:54329` |
| Neo4j Browser | `http://127.0.0.1:7475` |
| Neo4j Bolt | `127.0.0.1:7688` |
| Ollama (external local service) | `http://127.0.0.1:11434` |

All ports must be configurable through environment variables. Container-to-container connections must use Docker service names and internal ports, not host-mapped ports.

---

## 3. Final system shape

```mermaid
flowchart TD
    A[Codex / Claude Code / Other MCP Agents] -->|MCP stdio or supported HTTP transport| B[MCP Server]
    C[Web Dashboard] -->|Local REST API| D[FastAPI Backend]
    B --> D
    D --> E[Memory Controller]
    E --> F[Canonical PostgreSQL]
    E --> G[Embedding + Full-text Retrieval]
    E --> H[Graph Adapter]
    H --> I[Graphiti + Neo4j]
    E --> J[Provider Adapters]
    J --> K[Ollama or Explicitly Enabled Remote Provider]
    F --> L[Outbox / Background Jobs]
    L --> G
    L --> H
```

### Responsibilities

- **Dashboard:** visualizes and administers memory; never owns business logic.
- **MCP server:** exposes safe, typed agent tools; delegates to the same service layer used by REST.
- **FastAPI backend:** owns validation, authorization, lifecycle rules, retrieval orchestration, and persistence.
- **Memory controller:** decides how to write, retrieve, update, reconcile, and consolidate.
- **PostgreSQL:** canonical source of truth.
- **pgvector + full-text:** derived retrieval indexes; rebuildable from canonical records.
- **Graphiti/Neo4j:** relationship and temporal graph projection; rebuildable or re-ingestable from canonical sources where supported.
- **Background worker:** handles embedding, graph ingestion, extraction, retries, and scheduled consolidation. It must not block core CRUD operations.
- **Provider adapters:** isolate model/embedding implementation from the rest of the application.

### Data consistency rule

Use a PostgreSQL outbox/job table for work that must happen after a canonical write. A memory save should first commit its canonical record and an outbox task in one database transaction. Background workers then create embeddings and graph projections. Failed indexing must be visible and retryable; it must not erase the canonical memory.

---

## 4. Memory model

The product has four logical memory types. They may share storage infrastructure, but their purpose and lifecycle must remain distinct.

| Type | Stores | Example |
|---|---|---|
| Semantic | Relatively stable facts, concepts, preferences, specifications | "Launcher uses Pixi for 2D rendering." |
| Episodic | What happened, when, by whom, and with what outcome | "Agent A fixed the asset-loading error on 2026-11-26." |
| Relational | Entities and connections, including temporal relationships | `Launcher --USES--> Pixi` |
| Procedural | Reusable instructions, workflows, troubleshooting steps, skills | "How to run and verify the local build." |

### Required metadata on memory records

At minimum, every record must support:

- Stable ID
- Memory type
- Content / structured payload
- Scope and project association
- Source/provenance reference
- Created and updated timestamps
- Valid-from and valid-until (when relevant)
- Status: active, superseded, archived, or deleted/tombstoned
- Confidence and importance (with documented meanings)
- Creator agent / source actor
- Tags and optional metadata
- Idempotency key for safe retrying
- Indexing status and last indexing error

Use a typed domain model and migrations. Do not create an unstructured `metadata` JSON field as a substitute for real, queryable columns. JSONB is acceptable for genuinely variable attributes.

### Provenance and source evidence

A memory should be traceable to one or more sources, such as:

- Conversation/session reference
- Agent task or tool execution
- File path plus content hash and relevant line/page reference
- URL or document reference
- User-confirmed statement
- Test result or build report

Store only the excerpt or metadata needed for traceability when appropriate. Do not silently ingest whole directories or secrets.

### Contradiction and time rules

- Never silently overwrite a conflicting fact.
- Compare scope, source authority, timestamps, and explicit user confirmation.
- Preserve prior records as historical/superseded where appropriate.
- Distinguish `recorded_at` from `valid_from` and `valid_until`.
- If the correct current value is uncertain, mark the conflict for review rather than guessing.
- The UI must show both the current fact and relevant history.

---

## 5. Final dashboard screens

Build one cohesive application with shared navigation, shared search, consistent design tokens, loading/empty/error states, and responsive layouts.

### 5.1 Overview / Command Center

- Total memories by type and status
- Active projects
- Connected/known agents and last-seen activity
- Recent memory writes and retrievals
- Background job health and indexing failures
- Storage/database health
- Consolidation activity
- Quick search and recent items

### 5.2 Knowledge Graph

- Interactive node/edge visualization
- Filter by project, entity type, relationship type, time range, and status
- Search and focus a node
- Expand neighboring nodes with a bounded depth/limit
- Node detail: facts, relationships, sources, timestamps, confidence
- Edge detail: relation type, evidence, validity period
- Avoid rendering the entire graph at once; use pagination, neighborhood expansion, and graph-size limits
- Provide a list/table alternative for accessibility and performance

### 5.3 Memory Explorer

- Search memories by phrase, semantic similarity, type, scope, project, source, date, status, importance, and confidence
- Inspect complete memory details and provenance
- Edit supported fields with audit history
- Mark superseded/archive/restore where valid
- Merge duplicates through an explicit review action
- Delete with derived-index cleanup
- Bulk operations must require clear confirmation

### 5.4 Timeline

- Chronological events and decisions
- Filters by project, agent, type, outcome, and date
- Before/after context for changed facts
- Links from events to related memories, entities, sources, and tasks

### 5.5 Projects and Scopes

- Create and manage project namespaces
- Define project-specific memory boundaries
- Show shared vs private memories
- Inspect which agents are allowed to read/write each scope
- Import/export a project's memory bundle

### 5.6 Skills Library

- Browse, search, create, edit, version, archive, and test procedural memories
- Store prerequisites, steps, expected output, failure recovery, and evidence of successful use
- Clearly distinguish a verified procedure from a suggested or unverified one
- Link skills to projects, tools, and related episodes

### 5.7 Agent Management

- Register known agent identities and labels
- Show last connection, last tool call, and memory activity
- Configure allowed scopes and tool permissions
- Revoke an agent's access
- Inspect per-agent audit history
- Never display secret tokens in plaintext after initial creation

### 5.8 Settings and Operations

- Provider configuration and local/remote status
- Embedding model and dimension metadata
- Database/graph connection health
- Port and runtime configuration
- Backup/export/restore controls
- Retention and consolidation policy
- Logs, job retries, and diagnostics
- Privacy and telemetry settings (telemetry off by default)

---

## 6. Agent-facing interface

The MCP server is a first-class product feature, not an optional add-on.

### Required MCP tools

Use stable, descriptive names and validate every input with typed schemas.

| Tool | Purpose | Safety behavior |
|---|---|---|
| `memory_search` | Hybrid search with filters | Read-only; returns citations/provenance |
| `memory_recall` | Assemble task-relevant context | Read-only; bounded result/context size |
| `memory_save` | Save a fact, event, decision, or observation | Require type, scope, source, and idempotency support |
| `memory_update` | Correct an existing memory | Preserve audit/history; do not overwrite silently |
| `memory_link` | Create a relationship between entities/memories | Validate entities, relation type, scope, and evidence |
| `memory_get_entity` | Get an entity and bounded neighborhood | Read-only; enforce scope and expansion limits |
| `memory_timeline` | Retrieve events in a time range | Read-only; filter by scope/project/agent |
| `memory_list` | List records with filters and pagination | Read-only; always paginate |
| `memory_save_skill` | Save/version a reusable procedure | Mark verification status and source episodes |
| `memory_get_skill` | Retrieve a procedure | Return prerequisites and verification status |
| `memory_archive` | Archive a memory | Soft archive with audit record |
| `memory_delete` | Delete a memory | Explicit destructive operation; permission required; clean derived indexes |
| `memory_health` | Check service and indexing health | No secrets in output |

### MCP tool response requirements

Responses should be compact and structured. For retrieved memories include:

- Memory ID
- Content
- Type
- Scope/project
- Status and relevant validity dates
- Confidence/importance when available
- Source references
- Why it matched (semantic, keyword, graph, filter, or combination)

Do not return huge raw conversation transcripts by default. Provide an explicit follow-up tool or source reference when the agent needs more evidence.

### Agent onboarding

Provide generated setup instructions for supported MCP hosts. Do not claim that one configuration works for every agent. Validate the actual host configuration with a smoke test for each supported host.

First targets:

1. Generic MCP stdio configuration.
2. Codex configuration.
3. Claude Code configuration.
4. A documented generic VS Code/Cursor-compatible setup where their current MCP support permits it.

The MCP process should start locally and communicate over stdio for desktop coding agents. If Streamable HTTP is added, bind to loopback and require an access token. Keep the official MCP SDK version and host configuration examples current by checking official docs at implementation time.

---

## 7. Proposed repository structure

Use a monorepo. Keep frontend, backend, infrastructure, contracts, documentation, and tests clearly separated.

```text
agent-memory-os/
├─ AGENTS.md
├─ README.md
├─ BUILD_PLAN.md
├─ CHANGELOG.md
├─ .gitignore
├─ .env.example
├─ apps/
│  └─ dashboard/
│     ├─ src/
│     │  ├─ app/
│     │  ├─ components/
│     │  ├─ features/
│     │  │  ├─ overview/
│     │  │  ├─ graph/
│     │  │  ├─ memories/
│     │  │  ├─ timeline/
│     │  │  ├─ projects/
│     │  │  ├─ skills/
│     │  │  ├─ agents/
│     │  │  └─ settings/
│     │  ├─ lib/
│     │  ├─ styles/
│     │  └─ test/
│     ├─ package.json
│     └─ vite.config.ts
├─ services/
│  └─ backend/
│     ├─ app/
│     │  ├─ api/
│     │  ├─ core/
│     │  ├─ domain/
│     │  ├─ services/
│     │  ├─ repositories/
│     │  ├─ memory/
│     │  │  ├─ semantic/
│     │  │  ├─ episodic/
│     │  │  ├─ relational/
│     │  │  └─ procedural/
│     │  ├─ retrieval/
│     │  ├─ providers/
│     │  ├─ graph/
│     │  ├─ workers/
│     │  ├─ mcp/
│     │  └─ main.py
│     ├─ migrations/
│     ├─ tests/
│     │  ├─ unit/
│     │  ├─ integration/
│     │  ├─ api/
│     │  └─ mcp/
│     ├─ pyproject.toml
│     └─ README.md
├─ infra/
│  ├─ docker-compose.yml
│  ├─ postgres/
│  ├─ neo4j/
│  └─ scripts/
├─ scripts/
│  ├─ doctor.ps1
│  ├─ setup.ps1
│  ├─ start.ps1
│  ├─ stop.ps1
│  ├─ test.ps1
│  ├─ backup.ps1
│  ├─ restore.ps1
│  └─ reset-dev.ps1
├─ docs/
│  ├─ PRODUCT_SPEC.md
│  ├─ ARCHITECTURE.md
│  ├─ DATA_MODEL.md
│  ├─ MCP_TOOLS.md
│  ├─ SECURITY.md
│  ├─ OPERATIONS.md
│  ├─ TEST_STRATEGY.md
│  ├─ STATUS.md
│  ├─ RUNBOOK.md
│  └─ decisions/
│     ├─ ADR-0001-local-first.md
│     └─ ADR-0002-canonical-postgres.md
├─ packages/
│  └─ contracts/
└─ data/                  # runtime data only; never commit database contents
```

Agents may adjust this structure if a framework requires it, but must update the architecture documentation and explain the reason. Never commit real user memory data, secrets, database volumes, model files, or local logs.

---

## 8. Build phases — zero to complete

**Execution rule:** complete phases in order. An agent may parallelize independent work only after defining file ownership and integration boundaries. Do not start a later phase while an earlier phase has failing acceptance tests.

### Phase 0 — Environment discovery and preflight

**Goal:** determine what the PC can support before installing or downloading large dependencies.

Agent tasks:

- Inspect Windows version, architecture, available disk space, RAM, CPU, GPU/VRAM where available.
- Check Git, Node.js, Python, Docker Desktop, WSL2, and PowerShell availability/version.
- Check whether proposed ports are already occupied.
- Check whether Ollama is installed and which models are already available.
- Do not print secrets or full environment variables.
- Do not install software requiring admin permission without authorization.
- Produce `docs/ENVIRONMENT_REPORT.md` with detected capabilities, missing prerequisites, port conflicts, and recommended local/remote model mode.

Exit criteria:

- Environment report exists.
- All missing prerequisites are classified as agent-installable, user-authorized, or unsupported.
- No unexplained installation or data changes were made.

### Phase 1 — Product contract, architecture, and repository scaffold

**Goal:** create the project skeleton and its operating rules.

Agent tasks:

- Create the repository at `C:\VSCODE\agent-memory-os` unless the owner has already selected another path.
- Create the folder structure above.
- Write root `AGENTS.md` with coding, testing, safety, and phase-execution rules.
- Write product spec, architecture, data model draft, security plan, test strategy, and status tracker.
- Add `.gitignore`, `.env.example`, README, and changelog.
- Initialize Git and make the first clean commit if Git is configured.
- Record technology versions based on official documentation checked on implementation date; pin dependencies.

Exit criteria:

- Repository is clean and opens in the chosen editor.
- Documentation agrees with the actual scaffold.
- No secrets or runtime data are tracked.

### Phase 2 — Local infrastructure and database foundation

**Goal:** start and stop local dependencies reliably.

Agent tasks:

- Create Docker Compose services for PostgreSQL with pgvector available, health checks, persistent named volumes, and loopback-only host binding.
- Add database migrations and a migration verification test.
- Create `.env.example` with safe defaults; never commit `.env`.
- Add `doctor.ps1`, `setup.ps1`, `start.ps1`, and `stop.ps1`.
- Make scripts idempotent and provide actionable error messages.
- Add database backup and restore smoke tests later in the phase.
- Do not add Neo4j until the graph phase.

Exit criteria:

- One documented command starts the database.
- One documented command stops services without deleting data.
- Data persists across stop/start.
- Migration from an empty database succeeds.
- A backup can be created and restored to a test database.

### Phase 3 — Core domain, storage, and REST API

**Goal:** make basic memory reliable before AI features.

Implement:

- Projects and scopes.
- Agent identities.
- Memory records and memory types.
- Source/provenance records.
- Episodes/events.
- Entities and relationships in canonical form.
- Skills/procedures and versions.
- Audit records.
- Background job/outbox records.
- CRUD and search-filter APIs with pagination.
- Schema migrations and data validation.

Requirements:

- Use typed request/response models.
- Put business rules in service/domain layers, not FastAPI route handlers.
- Use parameterized database access/ORM safely.
- Add idempotency support for agent writes.
- Include created/updated timestamps and actor identity.
- Use soft archive/status changes where history must remain.

Exit criteria:

- API can save, retrieve, update, archive, and list memories.
- Source references are preserved.
- Duplicate retries do not create duplicate records when the same idempotency key is used.
- Scope isolation tests pass.
- API documentation is generated and accurate.

### Phase 4 — Dashboard foundation and core screens

**Goal:** owner can operate the system without manually querying the database.

Implement:

- Shared layout, navigation, theme, error handling, and API client.
- Overview.
- Memory Explorer.
- Project/Scope Manager.
- Timeline.
- Skills Library.
- Agent Management.
- Settings/Diagnostics.
- Search and filters.
- Empty/loading/error states and confirmation dialogs.

The Graph screen may initially show graph integration status and a clear placeholder; do not fake graph data.

Exit criteria:

- All CRUD actions use the real backend.
- Refreshing the browser preserves data.
- No fake/demo data appears in production mode.
- Critical flows pass Playwright tests.
- Keyboard navigation and basic accessibility are checked.

### Phase 5 — MCP server and agent interoperability

**Goal:** a coding agent can save and recall information without using the dashboard.

Agent tasks:

- Implement MCP server with the official, currently supported Python SDK.
- Expose the required tools listed in Section 6.
- Reuse backend service functions; do not duplicate business logic in MCP handlers.
- Implement typed tool schemas, pagination, result limits, scope validation, and consistent errors.
- Provide a local stdio entry point suitable for desktop agent hosts.
- Add optional loopback-only Streamable HTTP only if needed and secured.
- Write setup examples for Codex and Claude Code based on their current official configuration formats.
- Add a test MCP client or harness that invokes every tool.

Exit criteria:

- A test agent can save a memory through MCP and retrieve it in a separate process/session.
- All tools return typed, bounded responses with provenance.
- Unauthorized scope access is rejected.
- Destructive tools cannot execute without the required permission.
- MCP smoke tests pass.

### Phase 6 — Hybrid retrieval v1

**Goal:** useful search that combines exact wording and meaning.

Implement:

- Embedding provider abstraction.
- pgvector indexing and model/dimension metadata.
- PostgreSQL full-text indexing.
- Filters for type, scope, project, status, date, source, and agent.
- Query routing for vector, keyword, and filter search.
- Deduplication and result merging.
- Explainable ranking metadata.
- Re-index/re-embed jobs when the embedding model changes.

Important:

- Never compare vectors generated by incompatible embedding models/dimensions.
- Store canonical text independently of its embedding.
- Embedding failures must be retryable and must not lose the memory.
- Keep search provider/model metadata with each index.

Exit criteria:

- Exact phrase, synonym/semantic, and filtered searches work.
- Search results include memory IDs and source evidence.
- Tests verify ranking behavior on a small curated dataset.
- Indexes can be rebuilt from canonical data.

### Phase 7 — Knowledge graph integration

**Goal:** add Graphify-style relationship exploration and graph retrieval.

Agent tasks:

- Verify current official Graphiti support, installation, graph backend, LLM/embedder configuration, and compatibility.
- Add Neo4j service to Docker Compose with persistent volume, health check, and loopback-only host ports.
- Implement `GraphMemoryAdapter` with tests.
- Ingest approved episodes/facts into Graphiti.
- Preserve canonical source IDs as graph metadata or references wherever supported.
- Implement bounded entity/neighbor/relationship queries.
- Add retry/reconciliation jobs for graph ingestion failures.
- Implement interactive Knowledge Graph UI using real backend data.
- Add list/table fallback for graph results.

Exit criteria:

- A project with test entities produces connected nodes and typed edges.
- Graph queries respect scope and project filters.
- Relationships expose their source evidence and time validity where available.
- Graph integration can be disabled without breaking core memory CRUD/search.
- Graph indexes can be rebuilt or reconciled from canonical records and source episodes.

### Phase 8 — Automated memory writing and extraction

**Goal:** convert agent activity into structured memory without saving every piece of noise.

Implement a controlled write pipeline:

1. Receive an explicit agent save or an opted-in ingestion event.
2. Classify candidate information: fact, decision, event, entity, relation, procedure, or non-memory.
3. Extract structured candidates with source references.
4. Validate scope, schema, provenance, and sensitivity policy.
5. Deduplicate against existing memories.
6. Detect contradictions and create reviewable proposals when uncertain.
7. Commit canonical records and outbox jobs.
8. Generate embeddings and graph projections asynchronously.

Requirements:

- Explicit user statements and agent observations must be distinguishable.
- Agent inference must not be labeled user-confirmed.
- Default behavior should favor fewer high-value memories over indiscriminate transcript ingestion.
- Never store credentials, API keys, passwords, or sensitive tokens as memories.
- Add configurable ingestion policies per project and agent.

Exit criteria:

- A controlled test session creates useful typed memories with provenance.
- Low-value chatter is rejected or left as episode-only according to policy.
- Contradictions are flagged instead of silently resolved.
- Every extracted item can be traced to its source.

### Phase 9 — Adaptive retrieval and context assembly

**Goal:** return the right memory subset for a task.

Implement:

- Query intent classification or deterministic routing first; LLM-based routing is optional and must have a fallback.
- Retrieval across semantic, episodic, relational, and procedural memories.
- Graph traversal with depth/node limits.
- Time-aware filters and current-vs-historical handling.
- Relevance ranking using configurable features such as query similarity, scope match, source authority, confidence, importance, and time relevance.
- Deduplication and contradiction warnings.
- Context budget/character/token limits.
- A compact reason for each returned memory.

Exit criteria:

- Project task, historical question, procedure question, and dependency question each select appropriate memory sources.
- Retrieval never crosses an unauthorized scope.
- Results fit configured limits and contain provenance.
- An agent can request a small context bundle instead of receiving an entire project archive.

### Phase 10 — Consolidation and procedural learning

**Goal:** keep long-term memory organized as it grows.

Implement:

- Duplicate detection and merge proposals.
- Repeated-event summarization while preserving original episodes.
- Fact supersession and temporal updates.
- Stale/low-value memory review policies.
- Skill extraction proposals from repeated successful episodes.
- Skill versioning, prerequisites, steps, expected outcomes, and failure recovery.
- Scheduled consolidation jobs with a manual run option.
- Dry-run mode showing proposed changes before applying them.

Safety rules:

- Do not automatically delete the only source of evidence.
- Do not promote a one-time success to a verified reusable procedure without adequate evidence/policy.
- Keep an audit record for consolidation actions.
- Provide rollback for merges and status changes where feasible.

Exit criteria:

- Repeated test episodes consolidate into a useful summary.
- The original events remain available.
- Skills show their evidence and verification status.
- Consolidation can run in dry-run mode and reports proposed changes.

### Phase 11 — Security, privacy, backups, and operational hardening

**Goal:** make the local service safe and maintainable.

Implement and verify:

- Loopback-only binding by default.
- CORS allowlist for the local dashboard only.
- Per-agent identity and scope permissions.
- Secrets only in ignored environment/config stores; redact logs.
- No secrets included in memory extraction or tool responses.
- Rate and result-size limits for API/MCP tools.
- Input validation and safe file/path handling.
- Audit logs for writes, updates, deletes, exports, and agent access.
- Backup and restore scripts with verification.
- Database migration and application upgrade procedure.
- Health checks and diagnosable logs.
- Retention/export/deletion behavior documented.
- No telemetry or external network calls by default except explicitly configured providers and package/model downloads initiated during setup.

Exit criteria:

- Backup restore test succeeds on a clean test volume.
- Unauthorized agents cannot read/write other scopes.
- Network scan confirms services are not exposed beyond loopback by default.
- Secrets are not present in Git, logs, error messages, or exported memory bundles.
- Fresh-start and upgrade procedures are documented and tested.

### Phase 12 — Final integration, packaging, and acceptance

**Goal:** deliver a complete, repeatable local product.

Implement:

- One-command startup and shutdown scripts.
- First-run setup/health check.
- Agent MCP setup guide and generated configuration snippets.
- Import/export for memory bundles.
- Backup/restore UI and scripts.
- Dashboard polish and consistent navigation.
- Complete error states and recovery instructions.
- Final architecture/runbook documentation.
- Versioned release and changelog.

Final acceptance scenario:

1. Start from a clean Windows environment with documented prerequisites.
2. Run the setup and start scripts.
3. Open the dashboard on the local address.
4. Connect Agent A through MCP.
5. Agent A saves a project fact, a decision, and an event with source references.
6. Close Agent A.
7. Connect Agent B through MCP.
8. Agent B recalls the facts and decision with provenance.
9. Ask a relationship question and verify graph retrieval.
10. Ask what changed historically and verify timeline retrieval.
11. Save and retrieve a skill.
12. Update a fact and verify that the old version remains historical.
13. Attempt cross-project access and verify rejection.
14. Restart all services and verify persistence.
15. Back up, restore into a clean test environment, and verify the same key memories are available.
16. Inspect logs and verify no credentials or unintended remote data transfer.

The release is complete only when this scenario passes and all critical test suites are green.

---

## 9. Definition of Done for every phase

A phase is not complete because code was generated. It is complete only when all relevant items below are satisfied:

- [ ] Implementation matches the phase scope.
- [ ] Automated tests were added or updated.
- [ ] Relevant tests were run and results recorded.
- [ ] Linting, formatting, and type checks pass.
- [ ] No known critical/high-severity issue is left unreported.
- [ ] Documentation reflects actual behavior.
- [ ] `docs/STATUS.md` has phase status, commit/hash if available, test results, and remaining issues.
- [ ] No secrets, personal data, runtime database files, or model weights were committed.
- [ ] A concise handoff note explains what changed and how to run/verify it.

Do not mark a phase complete if tests were skipped. Record `BLOCKED` or `PARTIAL` and explain exactly why.

---

## 10. Root `AGENTS.md` operating instructions

The implementation agent must create a root `AGENTS.md` containing these rules. Every agent working in the repository must read it before editing.

### Agent role

Act as the technical lead and implementation engineer for Agent Memory OS. The human owner is a non-specialist and relies on coding agents. Make sensible engineering decisions, explain them plainly, and execute the work rather than handing the owner a list of manual coding tasks.

### Required workflow

1. Read `AGENTS.md`, `BUILD_PLAN.md`, `docs/STATUS.md`, and relevant architecture docs before making changes.
2. Inspect the actual repository and environment. Do not assume files, versions, services, or tests exist.
3. Identify the current phase and its acceptance criteria.
4. Create a short implementation checklist for the current task.
5. Implement only the current phase or explicitly assigned subtask.
6. Run tests, lint, formatting, and type checks relevant to the change.
7. Fix failures caused by the change. Do not hide or weaken tests to get a green result.
8. Update docs and `docs/STATUS.md`.
9. Summarize changed files, commands run, test results, known limitations, and the next task.
10. Proceed to the next phase without requesting approval for routine, reversible engineering decisions, unless the owner explicitly requested a review gate.

### When to ask the owner

Ask only when an action genuinely requires the owner's decision or authorization, for example:

- An administrator/UAC approval or system restart is required.
- A third-party account, API key, or login is required.
- A large model download or significant disk usage requires approval.
- A destructive action could delete existing user data.
- Requirements conflict and no safe default exists.

Before asking, complete all independent work and provide one concise explanation with the exact action required and why. Never ask the owner to perform ordinary coding, file editing, debugging, or command execution that the agent can do.

### Do not

- Do not claim tests passed unless they were actually run.
- Do not invent test results, capabilities, or completed integrations.
- Do not replace a real feature with static mock data and call it complete.
- Do not change the canonical data model without a migration and documentation update.
- Do not introduce a new service/database/library without explaining the need in an ADR.
- Do not expose the API publicly or disable security checks to simplify development.
- Do not delete user data or reset volumes as a troubleshooting shortcut.
- Do not perform a large refactor unrelated to the current phase.
- Do not continue silently after a failing acceptance test; diagnose, fix, or mark blocked.

### Parallel-agent rules

Parallelize only independent tasks. Before delegating, specify:

- Exact files/directories owned by each agent
- Interfaces/contracts that must not change
- Tests each agent must run
- Integration owner

Only one agent may own database migrations/domain contracts at a time. The integration agent resolves conflicts and runs the full suite. Never allow two agents to independently redesign the same API or data model.

### Completion report template

```text
Phase/task:
Status: COMPLETE | PARTIAL | BLOCKED
Summary:
Files changed:
Commands run:
Tests and results:
Security/data impact:
Known limitations:
Next task:
Owner action required: NONE | [exact action]
```

---

## 11. Required scripts and expected behavior

The agent must provide PowerShell scripts with clear output, exit codes, and safe defaults:

| Script | Expected behavior |
|---|---|
| `doctor.ps1` | Inspect prerequisites, ports, services, disk, and configuration; no destructive changes |
| `setup.ps1` | Create local config and install project dependencies; safe to re-run |
| `start.ps1` | Start infrastructure and app services; show dashboard/API URLs |
| `stop.ps1` | Stop app and containers without deleting persistent data |
| `test.ps1` | Run backend, frontend, API, MCP, and relevant integration tests |
| `backup.ps1` | Create timestamped, verifiable backup outside disposable containers |
| `restore.ps1` | Restore to a selected target with explicit overwrite protection |
| `reset-dev.ps1` | Reset disposable development data only; require an explicit confirmation flag |

The owner should not need to remember Docker commands or database commands for normal usage.

---

## 12. Testing strategy

### Unit tests

- Memory validation and lifecycle
- Scope/permission evaluation
- Duplicate/idempotency behavior
- Conflict and temporal logic
- Ranking and result merging
- Provider adapter behavior with mocks
- Data redaction and secret filtering

### Integration tests

- PostgreSQL migrations and repositories
- pgvector embedding storage and search
- Outbox retries and indexing state
- Graph adapter ingestion/search
- Backup and restore
- Provider connectivity and timeout handling

### API tests

- CRUD and pagination
- Validation and error responses
- Scope isolation
- Authentication/agent identity
- Audit history

### MCP tests

- Every tool's input/output schema
- Read/write permissions
- Result bounds and pagination
- Error behavior when backend/database/provider is unavailable
- Separate-session persistence

### End-to-end tests

- Dashboard core flows
- Agent A writes, Agent B retrieves
- Historical fact update and retrieval
- Graph exploration and source inspection
- Skill creation and retrieval
- Backup/restore round trip

### Reliability tests

- Restart persistence
- Temporary database outage and recovery
- Graph service outage without losing canonical memory
- Embedding provider outage and retry
- Corrupt/invalid input handling
- Large result limits and pagination

---

## 13. First task to give the coding agent

Copy this prompt into the coding agent opened at `C:\VSCODE\agent-memory-os` (or the parent `C:\VSCODE` if the directory does not exist):

> You are the lead implementation agent for Agent Memory OS. Read this entire `AGENT_MEMORY_OS_BUILD_PLAN.md` before acting. Inspect the local Windows environment and repository. Your first assignment is Phase 0 and Phase 1 only: create the environment report, scaffold the repository, create the root `AGENTS.md`, create the required architecture/product/status documents, and establish the Git baseline. Do not implement later phases yet. Do not ask me to write code or run routine commands. Ask only for genuine permission blockers such as administrator approval, account credentials, a large model download, or destructive actions. Run the checks available to you, record actual results, and finish with the required completion report. Do not claim anything you did not verify.

After Phase 1 passes its exit criteria, the same implementation agent should continue with Phase 2, then work sequentially through the plan. Keep `docs/STATUS.md` current after every phase.

---

## 14. Current official references to verify during implementation

These are starting references, not substitutes for checking current installation guides and compatibility at implementation time:

- MCP Python SDK: https://py.sdk.modelcontextprotocol.io/ — official Python SDK; verify current stable release, transports, and server APIs.
- Graphiti: https://github.com/getzep/graphiti — verify current graph backends, provider integrations, and deployment requirements.
- pgvector: https://github.com/pgvector/pgvector — PostgreSQL vector extension and supported installation images.
- Ollama API: https://docs.ollama.com/api — verify local embedding and model API behavior.
- FastAPI: https://fastapi.tiangolo.com/ — backend framework documentation.
- Vite: https://vite.dev/ — frontend tooling documentation.
- PostgreSQL: https://www.postgresql.org/docs/ — database documentation.
- Neo4j: https://neo4j.com/docs/ — graph database documentation.

**Version policy:** do not blindly copy package versions from this document. Check official sources, select mutually compatible stable versions, pin them, and record the checked date in the repository.

---

## 15. Final release checklist

- [ ] Local-first startup works on the target Windows PC.
- [ ] Dashboard screens are connected to real backend data.
- [ ] PostgreSQL is the canonical source of truth.
- [ ] Vector and keyword retrieval work.
- [ ] Graphiti/Neo4j integration works and is replaceable.
- [ ] MCP tools work with at least two separate agent sessions/identities.
- [ ] Memory types and lifecycle work as designed.
- [ ] Provenance is visible and retrievable.
- [ ] Project and agent access boundaries are tested.
- [ ] Historical changes are preserved.
- [ ] Consolidation is auditable and has a dry-run mode.
- [ ] Skills preserve verification status and source episodes.
- [ ] Backup and restore are tested.
- [ ] Secrets and memory data are excluded from Git.
- [ ] Services bind to loopback by default.
- [ ] Setup, start, stop, test, backup, and restore scripts work.
- [ ] Documentation and troubleshooting guide match the shipped product.
- [ ] No critical acceptance test is failing.

**Definition of complete:** the owner can start Agent Memory OS locally, connect an authorized coding agent, have it save knowledge, close that agent, connect a different agent, retrieve the same relevant knowledge with evidence, inspect and control that knowledge in the dashboard, and restore it from backup after a clean restart.
