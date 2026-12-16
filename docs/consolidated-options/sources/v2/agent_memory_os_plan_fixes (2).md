# Agent Memory OS — Final-Pass Plan Fixes

**Status:** All major structural and cross-phase blockers from Pass 1 are resolved in the updated bundle. Only 1 schema mismatch and 3 minor text alignments remain in `03-tasklist.md` before freezing `BUILD_PLAN.md`.

---

## 1. Runtime / Schema Mismatch (Fix Required)

### 1. `memory_health` output schema vs. `/v1/health` owner-only fields (`P5.C4.T5` vs. `P4.C4.T4`)

* **What is wrong:** `P4.C4.T4` specifies that `GET /v1/health` makes global `outbox_counts` owner-only (`null`/omitted for agents) and returns scope-filtered `memory_counts` for agents. However, `P5.C4.T5` (`memory_health`, which only ever runs with an **agent** token because `P5.C3.T1` refuses owner tokens) lists `outbox counts` and `memory counts by indexing_status` without marking `outbox_counts` optional/nullable. If the MCP output Pydantic model requires `outbox_counts` to be a non-null object, every `memory_health` call will fail schema validation.
* **How to fix:** In `03-tasklist.md` (`P5.C4.T5`), specify that `outbox_counts` is optional/nullable (`null` or omitted for agent tokens, matching `P4.C4.T4`) and that `memory_counts` by `indexing_status` are scope-filtered for the calling agent.

---

## 2. Minor Text Alignments (Recommended)

### 2. Test database name pattern (`S-P2-14` vs. `P2.C4.T5`)

* **What is wrong:** `P2.C4.T5` creates `amos_test_<run-id>_<hex>`, whereas `S-P2-14` still says `amos_test_<hex>`.
* **How to fix:** In `03-tasklist.md` (`S-P2-14`), change `amos_test_<hex>` to `amos_test_<run-id>_<hex>`.

### 3. P5 Handoff file path (`P5` Handoff to P6 vs. `P5.C2.T2`)

* **What is wrong:** `P5.C2.T2` moved `KeywordRetrieval` to `app/services/retrieval_baseline.py` (keeping `app/retrieval/keyword.py` pure), but the `Handoff to P6` paragraph at the end of P5 still says *"`app/retrieval/keyword.py` as the baseline to replace"*.
* **How to fix:** In `03-tasklist.md` (`Handoff to P6`), update that phrase to `app/services/retrieval_baseline.py` (with pure helpers in `app/retrieval/keyword.py`).

### 4. Ambiguous tag names in `P8.C1.T1`

* **What is wrong:** `P8.C1.T1` Done-when says *"both required tags exist"*, without naming them (P7 only creates `phase-7-pass`; the second tag is `v0.1.0` from G1).
* **How to fix:** In `03-tasklist.md` (`P8.C1.T1`), replace *"both required tags exist"* with *"`phase-7-pass` and `v0.1.0` exist"*.

---

## Verdict

Once those 4 small edits are applied to `03-tasklist.md`, the four-file bundle (`00-skeleton-plan.md`, `01-execution-protocol.md`, `02-shared-specifications.md`, `03-tasklist.md`) is internally consistent and ready to freeze and execute from `P0.C1.T1` through `P13.C9.T4` / `G4`.