# YuzMemory - Every Plan in One Place

Status: research only. Not a plan. Not approved. Nothing here is binding.
Written: 2026-12-16.
Why: the commander set every plan aside and asked for one document that keeps all goals, abilities and stacks side by side, contradictions included, so he can re-select.
Rule: nothing is deleted and nothing is resolved here. The locked plan is one input, not the authority for this document.
Bundle: this document and a copy of every source it cites live in `docs\consolidated-options\`. Source paths in the inventory below are relative to this folder; `sources\ORIGINS.md` maps each copy to its original.

---

## The one-minute version

1. There are three written plan families, plus one built artifact. v1 is the November blueprint. v2 is the autonomous build plan and its fix guides. v3 is the December lean plan. The fourth input is not a plan at all: v2 was actually built.
2. The old build is real. `C:\VSCODE\agent-memory-os` holds a FastAPI + PostgreSQL + MCP backend, 13 tools, 903 evidence files, about 1.5 GB of data, and a PostgreSQL process still running on port 54329. It passed P0 through P5 and stopped at P6.
3. It did not fail at search. It failed at knowing when not to answer. Hybrid hit@5 was 0.98 against 0.84 for keyword, but the no-answer check returned empty on 0.0 of the no-answer queries where the gate required 0.70. One criterion, `S-P6-9`, kept v0.1.0 a candidate with no tag.
4. The new plan is a different product shape. `C:\Apps\yuzmemory` has no source code yet. v3 proposes SQLite + FTS5, a server-rendered dashboard, keyword search first, five steps S1-S5, and a commander who watches and approves.
5. The deepest split is not v1 vs v2 vs v3. It is memory as a governed record (v2, VAM) versus memory as an agent learning loop (v3, Hermes). One is a filing cabinet with evidence and dates. The other is a coach that helps the next session do better.
6. The selection order is goal, then stack, then abilities. The fill-in sheet is at the end.

---

## 1. What "drop all the plan" means here

All plans are inputs. Nothing was deleted or edited. The report moved into this folder and every source was copied in; the locked files `plan\00-goal.md` and `plan\01-skeleton.md` are untouched, and the originals still sit where they were. The old archive is untouched. The old build is untouched.

The project rule says "do not read `docs\legacy-plan\`". This document is the explicit exception: the commander asked for every plan, including the archive. The archive is also copied at `sources\v2\legacy-plan\`; the rule still applies to normal build sessions, not to this research folder.

The current locked plan is not treated as the winner. It is listed beside the others, with its own contradictions.

---

## 2. Where everything lives

Folder-first, so the shape is visible before the details:

```
C:\Apps\yuzmemory\docs\consolidated-options\    this bundle
  consolidated-options.md                       this document
  README.md                                     what the bundle holds
  sources\
    ORIGINS.md                                  each copy mapped to its original
    v1\                                         summary and detailed blueprint
    v2\                                         outline, three fix guides, legacy-plan archive
    v3\                                         goal, skeleton, proposal, protocol, drafts, handoff
    built-v2\                                   build plan, status, tools, release note, P6 gate
    vam\                                        VAM README, metadata, schema, license, changelog
    notes\                                      four vault notes

Originals, left in place:
  C:\Users\YUZHA\Downloads\                     v1 and v2 written plans and fix guides
  C:\Apps\yuzmemory\plan\                       v3 current plan, LOCKED files included
  C:\Apps\yuzmemory\docs\legacy-plan\           v2 written archive, 254 files
  C:\VSCODE\agent-memory-os\                    v2 executed build, P0-P6
  C:\ARTEFACT-1\Vault-Agent-Memory\             VAM prior art, v0.10.2
  C:\Apps\obsidian\vault\                       memory and engineering law
```

### Source inventory

Paths are relative to this bundle. Sizes and dates are the originals'.

| ID | Source | What it is | Size / date | State |
|---|---|---|---|---|
| S1 | `sources\v1\AGENT_MEMORY_OS_PROJECT_SUMMARY.md` | v1 orientation summary; 9Router/MiniMax route | 15.9 KB, 2026-12-16 | Summary; says specification stage |
| S2 | `sources\v1\AGENT_MEMORY_OS_BUILD_PLAN.md` | v1 detailed blueprint, phases 0-12 | 43.2 KB, 2026-11-26 | Written plan, never executed as written |
| S3 | `sources\v2\Agent Memory OS — Autonomous Build Plan (v2).md` | v2 stage-1 outline, P0-P13 | 18.8 KB, 2026-11-27 | Written plan, superseded by the archive |
| S4 | `sources\v2\agent_memory_os_plan_fixes.md` | First fix guide | 26.5 KB, 2026-12-05 | Review input |
| S5 | `sources\v2\agent_memory_os_plan_fixes (1).md` | Second fix guide | 25.3 KB, 2026-12-05 | Review input |
| S6 | `sources\v2\agent_memory_os_plan_fixes (2).md` | Final pass, 4 small edits | 2.6 KB, 2026-12-05 | Verdict: ready to freeze |
| S7 | `sources\v2\legacy-plan\00-skeleton-plan.md` | v2 phases, release lines, gates | 20.1 KB | Archived plan |
| S8 | `sources\v2\legacy-plan\01-execution-protocol.md` | v2 hash-bound gate protocol | 14.9 KB | Archived plan |
| S9 | `sources\v2\legacy-plan\02-shared-specifications.md` | v2 product and data contract | 24.8 KB | Archived plan |
| S10 | `sources\v2\legacy-plan\03-tasklist.md` | v2 task source | 577 KB, 1,673 lines | Archived plan |
| S11 | `sources\v2\legacy-plan\micro-tasks\` | Per-task cards | 248 files | Archived plan |
| S12 | `sources\v3\00-goal.md` | v3 locked goal, 7 abilities, 9 invariants, D1-D8 | 7.3 KB, 2026-12-15 | LOCKED |
| S13 | `sources\v3\01-skeleton.md` | v3 locked S1-S5, O1-O12 | 6.7 KB, 2026-12-15 | LOCKED |
| S14 | `sources\v3\01-skeleton-proposal.md` | v3 proposal: review-after model | 11.5 KB, 2026-12-15 | Proposal, not binding |
| S15 | `sources\v3\02-protocol.md` | v3 build rules | 3.9 KB | Editable |
| S16 | `sources\v3\_draft\steps\S1..S5` | 58 draft task rows | 5 files | Non-binding |
| S17 | `sources\v3\repo-AGENTS.md` | Read order and short rules | 2.4 KB | Copy; renamed so it is not loaded as instructions |
| S18 | `sources\v3\HANDOFF.md` | Project state | 6.9 KB, 2026-12-16 | Current handoff |
| S19 | `sources\built-v2\` (6 files) | v2 executed build; snapshot of build plan, status, 13-tool contract, v0.1.0 note and P6 gate | Snapshot 677 KB; full workspace 380 MB services + 1.49 GB data + 4.7 GB tools | Built, P6 PARTIAL |
| S20 | `sources\vam\` (5 files) | VAM prior art; snapshot of README, metadata, schema, license and changelog | Snapshot 160 KB; full copy 18.9 MB, 1,511 files, 830 commits | Local only, upstream 404 |
| S21 | Hermes agent project (web) | Learning-loop reference | Web summary | Reference, not a YuzMemory plan |
| S22 | `sources\notes\` (4 files) | Vault snapshot: decisions, open questions, now, references | 33.1 KB | Context, not a plan |
| S23 | `sources\v3\README.md` | Plan map, expansion brief, open items | 2.2 KB | Editable; says D1-D7 |

---

## 3. The fourth state: one plan was actually built

This is the fact that changes the whole comparison. The old plan is not only paper.

Location: `C:\VSCODE\agent-memory-os`; the cited build documents are copied in `sources\built-v2\`. Git HEAD `05e6358` (2026-12-14), clean working tree, six tags `phase-0-pass` through `phase-5-pass`, root `VERSION` 0.1.0. No `v0.1.0` tag exists.

### 3.1 Gate results

| Gate | Result | What it covered |
|---|---|---|
| P0 | PASS | Preflight, environment probe, autonomy baseline |
| P1 | PASS | Repository scaffold, contracts, test and gate harness |
| P2 | PASS | Native portable PostgreSQL, migrations, backup and restore |
| P3 | PASS | Identity, agents, tokens, scopes, canonical domain |
| P4 | PASS | Service layer and REST API |
| P5 | PASS | MCP server and agent interoperability, 13 tools |
| P6 | PARTIAL | Hybrid retrieval v1 and the evaluation set |

### 3.2 What the P6 gate measured

- Hybrid candidate `all-minilm`: hit@5 0.98, nDCG@10 0.840, MRR@10 0.796, leaked results 0.
- Keyword control: hit@5 0.84, nDCG@10 0.731.
- The failing criterion `S-P6-9`: no-answer empty rate 0.0, required 0.70.
- Result: gate PARTIAL, self-audit PASS, release runner PARTIAL, no default tag.
- The release note calls v0.1.0 a candidate and diagnostic, not a released default. P7 and later default phases stay blocked until a qualified profile exists.

In plain words: the retrieval usually found the right thing, but when there was no good answer it still answered. The build's own quality bar would not let that pass as a release.

### 3.3 What was not built

P7 Dashboard, P8 Graph, P9 Controlled extraction, P10 Adaptive recall, P11 Consolidation and skills, P12 Hardening, P13 Packaging. `apps\dashboard` contains only `.gitkeep` and a README. The 13 MCP tools and the backend exist; the commander-facing window does not.

### 3.4 What is still running

- A PostgreSQL 17.12 process from `C:\VSCODE\agent-memory-os\.tools\postgres\` is listening on `127.0.0.1:54329`.
- `data\` holds about 1.49 GB. `.tools\` holds about 4.7 GB. `services\` holds about 380 MB.
- The build is clean in git, but the runtime is still up.
- No current plan says what to do with that process, that data, or that disk space now.

### 3.5 Why this matters for selection

The options are not "build from zero" versus "keep planning". One path already has six phases of verified work: a database, identity, an API, 13 MCP tools, retrieval, backups, evidence, and a known failing criterion. Another path has a cleaner product idea and no code.

---

## 4. Goal

### 4.1 The goal in each family's own terms

| Family | Goal in one line | Done test |
|---|---|---|
| v1 | A standalone, local-first memory platform for multiple agents: save, share, search, connect, update and explain knowledge across projects and sessions | Phase tests plus the 16-step acceptance scenario and a v1.0 release |
| v2 written | The same product, built autonomously through P0-P13 with hash-bound gates and release lines | G1 at P6 (v0.1 Core), G4 at P13 (v1.0) |
| v2 built | v0.1 Core as a diagnostic candidate, not a default release | Gate PARTIAL because of `S-P6-9`; no tag; P7+ blocked |
| v3 locked | A shared brain for the commander's agents on this PC; agents learn and improve; the commander watches and steers | Final scenario passes once on Auto and once on Manual |
| v3 proposal | Agents operate memory; the commander reviews a window afterward; skills earn trust by results | A mock task runs twice, a new session reuses the skill, a failure creates version 2, one change is undone |
| VAM | A governance layer: decide what should be remembered, who can use it, whether it is current, and how to roll it back | Candidate-first review, audit, lifecycle, backend-agnostic operation |
| Hermes | A self-improving agent: memory plus skills that are created and improved through use | The next session performs better without a human approving each item |

### 4.2 What each goal makes non-negotiable

| Goal | Must have | Can drop or defer | Proof it asks for |
|---|---|---|---|
| v1 | PostgreSQL canonical store, provenance, scopes, graph, dashboard, MCP, 13 phases | Cloud, multi-PC, code execution from memory | Tests and acceptance per phase |
| v2 | The v1 product plus autonomous gates, frozen eval thresholds, hardening, packaging | Dashboard until P7; Graphiti/Neo4j until X1 | Gate JSON, evidence, audit, release tag |
| v3 | SQLite, server-rendered dashboard, keyword search, five screens, Auto/Manual, vault import | Embeddings (O2), graph (O3), remote MCP (O1) | Demo scripts and the final scenario |
| VAM | Governance contract, candidate review, audit, rollback, backend neutrality | A specific database or UI | Review and lifecycle records |
| Hermes | Autonomous skill creation, skill improvement during use, FTS5 recall, background review | Commander approval and governance | Better performance on a later task |

### 4.3 The four philosophies

Think of two everyday objects.

**The filing cabinet.** It cares what is true, who said it, when it was true, which project it belongs to, and whether a newer note supersedes it. It keeps old versions. It can show evidence. v1 tried to build the cabinet and a reading room. v2 built the cabinet's spine. VAM sells the cabinet's rules.

**The coach.** It cares what worked, what to reuse next time, and whether the next session avoids the same mistake. It does not need a perfect record of every claim. It needs a skill, an outcome, and a nudge. v3 aims here. Hermes is the pure form.

v1 is "both, in one system". v2 is "the cabinet first, with release gates". v3 is "the coach first, with a review window". VAM is "the cabinet's governance, sold separately". Hermes is "the coach without a manager".

This is the real choice behind the goal question. The abilities and stack follow from it.

### 4.4 Goal options for re-selection

| Option | What it means | What it forces | What it lets you drop | Evidence today |
|---|---|---|---|---|
| G1. Governed memory record | Build the filing cabinet: claims, evidence, effective time, scopes, versions, lifecycle | Identity, provenance schema, validity rules, audit, migrations | Skills loop, commander inbox, graph | v2 already built six phases of this; 13 tools exist |
| G2. Agent learning loop | Build the coach: hot context, handoff, skills, outcomes, inbox, tidy | Skill model, outcome tracking, playbook, review UI | Evidence/authority fields, graph, eval thresholds | v3 plan and drafts; Hermes reference; no code |
| G3. Cabinet first, coach second | Build G1 core, then add the learning layer on top | Both schemas and a bridge between them | Nothing permanently; sequencing only | v2 backend plus v3 S4 ideas; integration work |
| G4. Personal vault successor | Make the Obsidian vault searchable and tidy inside YuzMemory | Import, source mapping, dedupe, archive rules | Agent identity, skills, graph | v3 S5; vault content exists; import untested |
| G5. Release-grade product | Treat eval thresholds, hardening and packaging as part of done | Eval set, refusal behavior, fault injection, installer | Fast iteration, small surface | v2 has the harness; one criterion failed; P12-P13 not built |
| G6. Prior-art adoption | Use or fork VAM instead of building the governance layer | Learning VAM's contract, local fork, fit to workflow | Building identity, review, lifecycle from scratch | VAM is local, Apache-2.0, 830 commits; upstream is 404 |

No option is recommended here. The evidence column says what already exists, not what should win.

### 4.5 Goal conflicts

The full table is in section 7. The goal-level ones are C2 (autonomous vs commander), C5 (ready to freeze vs replaced), C6 (core release is partial), C7 (Auto/Manual vs always-live), C8 (Hermes used two ways), C24 (VAM upstream), C25 (VAM candidate-first vs Auto default), and C30 (who chooses the project root).

---

## 5. Ability

One structural difference to keep in mind: v1 and v2 split memory into four types - semantic (facts), episodic (events and decisions), relational (entities and links) and procedural (skills). v3 collapses this to facts, decisions and events, with skills as a separate table. The tables use the plain names.

The tables below are the union of what the plans ask for. "v2 built" means verified through P6 only. "Planned" means written in a plan but not built. "Opt" means an add-on or extension outside the first release.

### 5.1 Memory core

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal | Note |
|---|---|---|---|---|---|---|
| Save facts, decisions, events with source and time | Yes | Yes | Yes | Yes | Yes | Common ground |
| Explicit saves work without a model | Yes | Yes | Yes | Yes | Yes | Common ground; v2 makes it a contract |
| Update as a new version, keep history | Yes | Yes | Yes | Yes | Yes | Common ground |
| Evidence and provenance per record | Yes | Yes | Yes | Source only | Trace and undo | C9 |
| Current vs historical, effective time | Yes | Yes | Yes | No explicit field | No explicit field | C9 |
| Confidence, importance and authority | Yes | Yes | Yes | No | No | C9 |
| Projects, scopes, grants | Yes | Yes | Yes | Projects | Projects plus shared space | v2 has grants; v3 has project hygiene |
| Archive, delete, lifecycle | Yes | Yes | Yes | Yes | Agents archive, commander hard-deletes | C7 |
| One handoff per project and task | No | No | No | Yes | Yes | v3-specific |

### 5.2 Access and control

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal | Note |
|---|---|---|---|---|---|---|
| Agent identities, tokens, revoke | Yes | Yes | Yes | Yes | Yes | Built in v2 P3 |
| Owner dashboard | Yes | Yes | No (P7 planned) | Yes | Yes, window first | C13 |
| Auto/Manual review of learned items | No | Owner review only | No | Yes, default Auto | Always live, review after | C7, C25 |
| Audit trail and undo | Yes | Yes | Yes | Yes | Yes | v3 adds undo to the window |
| Secret guard | Yes | Yes | Yes | Yes | Yes | Built in v2 |
| Untrusted recalled text | Yes | Yes | Yes | Yes | Yes | Built in v2 |

### 5.3 Recall and context

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal | Note |
|---|---|---|---|---|---|---|
| Keyword search | Yes | Yes | Yes | Yes | Yes | v2 baseline; v3 D3 |
| Semantic or hybrid search | Yes | Yes | Yes, PARTIAL | Opt O2 | Opt O2 | C16, C26 |
| Hot context and handoff | No | No | No | Yes | Yes | v3-specific |
| Recall budget, routing, why matched | Yes | Yes | Recall built; routing P10 | Yes, hot tier | Yes | v2 `memory_recall` |
| Graph of entities and links | Detailed: core; summary: native | P8 core, X1 opt | No | Opt O3, O9 | Opt O3, O9 | C14 |
| Timeline and entity views | Yes | Yes | Timeline built; entity read built | No | No | v2 tools |
| Search works offline without a model | Yes | Yes | Yes | Yes, invariant | Yes | Common ground |

### 5.4 Learning

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal | Note |
|---|---|---|---|---|---|---|
| Skills with versions | Yes | P11 | No | Yes | Yes | C11 |
| Skill outcomes and trust | Yes | P11 verification and evidence | No | Worked/failed counts | Trust ladder: new, used, proven | C11 |
| Duplicate and stale tidy | Yes | P11 | No | Yes, S5 | Yes, S5 | v2 placed it at P11 |
| Obsidian vault import | No | No | No | Yes, S5 | Yes, S5 | v3-specific |
| Server-side auto extraction | P8 | P9, off by default | No | No | No | C10 |
| Agents extract, server stores and checks | No | No | No | Yes, D4 | Yes | C10 |

### 5.5 Operations

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal | Note |
|---|---|---|---|---|---|---|
| MCP server | Yes | Yes | Yes, 13 tools | Yes | Yes | C12 |
| CLI for web agents | No | Admin CLI only | Admin scripts, not an agent CLI | Yes, `yuzmemory` | Yes | v3-specific route |
| Backup, restore, health | Yes | Yes | Yes | Yes | Yes | Built in v2 |
| Eval harness and frozen thresholds | Yes | Yes | Yes, one criterion failed | Only O2 | Only O2 | C26 |
| Hardening and fault injection | Yes | P12 | No | Opt O10 | Opt O10 | Release-grade gap |
| One-command setup and packaging | Yes | P13 | No | Yes, S5 | Yes, S5 | Not built in v2 |

### 5.6 Extensions

| Ability | v1 | v2 plan | v2 built | v3 locked | v3 proposal |
|---|---|---|---|---|---|
| Remote MCP over HTTP | Mentioned | X2 | No | Opt O1 | Opt O1 |
| More MCP hosts | Yes | X3 | No | Opt O12 | Opt O12 |
| PostgreSQL backend swap | No, it is the default | No, it is the default | N/A | Opt O11 | Opt O11 |
| Graphiti and Neo4j | Yes, core | X1 | No | Opt O9 | Opt O9 |
| Multi-PC sync | No | No | No | No | No |

### 5.7 What v2 actually proved, ability by ability

- Proven: agent identities and tokens, scopes and grants, canonical writes, REST API, 13 MCP tools, keyword and hybrid retrieval, recall, timeline, entity reads, backups, secret guard, untrusted output, evaluation harness.
- Not proven: dashboard, graph, extraction pipeline, adaptive routing, skills and consolidation, hardening, packaging.
- The 13 built tools: `memory_search`, `memory_recall`, `memory_list`, `memory_timeline`, `memory_get_entity`, `memory_get_skill`, `memory_save`, `memory_update`, `memory_link`, `memory_save_skill`, `memory_archive`, `memory_delete`, `memory_health`.
- The v3 draft proposes a different set: `memory_save`, `memory_search`, `memory_get`, `memory_update`, `memory_archive`, `memory_context`, `memory_learn`, `skill_find`, `skill_get`, `skill_save`, `skill_version`, `skill_outcome`.
- Only four names overlap exactly. The contracts and semantics differ. This is C12, and it is a large hidden integration cost if the operator wants to reuse v2.

### 5.8 Ability bundles

| Bundle | What it adds | What it costs | What it assumes |
|---|---|---|---|
| Minimum useful | Save, search, update, source, tokens | Small schema and API | One service owns writes |
| Commander | Dashboard, review, backup, revoke | UI, auth, audit | A browser on the same PC |
| Learning | Skills, outcomes, handoff, hot context | Skill model and review flow | Agents follow the playbook |
| Record | Evidence, validity, authority, scopes, conflicts | Stricter schema and tests | Agents supply sources |
| Release | Eval, refusal behavior, hardening, packaging | Eval set, fault tests, installer | A quality bar is part of done |
| Vault | Import, tidy, graph, archive | Import mapping and dedupe | The vault is the corpus |

---

## 6. Stack

### 6.1 Stack per family

| Layer | v1 | v2 plan | v2 built | v3 | VAM |
|---|---|---|---|---|---|
| Language | Python 3.11+ | Python 3.12 | Python 3.12.13 venv | Python 3.12 | Python 3.10+ |
| API | FastAPI | FastAPI | FastAPI | FastAPI | Python package, MCP |
| Database | PostgreSQL | PostgreSQL 17 portable | PostgreSQL 17.12 native portable | SQLite | SQLite |
| Keyword | PostgreSQL FTS | PostgreSQL FTS | Built | SQLite FTS5 | SQLite search |
| Vector | pgvector | pgvector plus Ollama | Hybrid, all-minilm, fallback backend | None; O2 | sqlite-vec |
| Model gateway | 9Router/MiniMax (summary); Ollama/OpenAI-compatible (detailed) | Ollama-compatible default, OpenAI-compatible optional | Ollama all-minilm | None in v1.0; O2 local Ollama default | Not core |
| Graph | Graphiti + Neo4j | P8 PostgreSQL-native; X1 Graphiti/Neo4j | Not built | O3 SQLite; O9 Graphiti/Neo4j | No graph DB in the core |
| UI | React + Vite | React + Vite, P7 | Not built; `apps\dashboard` empty | Jinja + htmx | CLI, MCP, Gateway |
| Agent door | MCP Python SDK | MCP thin REST client | 13 MCP tools | MCP + `yuzmemory` CLI | MCP + CLI + Gateway |
| Build scripts | Docker Compose | PowerShell 5.1, native | PowerShell 5.1 | PowerShell 5.1 | Python package |
| Ports | 4173, 8300, 54329, 7475, 7688, 11434 | Same | 8300, 54329, 11434 | 6699 (goal); 8300/8301 (draft) | Local, no fixed public port |
| Packaging | Not specified | P13 one command | None | S5 one command | pip package |

### 6.2 What this PC actually has, measured 2026-12-16

| Item | Measurement | Meaning |
|---|---|---|
| PowerShell | 7.6.11 and Windows PowerShell 5.1.19041 | Both plan generations can run |
| Python | 3.12.10 at `C:\Users\YUZHA\AppData\Local\Programs\Python\Python312\python.exe` | Installed, but `python` and `py` are not on PATH in this shell |
| SQLite | 3.49.1, FTS5 OK through that Python | v3's database requirement is already met |
| FastAPI | 0.139.2 importable from that Python | v3's web stack is available |
| uv | Absent | v3 S1.1's fallback assumes it; a venv can be made without it |
| Node and npm | Node 26.12.1, npm present | Available, though v3 avoids a Node build |
| Git | Present | Fine |
| Docker | Not on PATH in this shell; the old report found 29.6.2; daemon not working | v1's Docker Compose path is blocked without repair |
| WSL | Present | Could host containers, but no need yet |
| PostgreSQL | 17.12 running at 127.0.0.1:54329 from the old workspace | The old stack is live, not archived |
| Ports | 6699, 8300, 8301, 4173 free; 54329 busy | v3's 6699 is free; the old DB holds 54329 |
| Disk | 394.2 GB free on C: | No space pressure |
| RAM | 31.7 GB | Comfortable |
| CPU | Intel i5-14400F | Comfortable |
| GPU | NVIDIA RTX 3050, 6 GB | Enough for small local embeddings, not large models |
| Old workspace | 380 MB services, 1.49 GB data, 4.7 GB tools, 903 evidence files | Real asset and real cleanup question |
| VAM | 18.9 MB, 1,511 files, 830 commits, v0.10.2 | Small enough to run and inspect locally |

### 6.3 Stack feasibility notes

- v1 as written would stall on this PC: Docker is not usable without a repair, and its PostgreSQL/Neo4j services assume Compose. v2 already proved a native portable PostgreSQL substitute.
- The v1 summary adds the owner's 9Router gateway and MiniMax as the intended model route, with remote inference off by default. That route is not in the v1 detailed plan, v2 or v3; the old build used a local Ollama model instead.
- v2 is present and can be continued now. It is not a greenfield build; it is a continuation with a known failing criterion and no dashboard.
- v3 has the lightest prerequisites. Python, SQLite and FTS5 are present. The real setup work is making the interpreter reachable, creating a venv, and deciding whether uv is needed at all.
- VAM is a local Python package and is close to v3's philosophy, but it is a fork with no upstream. Adopting it means adopting its contract and its release process.
- A hybrid path is possible: keep v2's Postgres schema, identity and 13-tool contract, and add v3's server-rendered window and learning layer. It reuses the most proven code, but it must reconcile two memory models and two tool contracts.

### 6.4 Stack options

| Option | Shape | Reuses | Must build or fix | Main risk |
|---|---|---|---|---|
| S-A. v3 as written | SQLite + FTS5, FastAPI + Jinja + htmx, keyword first, port 6699, `yuzmemory` | Python, SQLite, FTS5, FastAPI | All S1-S5 code; PATH/venv setup; FTS5 demo | No reuse of v2; learning loop unproven |
| S-B. v2 continuation | Native PostgreSQL, FastAPI, React dashboard, hybrid retrieval, 13 tools, P7-P13 | Six verified phases, 13 tools, eval harness, data | `S-P6-9` refusal behavior, dashboard, graph, extraction, hardening, packaging | Heavy; a failed release criterion is still open |
| S-C. v2 backend + v3 front | Keep v2 Postgres, identity and tools; add server-rendered dashboard and learning layer | v2 backend and tools; v3 UI and learning ideas | Contract bridge, dashboard, skills, handoff | Two schemas and tool sets; integration debt |
| S-D. VAM adoption or fork | SQLite + sqlite-vec + MCP + governance, candidate-first | VAM's review, audit, lifecycle, MCP | Fit to commander's workflow; local fork maintenance | Upstream 404; different default review model |
| S-E. Thin slice first | Build only S1-S2: SQLite, save/search/update/source/tokens | Python and SQLite | Small service, auth, MCP or CLI | No dashboard, no skills, no vault |
| S-F. v1 as written | Docker Compose, PostgreSQL, pgvector, Graphiti/Neo4j, React, 13 phases | v1 blueprint | Docker repair, all services, all phases | Highest setup risk; v2 already replaced parts of it |

Again, no recommendation. The table shows what each choice reuses and what it costs.

### 6.5 Stack conflicts

C15 (Postgres vs SQLite), C16 (hybrid vs keyword), C17 (Docker vs native), C18 (port and command names), C19 (Python/uv assumption), C20 (old Postgres still live), C29 (model gateway), C27 (single writer vs several agents). The full table follows.

---

## 7. All contradictions, in one table

Nothing here is resolved. Each row names the two sides and the evidence.

| ID | Group | What conflicts | Side A | Side B | Evidence today | Effect on selection |
|---|---|---|---|---|---|---|
| C1 | Goal | Where MCP sits in v1 | Summary S1 says MCP is Phase 4 | Detailed S2 says Phase 4 is the dashboard and Phase 5 is MCP | S2 headings | The summary cannot be used as a phase map |
| C2 | Goal | Who is in the loop during the build | v2 S3: executed by agents with no human in the loop | v3 S13/S15: commander demo, stop and wait for "go" | Both texts | Autonomy is a product choice, not just a build style |
| C3 | Goal | Where the product lives | v1/v2 S2/S3: `C:\VSCODE\agent-memory-os` | v3 S15/S17/S18: `C:\Apps\yuzmemory` | Both folders exist | Two homes; the old one has the code |
| C4 | Goal | Has the build started? | v3 `AGENTS.md` and `HANDOFF.md`: no source code | S19: six phases built elsewhere | v2 workspace | "Not started" is true for the new folder, false for the machine |
| C5 | Goal | Is v2 frozen or replaced? | S6: ready to freeze after four small edits | v3 README (S23): replaced on 2026-12-15 | S6 vs S12/S23 | The freeze verdict was overtaken by a new plan |
| C6 | Goal | Is v0.1 Core done? | v2 plan: G1 at P6 | S19: PARTIAL, no tag, P7+ blocked | P6 gate JSON | A core release by v2's own definition does not exist |
| C7 | Ability | When learned items go live | v3 S12: Auto/Manual, default Auto; Manual uses the Inbox | v3 S14: agents apply at once, commander reviews after; proposal lists the goal lines that conflict | S12 vs S14 | This changes the dashboard, the skill trust model and the DoD |
| C8 | Goal | What "the Hermes idea" means | v2: autonomous, no human | v3: commander reviews and steers | S3 vs S12; Hermes S21 | The same reference supports opposite build styles |
| C9 | Ability | What a memory is | v2 S9: a claim with evidence and effective time | v3 S12: a fact, decision or event with source and time | S9 vs S12 | Determines the schema and the meaning of "correct" |
| C10 | Ability | Who extracts memories | v2 P9: controlled server-side extraction | v3 D4: agents extract; server stores, checks, applies or queues | S7 vs S12 | Server extraction is a large subsystem v3 drops |
| C11 | Ability | When skills appear and how they earn trust | v2 P11: late, with verification status and evidence; a single success never verifies | v3 S4: skills early, worked/failed counts, version 2 on failure; proposal adds a trust ladder | S7 vs S12/S14 | Skill timing and trust semantics differ |
| C12 | Ability | The MCP contract | v1/v2: 13 tools, built and snapshotted | v3 draft: 12 different names and semantics | S2/S19 vs S16 | Reusing the built server requires a contract bridge |
| C13 | Ability | The dashboard | v2 P7: React + Vite | v3 D2: server-rendered Jinja + htmx | S7 vs S12 | v2's dashboard was never built; v3's is lighter |
| C14 | Ability | The graph | v1 detailed: Graphiti + Neo4j is core; v1 summary: PostgreSQL-native for v0.1, Graphiti/Neo4j optional later | v2 P8: PostgreSQL-native core, Graphiti/Neo4j optional; v3: O3/O9 optional | S1/S2/S7/S12 | Only the v1 detailed plan makes the graph core |
| C15 | Stack | Canonical database | v2: PostgreSQL | v3 D1: SQLite | S7/S19 vs S12 | The biggest stack fork |
| C16 | Stack | Search first | v2 P6: hybrid plus frozen thresholds | v3 D3: keyword first, embeddings add-on O2 | S7/S19 vs S12 | v2 measured hybrid stronger on hit@5; v3 avoids the model risk |
| C17 | Stack | Containers | v1 detailed: Docker Compose for database and graph; v1 summary: Docker volumes for PostgreSQL, backend and dashboard native | v2: native portable PostgreSQL; v3: no Docker | S1/S2 vs S19/S12 | The v1 summary already narrows Docker; the detailed v1 does not |
| C18 | Stack | Port and command names | v3 goal D7: port 6699, command `yuzmemory` | v3 draft S1/S3: 8300/8301; draft S2/S5: `yuzmem` | S12 vs S16 | The draft is stale against the locked goal |
| C19 | Stack | Python and uv are assumed on PATH | v3 draft S1.1: probe Python and uv; fallback install with uv | Measured: Python installed but off PATH; uv absent | Machine probe | Setup needs a PATH/venv step, not a uv install by default |
| C20 | Stack | The old stack is gone | v3: build has not started; one SQLite file | Measured: PostgreSQL 17.12 live on 54329, 1.49 GB data | Process and port probe | An owner and cleanup decision is missing |
| C21 | State | D1-D3 status | v3 goal: D2/D3 approved, D1 default; HANDOFF: D1 not decided, D2/D3 approved | `AGENTS.md` and `plan\README`: D1-D3 pending | S12/S18/S17/S23 | Three documents give three statuses |
| C22 | State | Is the skeleton locked? | S23 and S13: LOCKED | S18: the locked skeleton is OLD; the proposal is to replace it | S13/S14/S18/S23 | The current plan's own status is disputed |
| C23 | State | Where the v2 archive is | Git tracks `.docs\` (253 files) | Disk has `docs\legacy-plan\` (254 files), copied here as `sources\v2\legacy-plan\`; `.docs` is deleted on disk | Git status: 253 deletions | A casual `git add -A` would sweep the bundle copy into a commit |
| C24 | Prior art | VAM can be updated | Plans cite VAM as prior art | Upstream returns repository not found | Local VAM only | The local copy is the only known copy; do not delete it |
| C25 | Prior art | The default review model | v3: Auto, learned items live at once | VAM: candidate-first, a trusted host promotes | S12 vs S20 | The prior art argues for the opposite default |
| C26 | Ability | Can the build call itself done? | v2 release line: G1 default release needs a qualified profile | P6: hit@5 0.98 but no-answer 0.0 vs 0.70 | P6 gate and release note | Quality is not only "find the right thing" |
| C27 | Stack | One writer or several | v3 D1: one process writes, personal scale | v3 ability 3: several agents write at once | S12 | Consistent only if one service owns all writes; the locked plan does not say so |
| C28 | State | D8 is recorded everywhere | v3 goal: D8 Auto/Manual added 2026-12-15 | S23 says D1-D7; protocol section 9 says D1-D7 | S12 vs S23/S15 | Stale decision references in the plan map |
| C29 | Stack | The model gateway | v1 summary S1: 9Router OpenAI-compatible gateway, MiniMax intended, remote disabled by default | v1 detailed S2: Ollama-compatible local option, optional OpenAI-compatible; v2 built: Ollama all-minilm | S1 vs S2/S19 | The model route changes embeddings and extraction; the 9Router path was never built |
| C30 | Goal | Who chooses the project root | v1 summary S1: the owner alone chooses; do not assume `C:\VSCODE\agent-memory-os` | v1 detailed S2 and v2 S3: default workspace `C:\VSCODE\agent-memory-os`; the build used it | S1 vs S2/S3/S19 | A default path is not owner authorization; the old build used it anyway |
| C31 | Ability | What "core" includes | v1 summary S1: v0.1 includes a minimal dashboard (Overview, Memory Explorer, Agents) | v2 G1: v0.1 Core is P0-P6, no dashboard; the dashboard is P7/v0.2 | S1 vs S3/S19 | "Core done" means different things in v1 and v2 |
| C32 | State | Is the summary current? | S1 is dated 2026-12-16 | S1 says "Specification stage; do not assume implementation exists"; S19 is built | S1 vs S19 | The summary is orientation, not current state |

---

## 8. Selection sheet

Answer in order. Each answer closes some doors.

### 8.1 Goal

Pick one primary and, if wanted, one secondary.

- [ ] G1. Governed memory record: the filing cabinet, with evidence, dates, scopes and versions.
- [ ] G2. Agent learning loop: the coach, with hot context, handoff, skills and outcomes.
- [ ] G3. Cabinet first, coach second: build the record core, then the learning layer.
- [ ] G4. Personal vault successor: import the Obsidian vault and make it searchable and tidy.
- [ ] G5. Release-grade product: eval thresholds, hardening and packaging are part of done.
- [ ] G6. Prior-art adoption: use or fork VAM instead of rebuilding governance.

Primary: ______  Secondary: ______

### 8.2 Stack

Pick one.

- [ ] S-A. v3 as written: SQLite + FTS5, FastAPI + Jinja + htmx, keyword first, 6699.
- [ ] S-B. v2 continuation: native PostgreSQL, FastAPI, React dashboard, hybrid, 13 tools, P7-P13.
- [ ] S-C. v2 backend + v3 front: keep the proven backend, add the light window and learning layer.
- [ ] S-D. VAM adoption or fork: SQLite + sqlite-vec + MCP + candidate-first governance.
- [ ] S-E. Thin slice first: S1-S2 only, prove save/search/source/tokens before anything else.
- [ ] S-F. v1 as written: Docker Compose, PostgreSQL, pgvector, Graphiti/Neo4j, React.

Choice: ______

### 8.3 Abilities

Mark each as Now, Later, or Never.

| Ability | Now | Later | Never |
|---|---|---|---|
| Save and recall with source and time | | | |
| Update with history | | | |
| Provenance and evidence per record | | | |
| Effective time and current vs historical | | | |
| Confidence and authority | | | |
| Projects, scopes, grants | | | |
| Agent identities, tokens, revoke | | | |
| Owner dashboard | | | |
| Auto/Manual review | | | |
| Audit trail and undo | | | |
| Secret guard and untrusted text | | | |
| Keyword search | | | |
| Semantic or hybrid search | | | |
| Hot context and handoff | | | |
| Recall budget and routing | | | |
| Graph of entities and links | | | |
| Timeline and entity views | | | |
| Skills with versions | | | |
| Skill outcomes and trust | | | |
| Duplicate and stale tidy | | | |
| Obsidian vault import | | | |
| Server-side auto extraction | | | |
| MCP server | | | |
| CLI for web agents | | | |
| Backup, restore, health | | | |
| Eval harness and thresholds | | | |
| Hardening and fault injection | | | |
| One-command setup and packaging | | | |
| Remote MCP and more hosts | | | |

### 8.4 What to do with the old artifacts

These are separate from the goal and stack choices.

| Artifact | Keep as reference | Continue it | Archive it | Remove it |
|---|---|---|---|---|
| v2 build at `C:\VSCODE\agent-memory-os` | | | | |
| v2 written archive at `docs\legacy-plan\` | | | | |
| Git-tracked `.docs\` entries | | | | |
| v3 proposal `01-skeleton-proposal.md` | | | | |
| v3 draft `plan\_draft\steps\` | | | | |
| VAM at `C:\ARTEFACT-1\Vault-Agent-Memory` | | | | |

### 8.5 The three questions that decide the rest

1. Is the product judged by a demo the commander can watch, or by an eval gate that can fail?
2. Do agents apply what they learn at once, or does the commander approve it first?
3. Is the old build an asset to continue, a reference to mine, or a closed experiment to retire?

If those three are answered, the goal, stack and ability list mostly follow.

---

## 9. Coverage and limits

What this document covers:

- Every plan family: v1 summary and detailed plan, v2 outline and fix guides, v2 archive, v2 executed build, v3 goal, skeleton, proposal, protocol and drafts, VAM and Hermes.
- Every known contradiction found across those sources: 32, listed as C1-C32.
- The abilities asked for by each family, and what v2 actually proved.
- The stacks, the measured state of this PC, and six stack options.
- A selection sheet in the order the commander asked for: goal, stack, abilities.

What was not verified:

- The v2 tasklist was read at the phase and task-heading level, and the 248 micro-task cards were inventoried, not read line by line.
- VAM was read through its README, project metadata and the vault reference note, not through all 830 commits.
- Hermes was read through a web summary, not its full source.
- No project build, install or cleanup was performed; only read-only probes were run.
- No plan file, old build file or archive was edited. The bundle adds copies; the report itself is the only file that moved.

The document is not committed. The repository already has 253 tracked `.docs` deletions and untracked plan files; a casual commit would mix this research with that cleanup.

---

## 10. One line to carry away

The old plan is not a failed idea; it is a half-built filing cabinet with one quality gate still open. The new plan is a cleaner coach with no code yet. The commander's real choice is which one he wants the next year of work to serve, and which abilities are worth carrying from the other.
