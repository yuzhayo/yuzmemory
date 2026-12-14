# YuzMemory - Tasklist Refinement (archived — merged)

Status: merged into `.docs/00-skeleton-plan.md`, `.docs/01-execution-protocol.md`, `.docs/02-shared-specifications.md`, `.docs/03-tasklist.md`, and `AGENTS.md` (commits `847b42d`, `979ab5a`, `ed347d5`, `5f37916`, `537457b`, plus pre-kickoff cleanup). Archived for reference only; not a kickoff assembly input.
Reviewed against: 00, 01, 02 and all 2,181 lines of 03. Not reviewed: `micro-tasks/`.
Precedence: superseded by the merged canonical files in `.docs/00..03`; kept as historical rationale.

## 0. Principle

Keep the chain: phase order, task loop, fallbacks, handoffs, release lines.
Change only three kinds of things: delete process that does not protect the product, defer detail that will go stale, remove halts that stop the build for no safety reason.
Nothing here weakens a security, isolation, backup/restore or deletion criterion.

## R1. Lock P0-P7, defer P8-P13

- P0-P7 in 03 stay authoritative, with the amendments in R2-R8.
- P8-P13 in 03 become a draft reference. The binding scope is `00-skeleton-plan.md` section 4 (goal, key outputs, gate headline).
- When a later phase starts, the agent writes that phase's task list from 03's draft, trimmed by this file, and records it as an ADR. Expand just-in-time, after the previous release gate has passed.
- Section 5 lists likely cuts to decide at phase start. They are candidates, not decisions.

## R2. Profiles: a keyword result must not halt the chain

Problem: if the real embedding model misses the hybrid thresholds, P6 ends PARTIAL, gets no default tag, and P7+ are blocked (P7 requires "the default qualified hybrid source"). One model download plus one synthetic eval gates the whole product.

New rule:
- Two release profiles: `hybrid` (default) and `keyword`.
- P6.C6.T1 selection procedure is unchanged (max 3 candidates, select on validation, one held-out run).
- Outcome A, hybrid thresholds met: `profile_id: hybrid`.
- Outcome B, hybrid unavailable or thresholds missed: `profile_id: keyword`; the existing keyword-profile thresholds must pass.
- Both outcomes: P6 gate `overall: PASS` with the profile recorded, G1 runs, tag `v0.1.0` (hybrid) or `v0.1.0-keyword`.
- Security, scope isolation, backup/restore and deletion criteria are mandatory in both profiles.
- P7 and later require "P6 PASS", either profile. G2 and G3 run on the recorded profile. Hybrid-only metrics (P10) apply only when the profile is hybrid.
- Hybrid may be qualified later with a new held-out group (existing rule). It then re-runs the retrieval evals only.
- G4: `v1.0.0` requires `hybrid`; on `keyword` the tag is `v1.0.0-keyword`.

Text to amend: 00 section 3 last paragraph; 02 section 9 table row "Keyword-only works..."; P6 failure rule "No embedding provider"; P6.C8.T4; S-G1-1; P7 preconditions; the "default qualified hybrid" clauses in P8-P11 gates.

## R3. Gate first

- Each phase P2-P7 gains `Pn.C1.T0 Write and freeze gate-pn`: write `scripts/gates/gate-pn.ps1` from that phase's S-Pn criteria before any implementation task. A gate with no evidence yet must emit a well-formed non-PASS.
- Record the gate script's SHA-256 in the journal once, at freeze.
- The old "Write the gate" task (for example P2.C6.T3, P3.C6.T6) becomes "confirm the gate is unchanged since freeze".
- After freeze: criteria may be added through a NOTE; never weakened or removed.
- Eval thresholds already follow this pattern (P6.C1.T5, P9.C1.T3, P10.C1.T3). This extends it to every phase gate.

## R4. Verification diet

Keep per phase: task "Done when", checkpoint exit check, one phase gate, one self-audit, close-out.

Remove:
- The protected-hash / main-baseline item in each self-audit (the "(f)" item in P1-P8 and P10; the equivalent in P11). History is already proven once by `verify-history.ps1` in C1.T1 and by S-Pn-1.
- Separate "Validate the handoff" tasks (P1.C6.T7, P2.C6.T6, P3.C6.T9, P4.C6.T10, P5.C6.T10 and the same task in later phases). Fold into the close-out checklist.
- `plan_manifest_sha256` and per-report `script_sha256` from the gate result format in 01. Reports keep `schema_version, phase, run_id, generated_utc, plan_sha256, source_input_sha256, profile_id, criteria, overall`.
- The no-Git bootstrap exception (P0.C1.T4 alternative, P0 failure rule "Git missing", protocol branch "P0 without Git", P1.C1.T1 and P1.C3.T3 no-Git clauses). Git is a P0 prerequisite; the workspace already contains `.git`. If Git is missing, P0 ends BLOCKED with the action "install MinGit user-level, rerun".
- Rule 10 complexity in 01. `verify-history.ps1` checks only: gate JSON says PASS, the phase tag exists on the recorded commit, frozen plan and policy hashes unchanged.
- P13 second tag: keep `v1.0.0` on the verified candidate commit; drop `phase-13-pass` (the journal and status carry the phase result).

## R5. Main database: touch it at release lines, not every phase

Today main is touched in P3-P12: 7 forward migrations (P3, P4, P6, P7, P8, P9, P11) and 3 read-only smoke checks (P5, P10, P12).

New rule:
- All development and tests run on owned test instances. Main is left as it is between release lines.
- Remove these tasks: P3.C6.T5, P4.C6.T6, P5.C6.T6, P6.C8.T2, P7.C7.T2, P8.C6.T3, P9.C8.T2, P10.C7.T2, P11.C7.T4, and the main part of P12.C7.T3.
- Add one task per release line: `G1.M` (after P6), `G2.M` (after P8), `G3.M` (after P11). Each uses the existing P6.C8.T2 procedure: verified backup, baseline capture, quiesce owned writers, forward migrate, read-only smoke, restore prior component state, no automatic live restore.
- P3's owner bootstrap on main moves to `G1.M`.
- G4 keeps P13.C8.T3 (populated v0.3.0 to packaged v1.0 upgrade).
- Gate clauses about main (S-P3-15, S-P4-17, S-P5-17, S-P6-18, S-P7-20, S-P11-13 and the main parts of S-P8/P9/P10/P12) move to the matching `Gn.M` check.
- Preconditions that say "current main health succeeds" become "the owned test stack passes doctor".

## R6. BLOCKED is the human re-entry point

- On BLOCKED the agent writes `docs/BLOCKED.md`: task id, cause, what was tried, smallest action needed from the owner, resume command. Then it stops.
- Amend 00 section 2 item 1: "No human in the loop except at BLOCKED, which is an explicit hand-off to the owner."
- Optional, off by default: an owner checkpoint at G1 and G2 (a 5-line checklist the owner can try in about 10 minutes: start the stack, save and recall through your own agent, open the dashboard, restore a backup). It adds a human dependency, so enable it only if you want it.

## R7. Phase-slice reading rule

For phase N the agent reads: `01-execution-protocol.md`, the phase N section of 03 (by heading), the 02 sections that phase names, and the previous phase's handoff. It does not load the rest of 03.

Build-level detail in 02 is reference for its owning phase only: section 4 receipts and temporal rules (P3), section 6 pagination/budget trimming (P5), section 7 indexing/job rules (P4/P6). Other phases do not re-check it.

## R8. Lean phase shape

Each phase: C1 verify previous phase and freeze gate, C2..Cn build, docs/layout update, gate, one audit, close-out. Merge checkpoints freely when a phase is small; the checkpoint count in 03 is not a requirement.

## 4. Task-level edits to P0-P7 (summary)

| Item in 03 | Action |
| --- | --- |
| P0.C1.T4 Git alternative, P0 "Git missing" rule | Delete (R4) |
| P1.C1.T1, P1.C3.T3 no-Git clauses | Delete (R4) |
| P1.C6.T6(f), P2.C6.T5(f), P3.C6.T8(f), P4.C6.T9(f), P5.C6.T9(f), P6.C8.T5(f), P7.C7.T5(f) | Delete item (R4) |
| P1.C6.T7, P2.C6.T6, P3.C6.T9, P4.C6.T10, P5.C6.T10 | Fold into close-out checklist (R4) |
| P2.C6.T3, P3.C6.T6, P4.C6.T7, P5.C6.T7, P6.C8.T3, P7.C7.T3 | Replace with "confirm gate unchanged" and add `Pn.C1.T0` (R3) |
| P3.C6.T5, P4.C6.T6, P5.C6.T6, P6.C8.T2, P7.C7.T2 | Remove; moved to `G1.M` (R5) |
| P6 failure rule "No embedding provider", P6.C8.T4, S-G1-1, P7 preconditions | Amend for profiles (R2) |
| 01 gate result format, rule 10 | Simplify (R4) |

## 5. P8-P13: binding scope and likely cuts

Binding scope is 00 section 4. The right column lists cuts to decide at phase start; none is applied here.

| Phase | Likely cuts to confirm when the phase starts |
| --- | --- |
| P8 Graph | SVG graph view (ship the accessible table first); keep all traversal bounds |
| P9 Extraction | Local-model extraction adapter and its evals (rules-only first); simplify the two-layer consent model; separate derivations table |
| P10 Recall | Optional local intent router and its evaluation; keep the deterministic router, source blend and budget packing |
| P11 Consolidation | Scheduler, repetition summaries, skill drafting; keep dry-run, duplicate merge, stale archive, undo and the 2-independent-successes verification rule |
| P12 Hardening | Rate limiter, storage-full simulation, the 200 extra generated permission cases; keep the 210-cell matrix, loopback inventory, secret scan, deletion purge, DB-outage and worker-crash tests, clean-volume restore, upgrade rehearsal |
| P13 Packaging | Bundle import/export (candidate for an optional X4; note 00 lists it as a P13 output), restore-to-copy dashboard UI (keep the restore script); reuse G1-G3 steps inside G4 instead of a separate 16-step rebuild; keep package, setup/start/stop, runtime dashboard serving, MCP snippets, upgrade |

## 6. Decisions needed from the owner

1. R2: is `v0.1.0-keyword` / `v1.0.0-keyword` acceptable? This overrides 00 section 3 ("no default version tag").
2. R6: enable the optional owner checkpoints at G1 and G2? Default is off.
3. Section 5: confirm or reject each cut when its phase starts, especially P13 bundle import/export, which 00 lists as a key output.

## 7. What does not change

Phase order and release lines G1-G4; the task loop and 3-attempt rule; fallbacks per phase; the eval split and frozen-threshold rules; the security model (tokens, scopes, secret guard, audit chain); loopback-only; data-safety rules; migration and ADR numbering.
