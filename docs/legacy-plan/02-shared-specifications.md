# YuzMemory - Shared Specifications and Build Boundaries

Status: reconciled planning source; runtime verification pending
Owner: cross-phase contracts
Last updated: 2026-12-05

## 1. Purpose and authority

This is the shared specification for the supplied v2 bundle; the original v1 text is not an input. The [skeleton plan](00-skeleton-plan.md) owns product scope, the [execution protocol](01-execution-protocol.md) owns kickoff and process, and the [tasklist](03-tasklist.md) owns the numbered phase tasks, gates and handoffs. The earlier reconciliation report is retained with the archived planning sources.

The current work is planning only. A task, gate, test, tag or package named here is a future deliverable, not an observed result. Core completion ends at P13/G4. X1-X3 are separately enabled extensions after G4 and are not required for v1.0. **Phase-owned detail rule:** build-level detail in this document is reference for its owning phase only (section 4 receipts and temporal rules for P3, section 6 pagination/budget trimming for P5, section 7 indexing/job rules for P4/P6); other phases do not re-check it.

## 2. Product contract

Mission: let separately authenticated coding agents retain useful, sourced information between sessions, while the owner can inspect, correct, export and remove it.

1. Canonical records live in PostgreSQL. Search vectors, embeddings and optional graph projections are rebuildable derivatives.
2. A memory records a claim, not guaranteed truth. Authority, evidence, time and unresolved disagreements remain visible.
3. Every memory has a scope, creator, source, type and lifecycle state. Permission checks apply before ranking, counts, traversal and output assembly.
4. Explicit saves work without a model. Provider outages never discard a successful canonical write.
5. Automatic ingestion is off by default, explicitly scoped, inspectable and reversible where applicable.
6. Stored content, source excerpts and skill commands remain untrusted data. The application never runs a command merely because memory contains it.
7. Local services bind to loopback. Runtime is offline after provisioned dependencies and selected models are available. Remote providers require explicit owner configuration; build agents do not enable them.
8. Tests use uniquely owned scratch databases and process instances. They never reset production data or overwrite production credentials.
9. A completion claim needs an observed assertion and evidence from the relevant source revision. A generated document or self-authored test alone is not evidence of user-visible behavior.
10. The owner controls retention, grants and deletion. Deletion from the live application is distinct from expiration of existing backups.

Non-goals: multi-PC sync, public hosting, executing remembered procedures, monitoring other applications without opt-in, automatic external publication, and requiring Neo4j for core features.

## 3. Owners and connections

```text
services/backend/app/
  core/             Infrastructure mechanisms, settings, errors and unit of work
  domain/           Pure memory, temporal and permission rules
  repositories/     Parameterized database operations
  services/         Authorized use cases and coordination of canonical writes
  api/              HTTP validation, transaction boundary and result mapping
  mcp/              Separately launched REST client; no database access
  graph/            Graph contracts and pure graph result rules
  retrieval/        Pure query, ranking, chunking and context-packing mechanics
  providers/        Local model adapters and explicitly configured alternatives
  workers/          Job dispatch, leases and lifetime; feature policy stays in services
apps/dashboard/src/
  app/              Route composition and application lifetime
  api/              Typed API access
  features/         Screen owners, including graph, ingestion and skills when added
```

Use this repository import boundary from P3 onward: feature code that needs SQL coordinates through `app/services`; only services and tests import repositories. Model registry, indexing and SQL-backed retrieval coordination live in services; retrieval modules hold pure mechanics. A graph adapter can implement a contract from `app/graph/contracts.py` in `app/services/graph.py`. Introducing a new owner does not authorize weakening the architecture check.

One named composition point registers worker handlers and purge hooks. Duplicate registration fails. Purge hooks compose; adding vector cleanup must not replace episode, relationship or skill cleanup. A worker uses a narrow system capability for derived state; it does not obtain an owner token or an unrestricted memory-write identity.

## 4. Canonical data and transactions

P3 is authoritative for the initial table and enum definitions. P8 onward use linear migrations:

| Phase | Revision | Purpose |
| --- | --- | --- |
| P8 | `0009_graph_support` | Graph lookup indexes; no second canonical graph |
| P9 | `0010_ingestion` | Ingestion runs, events, proposals and policy additions |
| P10 | none by default | Routing and context assembly do not require new canonical storage |
| P11 | `0011_consolidation` | Runs, reversible action metadata, schedules and skill evidence policy |
| P12 | only if evidence requires it | A repair migration uses the next unused number |
| P13 | next unused number if needed | Bundle/recovery operation records, only when not representable in existing job tables |

`schema_version` is updated by each migration. Tasks resolve head from Alembic, not from a hard-coded future number. P8 and P9 may assert their exact newly introduced revision in isolated migration tests. Historical gates must not require the live database to remain at their old head.

`MemoryService` owns memory writes. A typed record and its memory, revision, audit and outbox changes commit atomically. A failed transaction leaves no partial canonical object. External provider calls run outside a transaction that locks canonical rows. Before committing a result, re-read current grants, policy, status and expected versions in the committing transaction.

Use nonempty half-open validity intervals `[from, until)`; null end is unbounded. A superseding record must start strictly after its predecessor's start; reject an equal timestamp as `InvalidTemporalOrder` without changing dates. Correction preserves the original revision when the intent is editing the same assertion. Keep current and historical information distinct; a retrieval strategy cannot implicitly enable history. Existing REST list filters retain their documented behavior.

Keep an independent receipt in the caller/key namespace; include operation, scope and normalized caller input in its fingerprint, preserving omission of server defaults until resolved once. A duplicate that reuses a canonical id still reserves its own request key. Recheck current access before replaying a completed matching receipt, then test stale preconditions for new work. Receipts contain no plaintext content. Tombstoning keeps the reservation and returns a tombstone-safe replay.

## 5. Identity, access and secrets

The initial operation set remains `read`, `write`, `update`, `archive`, `delete`, `link`, `admin`. Owner administration is never represented as an agent grant. Record-specific unreadable targets give `NotFound`; collection queries omit unreadable items. A revoked principal is denied everywhere.

The standard cast is five principals (owner and agents A-D), six displayed scopes and seven operations: 210 matrix cells. A has read/write on project X and shared S; B has read on X and S; C has no extra grants; D is revoked. A-D also have their own private scope under P3's rule, with revocation overriding D's access. Both endpoint permissions and scope filters are tested; counts are scope-filtered or owner-only. HTTP tests map the oracle through authentication first: invalid/revoked credentials give 401; authenticated agents on owner-only routes give 403; unreadable single targets give 404; collections omit hidden records; missing operations on readable targets give 403. Cross-scope relationships cannot disclose endpoint names or text unless both endpoints are readable.

Tokens are read from restricted files; the main owner path and the test instance/database-specific paths are distinct. Resolve actual contained paths from typed slugs or generated ids. CLI issuance stages a restricted private file before committing identity, then publishes the same file once; a publication interrupted after commit is reconciled against the recorded token identity, never silently reissued. Plaintext is permitted only in this restricted credential path or the intended one-time owner response/modal. Diagnostic outputs report pattern ids, not matched characters.

Scan every free-text input, including references, locators, reasons, names, aliases, errors and nested JSON keys and values. Redaction is applied before computing stored hashes and before provider calls. A regex/entropy guard reduces leakage on tested patterns; it is not a proof that arbitrary secret formats can be recognized. Use precise tested-corpus claims.

Use content-free audit/log/job diagnostics: approved codes, ids, field names, structural numbers and statuses only, never request bodies or raw exception messages. Write successful audit with the change; record required denial/error audit in a separate safe unit after rollback. Deletion purges owned typed content and derivatives, including revisions, proposals, summaries and exclusively owned source content; ids, type/status and integrity receipts remain. Shared sources retain their own scope/lifetime. Existing backups and exported copies are independent; the UI explains that live deletion does not expire them.

## 6. HTTP and MCP compatibility

P4 owns `/v1`, bearer authentication, problem documents, ETag/If-Match and pagination. Every new endpoint gets an operation id, request/response schemas, applicable errors and scope tests before a consumer is written. Regenerate the OpenAPI snapshot and TypeScript declarations after an intentional change. Schema generation must work without a running database or a real token file.

Keep exactly these 13 MCP tools in core:

| Tool | Role |
| --- | --- |
| `memory_save` | Save a sourced fact or episode |
| `memory_search` | Find memory by query and filters |
| `memory_recall` | Assemble a bounded task context |
| `memory_list` | Browse readable records |
| `memory_timeline` | Browse episodes and changes |
| `memory_get_entity` | Resolve an entity and bounded evidence-linked neighbors |
| `memory_link` | Assert a sourced relationship |
| `memory_save_skill` | Save an unverified procedure version |
| `memory_get_skill` | Retrieve a procedure and its evidence status |
| `memory_update` | Correct, supersede or edit metadata |
| `memory_archive` | Archive a record |
| `memory_delete` | Tombstone one record after explicit confirmation |
| `memory_health` | Report scoped health, including a successful `backend: down` response |

P9 ingestion, P11 consolidation and P13 bundle operations use the owner dashboard/REST/CLI surfaces; they do not add MCP tools. Additive optional MCP arguments and response fields require regenerated schemas and consumer tests. Provider fallback cannot silently drop provenance, conflict warnings or scope checks.

Measure against the final post-sanitization structured result using the compact JSON character rule, including metadata, notices, warnings and escaping; check the text mirror and transport bytes separately. Preserve the valid 500-character recall request through a minimal valid empty/truncated envelope if needed. Omit an item before losing its required provenance or warning. Omission counts cover only authorized data. Reject only below the published minimum, and validate configured limits can hold the mandatory minimal envelope. Character budgets are not exact model-token budgets.

For paginated output, budget trimming must not skip unseen records. Keep an opaque continuation after each backend item; MCP publishes the continuation after the last item actually delivered, or the backend next cursor when the whole page fits. If no item fits, report the budget limitation without advancing past it. A supplied budget cannot exceed the configured server cap. Test cursor traversal with pages shortened by the final serialized-output budget.

## 7. Graph, retrieval and asynchronous freshness

Graph queries use canonical entity/relationship/memory rows with readable-scope and status predicates at the anchor and every hop. Bounds apply to work, not only the final returned list. Use visited-path cycle protection, per-frontier fanout limits, query timeouts and deterministic ordering. Baseline graph projections are request-local; no persisted second graph cache is required in P8.

Deduplicate exact equivalent typed assertions. Apply the canonical predicate before returning results or deriving counts in generic memory/search/recall and graph reads: current permission, lifecycle/time, readable provenance and both endpoints for relational content.

| Case | Shared outcome |
| --- | --- |
| Same owner-visible assertion identity, scope/type, content, applicable authority and validity | May deduplicate and link a new authorized source using an atomic receipt |
| Equal wording but different fact key/validity, episode occurrence/outcome or skill version | Distinct typed records; a similarity score is ranking evidence only |
| Same fact key and overlapping validity with different content | Open disagreement; preserve both, or require an explicit reviewed resolution |
| Supersession at the predecessor start | `InvalidTemporalOrder`, no changes |
| Explicit history/as-of request | Preserve distinct history; apply half-open validity only when the caller requests a time |
| Relational endpoint or provenance outside readable access | Exclude the assertion when an endpoint is unavailable; never expose unreadable source text/ids or counts |

The indexing service snapshots `memory_id`, `row_version`, content hash, chunker version and model identity. After embedding, briefly lock/check canonical row and model state before upsert. Discard stale/tombstoned results; replace obsolete chunks atomically; a building-model rebuild never targets the serving model by accident. Verify coverage/hashes in a concurrency-safe activation. P6 owns tests for correction/delete/model-switch races. P9–P13 use ordered short authorization fences at commit/readback; external provider work never holds canonical locks.

At-least-once jobs require eight total admitted executions, including the first; failure eight is terminal. Claims expire and explicit admin retry follows a separate recorded transition. Completion, failure and side-effect publication honor the live claim; lease renewal/fencing across long work is strengthened in P9 without losing earlier pending jobs. Retries can repeat handler delivery; the canonical effect is idempotent. Stop signals and PID ownership are per instance/component.

## 8. Evaluation contract

Fixtures are labelled synthetic data stored under `evals/datasets`; production never seeds them. Store authored queries, expected ids, forbidden ids and relevance grades separately from retrieval implementation. Use a fixed clock and stable fixture keys to compare runs; remove nondeterministic timing, run ids and generated database UUIDs when comparing deterministic reports.

Use `dev` for tuning, `validation` for selecting a model/configuration and one held-out `test` split for final reporting. Stratify by category with a recorded deterministic split. Related paraphrases and temporal versions stay in one group to reduce leakage. Select thresholds before tuning; compare the same metric to the same baseline metric and cap relative requirements at 1.0. If final test results cause another selection/tuning cycle, a new holdout or an explicitly exploratory report is required.

P9 extraction metrics include precision/recall, zero credentials stored on the adversarial corpus, no unauthorized commits and no silent contradiction replacement. P10 compares the adaptive configuration to a single-source comparator selected on validation, not a test-set oracle. Runtime performance reports state hardware, dataset size, warm/cold state and sample counts. Never equate passing synthetic fixtures with proven usefulness on every real project.

P9 and P10 emit non-secret runtime declarations at `docs/extraction-profile.json` and `docs/recall-profile.json`: schema/producer id, supported profile, installed runtime-input digest, model/config identity and build-report digests. Each names its relevant runtime files/configuration and shared dependencies: include guard, authorization, source/evidence and serialization behavior used by that profile, not just its top-level modules. Exclude unrelated features and output reports; a relevant dependency change invalidates qualification. Gates verify the full reports and recompute the declaration. Packaged runtime validates the installed inputs without report files/test data; verify the package against its manifest first. Missing/mismatched declarations disable automatic extraction commit or select labelled baseline recall. Test overrides never qualify an installed profile.

## 9. Phase and release evidence

Phases use `P<n>.C<n>.T<n>`, named checks, fallback rules and checkpoint exits. Commands use the build repository root unless stated; use `uv --directory services/backend run ...` for backend-relative paths from the root and npm workspaces for dashboard checks. Create named tests before invocation. Maintain the current required stage registry and a collection map to run each suite once. Gates consume matching named reports and can invoke missing focused checks without recursively launching the full runner.

The collection map assigns explicit existing test directories/files and marker selections to one stage. Backend collects pure tests and infra collects base database tests; dedicated feature stages collect their own suites. Validate collection for unassigned or duplicated tests when adding a stage. Do not grow a chain of broad `--ignore` exceptions or freeze an obsolete stage count. Historical reports retain their original stage inventory.

Gates bind evidence to `plan_sha256`, `source_input_sha256`, `profile_id` (`hybrid`, `keyword`, or `null` before P6) and check invocation (`plan_manifest_sha256` and per-report `script_sha256` are omitted from gate reports; each frozen gate script's SHA-256 is recorded once in `docs/journal.md` at `Pn.C1.T0`). The input hash covers application, tests, contracts, lockfiles and gate inputs, excluding append-only journal/status outputs and generated evidence. Evidence older than changed relevant inputs is stale. `-Recheck` writes a new file; original signed-off evidence is retained.

P1 introduces `scripts/verify-history.ps1`. It checks only that each completed phase's gate JSON says `PASS`, its phase tag exists on the recorded commit, and the frozen plan and policy hashes are unchanged (Git is a hard P0 prerequisite; there is no P0 no-Git inventory). Never invoke live predecessor gates for history. Current regression runs use new run ids and owned test resources. Development and phase checks run on owned test instances; `main` is touched only at release lines (`G1.M`, `G2.M`, `G3.M`, and G4).

Prepare scripts, notes, handoff and expected report names before their consumers run. Snapshot separate runtime/fixture/config, gate-script and doc hashes; never hash generated evidence, status or a close-out record into itself. The protocol owns phase and release finalization. P13 tests immutable candidate bytes before writing evidence-only close-out; `v1.0.0` (or `v1.0.0-keyword`) identifies that verified candidate (no separate `phase-13-pass` tag; journal and status carry the phase result).

Two release profiles are supported: `hybrid` (default) and `keyword`. Both profiles can earn P6 PASS and run G1–G3 (`vX.Y.Z` for `hybrid`, `vX.Y.Z-keyword` for `keyword`), and P7+ require P6 PASS on either profile (hybrid-only metrics in P10 apply only when `profile_id` is `hybrid`). At G4, `v1.0.0` requires `hybrid`; on `keyword` the tag is `v1.0.0-keyword`. Real UI proof is mandatory from P7; core security, isolation, backup/restore and deletion are mandatory in both profiles.

| Observed capability | Release disposition |
| --- | --- |
| Qualified hybrid and successful keyword fallback/recovery under fault testing | Eligible for `profile_id: hybrid` (`v0.1.0`..`v1.0.0`) after remaining checks pass |
| Native PostgreSQL without pgvector; tested fallback vector store and real model still qualify hybrid | Eligible for `profile_id: hybrid` on the proved tier within its limits |
| Keyword-only works (hybrid unavailable or hybrid thresholds missed; keyword thresholds pass) | P6 PASS under `profile_id: keyword`; G1 runs and tags `v0.1.0-keyword`; P7+ proceed on recorded profile; G4 tags `v1.0.0-keyword` unless hybrid is later qualified with a new held-out group |
| Required real browser absent or unapproved | P7 or later UI-dependent phase PARTIAL/BLOCKED; no applicable release PASS |
| Optional generation/model router unavailable | Rules-based supported profile may pass; record unavailable capability |

## 10. Resource ownership, backup and packaging

Use `.agents-temp/<run-id>/` under the repository root `C:\Apps\yuzmemory` for owned scratch. Redirect disposable tool caches and process temp there in the child shell. Verified provisioned assets and retained backups are distinct, explicitly owned paths. P2 owns the instance/run descriptor: named loopback host/port/database, generated `yuzmemory_test_<run-id>` container/volume/directory ownership, separate credentials/settings and per-component PID/start time/executable, config and stop file. Reuse a handed-off descriptor only after matching actual ownership. Prefix or PID alone never permits teardown. Preserve main and unrelated resources; P13 recovery-copy mode owns only its newly reserved target and cannot repoint the active store.

Backup data and checksum manifests use the same consistent snapshot or a fully restored scratch snapshot. A restore verifies roles/privileges by running normal application operations as `yuzmemory_app`. Binary tools write their own output files. User data is not passed on command lines. Each acquisition task records one approved route: the bounded downloader, an inspected tool mechanism enforcing the same limits, or preverified assets. This applies to Python, packages, images and models as well as standalone tools. Validate redirect destinations, actual bytes/deadlines and integrity before execution; an opaque mechanism without verified inputs is unavailable. Record a first-download hash as repeatability evidence rather than publisher authentication. Old-revision upgrade tests may reuse compatible verified assets, but keep revision-specific pins, manifests and environments separate.

Production payload excludes `.env`, secrets, databases, logs, test fixtures and machine-specific paths. Persistent state and replaceable payload have explicitly separate locations; same-machine runtime state remains under the authorized build/runtime root unless the owner chooses otherwise. A source package can provision dependencies on first setup; an optional offline bundle must contain and verify every required asset. Do not describe a bootstrap source package as a self-contained executable.

Version truth is a root `VERSION` file with `MAJOR.MINOR.PATCH`. Backend, dashboard, MCP, release metadata and package names derive from it. Source-driven local release tags use the verified source commit. No remote publication, push, installer registration or machine settings changes are part of this plan.

## 11. External reference notes

Consult the documentation matching the installed PostgreSQL major and locked dependency versions during implementation. Documentation below informed the planning decisions, not a claim that any dependency has been installed or tested here.

- PostgreSQL recursive-query documentation: `https://www.postgresql.org/docs/current/queries-with.html`. Cycle detection and explicit work bounds inform P8; an outer LIMIT alone is not a production traversal bound.
- PostgreSQL restore documentation: `https://www.postgresql.org/docs/current/app-pgrestore.html`. Restored object ownership must be checked as the application role.
- PostgreSQL dump documentation: `https://www.postgresql.org/docs/current/app-pgdump.html`. Synchronized snapshots support consistent dump/manifest verification.
- Vite static deployment documentation: `https://vite.dev/guide/static-deploy.html`. Preview serving is for checking a build; P13 replaces it with the declared runtime static-serving component before final packaging.

## 12. Build-plan assembly

Follow the [build kickoff](01-execution-protocol.md#build-kickoff) for the four active assembly inputs in `.docs/`, source hashes and frozen `BUILD_PLAN.md` in the workspace root (`C:\Apps\yuzmemory`). The tasklist is a planning source, and the planning bundle alone does not authorize build execution. Consult installed dependency documentation as needed within the accepted policy.
