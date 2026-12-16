# YuzMemory Plan (v3)

Status: goal and skeleton are LOCKED. Protocol is in. Micro-task expansion is NOT done yet (to be written by another agent).
Written: 2026-12-15. Build has not started. Replaces the old plan, now archived in `..\docs\legacy-plan\` (reference only - do not execute it).

## One line

A shared brain for my AI agents on my PC. Agents write down what they learn and look it up next time, so they get better the more I use them. I command it from a web page at `http://127.0.0.1:6699`.

## Files

| Path | Job | State |
|---|---|---|
| `README.md` | This map, status and the expansion brief | Editable |
| `00-goal.md` | Goal, abilities, learning loop, UI, invariants, decisions D1-D7 | LOCKED |
| `01-skeleton.md` | Five steps S1-S5 with demos, plus optional add-ons O1-O12 | LOCKED |
| `02-protocol.md` | Build rules: task loop, failure, demo-first, safety, vault duties | Editable (changes to decisions or step order go to the commander) |
| `_draft\steps\` | Early non-binding draft of micro-task rows. Reference only; the expander may reuse or discard it | Not part of the plan |

## Expansion brief (for the agent that writes the micro-tasks)

1. Read `00-goal.md`, `01-skeleton.md` and `02-protocol.md`. Do not edit the first two. If something must change, write a proposal for the commander instead.
2. Write one file per step: `steps\S1-...` to `steps\S5-...`. Each is a table with ID, task, done-when. A done-when must be a check a command can run.
3. The first row of every step writes that step's demo script, which fails until the step is built.
4. Keep it lean: no extra gates, hashes or audits beyond what the demo and the tests need. Roughly 8 to 16 rows per step.
5. Do not rewrite `02-protocol.md`. Follow it. Propose changes instead.
6. Add-ons (O1-O12 in the skeleton) stay out of the steps. Describe an add-on only when it is about to be built.
7. Expand a step just in time: S1 first, the next one only after the previous demo passes.

## Open items before the build starts

1. Commander confirms D1-D3 (SQLite, server-rendered dashboard, keyword search first). Still open.
2. Done: `AGENTS.md` in the repo root now points here.
3. Done: the old `.docs\` folder is archived at `..\docs\legacy-plan\` and must never be executed.