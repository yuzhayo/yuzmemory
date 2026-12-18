# HANDOFF - YuzMemory

The project's handoff. **Overwrite this file; do not append to it.** Whoever finishes a
chunk of work rewrites it, so the next session - different chat, different agent,
different day - knows what to do without the commander explaining.

The vault at `C:\Apps\obsidian\vault` holds memory and engineering law. Its `02-state\05-now.md`
is the latest-work board across all projects (this project owns one row there), not this
project's handoff. Read this file for what yuzmemory is doing;
read the vault for how to work and who the commander is.

_Last updated: 2026-12-19 by Gemini Web_

## Product in one line

A shared brain for the commander's agents (OpenCode local; Gemini, GPT, Claude on the web
through the PC agent) on this PC. Agents save and recall memory and skills so they improve
with use; the commander reviews from a web dashboard at `http://127.0.0.1:6699`. At the
end it absorbs the Obsidian vault, which then retires. Command and tool name: `yuzmemory`.

Current job: the PLAN, not the app. Build has NOT started. The commander invests heavily
in planning and has not approved a build proposal because he knows something is still
missing. Read the real plan files before answering; never guess. Who he is and how to
work with him: vault `01-law\06-operator.md`.

## What changed 2026-12-19

- **Goal & skeleton locked (`LOCKED`, read-only `+R`) and all 3 technical plan gaps
  closed (commander-approved):**
  - **Version rule (Citadel concept):** Single checked-in `VERSION` file at repo root
    (`X.Y.Z` bounded counter per `14-change-completion.md`, read dynamically by
    `pyproject.toml`, `/health`, CLI, MCP, and scripts; tag-aware `scripts\version.ps1`
    using `max(VERSION, git v* tags)`; fixed preflight order: verify -> bump `VERSION` +
    update `AGENTS.md` `Latest change` -> verify version -> commit -> push; never commit
    generated output). Written into `.opencode\agents\yuzmemory.md` and `AGENTS.md`.
  - **Root folder tree & file ownership (`MAP.md`):** Created `C:\Apps\yuzmemory\MAP.md`
    at the repo root mapping current layout, S1-S8 target folders, and enforced
    ownership boundaries (`store\` sole SQL/SQLite owner; `web\`, `mcp\`, `cli\`,
    `plugin\` strict clients of `api\`; `recall\` sole ranking/capping/small-talk engine).
    Replaced all `docs\MAP.md` references with `MAP.md`.
  - **Post-build plan archive:** Keep `plan\checkpoints\` tracked during S1-S8; after
    `v1.0.0` ships and is tagged, move `plan\checkpoints\` into
    `.agents-temp\plan-archive-v1.0.0\` (retained on disk until the commander says to
    delete it; immutable copy kept in tag `v1.0.0`).
  - **Plan lock:** Marked `plan\00-goal.md` and `plan\01-skeleton.md` `LOCKED` and
    applied read-only `+R` to both files.
- Applied all findings from the Superpowers builder review (5 commander-approved decisions
  all chosen as **(a)**, plus Blocker 5, Top 5 Review Focus proofs, missing S5/S6
  dashboard proofs, and optional add-on dependency fixes) across `plan\00-goal.md`,
  `plan\01-skeleton.md`, `.opencode\agents\yuzmemory.md`, `AGENTS.md`, and this handoff:
  1. **Manual mode clarity (Decision 1a):** Everything agents add or learn (including
     plain and pinned saves) waits in the Inbox on Manual — except handoffs, which always
     go live immediately (versioned) so fresh sessions never start cold.
  2. **Post-trial vault & bridge retirement (Decision 2a):** During the 7-day real-use
     check, the vault stays writable and `obsidian-bridge` stays disabled (not deleted) so
     rollback is lossless; both retire only after the real-use check passes.
  3. **Named write allowlist (Decision 3a):** Manual Safety rule 1 (and project
     `AGENTS.md`) now explicitly allowlists backed-up external targets for S1 (per-user
     login auto-start), S4 (OpenCode plugin slot), and S8 (OpenCode global rules + mirror,
     PC-agent `AGENT_RULES.md`/`memory.md`, `obsidian-bridge`, and post-trial vault
     read-only bit).
  4. **Project + optional task handoffs (Decision 4a):** One default project handoff loads
     in full (trimmed with truncation marker if long, full text on demand); optional named
     task handoffs appear as a name-only list loaded on demand.
  5. **Cross-project warm start after vault retirement (Decision 5a):** Hot context
     includes a pinned shared operator-rules digest (imported from `01-law/06-operator.md`
     at S8) and an auto-built cross-project latest-work list from active project handoffs,
     so project-less web sessions start warm like `load obsidian` today.
  6. **Real-use measurability & Review Focus proofs:** Added structured S4 auto-recall
     logging and S6 playbook ID citations (Blocker 5); added proofs for messy everyday
     prompts (S4), login auto-start + mid-write kill + live backup + one-line offline
     notice (S1/S4), long handoff + grown skill index against cap (S3/S6), canonical
     project resolution across subfolders/casing/worktrees (S2), secret guard across every
     write path + unbreakable untrusted wrapper (S2-S6), idempotent S8 vault import,
     missing S5/S6 dashboard proofs (create-agent token shown once, Health metrics,
     clean-boot Auto default & switch on Health), D1-D11 approval status, and corrected
     `O3`, `O4`, `O7`, `O8`, `O14` dependencies.

## What changed 2026-12-18

- D1 stays SQLite; S1 now requires one data-access layer (the only code that touches the
  database) with a boundary check, so the later PostgreSQL swap (O11) stays contained.
  Open-questions wording cleaned to the eight-phase numbering.
- Reopened `plan\00-goal.md` and `plan\01-skeleton.md` (unlocked while the commander is
  still adjusting the plan before locking for checkpoint expansion) and applied three batches of
  commander-approved refinements that preserve all 11 invariants and five screens:
  1. **Four Hermes-inspired additions:** hot-tier hard size cap + fullness meter (S2, S5),
     lightweight skill index in hot context (S4), commander lock on curated skills and
     memory rules (S2–S5), and chronological learning timeline in Inbox Auto view / S3.
  2. **OpenCode per-turn auto-recall (S2, S6):** adopted the proven
     `C:\Apps\obsidian\opencode-bridge` pattern (bounded keyword auto-recall across
     project + shared scope, quiet on small talk, pausable globally or per project,
     fail-open, untrusted-data framing) and tied `obsidian-bridge` retirement to S6.
  3. **Contradiction fixes, v1.0 usability/proofs, and optional scope (`O1-O14`):**
     versioned active handoffs (obeying Invariant 3), built-in shared scope readable by
     all projects, commander locks blocking all agent edits (Auto, tidy, and explicit),
     clear permanent confirmed owner hard-delete vs. undoable non-delete corrections,
     real client wiring proof for OpenCode + web-agent `yuzmemory` CLI, Memory "Test
     recall" preview box, S6 vault exclusion filter (`08-sessions/`, `21-AGENTS.md`,
     `README.md`, `.obsidian/`, `.trash/`) and web-agent PC-agent bootstrap repointing,
     `O6` clarified as proposals-only even on Auto, plus new optional add-ons `O13`
     (Markdown mirror / vault export) and `O14` (native PC-agent `agent_bootstrap`
     auto-recall hook). Updated `.opencode\agents\yuzmemory.md` references to `O1-O14`.
  4. **Phases split and renumbered, S1-S8:** the old S2 was too big, so it is now S2
     Remember (store and doors), S3 Start warm (hot context and handoff) and S4 Push
     (OpenCode plugin with per-turn auto-recall). The old S3-S6 became S5 Review, S6 Learn,
     S7 Tidy and S8 Absorb and ship. The S-numbers in batches 1-3 above and in the
     2026-12-16 notes below use the old S1-S6 numbering. Exit proofs are now run and
     reported by agents; the commander may re-run them but is never required to (skeleton
     Rule 2). Ability 8, D10 and S4 now say yuzmemory follows the behavior `obsidian-bridge`
     proved, through its own plugin, not its code. S8 points to the goal's definition of
     done as the final scenario.
  5. **Real-use check added:** the goal now has a short check, run on about one week of
     real work after the build, as the last gate of S8 (warm start, saves on its own, reuse
     across agents, quiet recall, self-maintaining). Agents run it; the commander may re-run
     it.
  6. **Cleanup:** `docs\` (the old P0-P13 plan and the review bundle, 545 files) was
     removed from the working tree. It is kept in git tag `plan-archive-2026-12-18`,
     pushed to origin together with the commits.
  7. **Rename: "steps" became "checkpoints":** the layers are now goal, phases, checkpoints,
     todos. Paths are `plan\checkpoints\Sx-<phase>.md` and
     `plan\checkpoints\Sx.y-<checkpoint>.md`; IDs stay Sx.y and Sx.y.z. Skill steps ("full
     steps load on demand") and the verb "steps in" are unchanged. Rename only; no other plan
     change.
  8. **Review fixes applied (commander-approved):** a different-agent review found gaps and
     the fixes went in the same day. A learned fact now reaches other agents through
     per-turn auto-recall (or hot context when pinned, with an optional pin flag, and the
     playbook limits pinning to what every session needs); the Skills screen is built in S6;
     after a failure report an agent proposes version 2; missing proofs were added to S1-S4
     and S6-S8 (loopback-only listener, untrusted marker, log scan, shared-scope write
     refusal, Manual reject, merge undo, zero vault reads on OpenCode plus repointed
     `AGENT_RULES.md`/`memory.md` check for web agents); the web-agent live proof is a
     scripted CLI run proving the command path, with real web sessions checked from the logs
     in real-use check item 1; the real-use measures (relevant, used, repaired by hand) are
     defined in the goal. Not applied: the review's "takes from previous" structure fix and
     its deferred checkpoint-expansion items.

## What changed 2026-12-16

- The goal was refined after the `docs\consolidated-options\` review: the learning loop is
  the product; the habit is pushed at session start; the vault is absorbed at the end and
  then retires. Abilities 1-10, invariants 1-11, decisions D1-D11.
- `plan\01-skeleton.md` was rewritten as six phases, S1-S6, with explicit handoffs, exit
  proofs and a goal-coverage table. The end of S6 is the goal achieved. Absorption is S6.
- `README.md` and `02-protocol.md` were merged into the `yuzmemory` agent at
  `.opencode\agents\yuzmemory.md`; the skeleton proposal was retired. Both old files and
  the proposal are removed from `plan\`; copies stay in the review bundle.
- The merged manual moved out of `plan\` into that agent, so `plan\` now holds only the
  locked goal and the locked skeleton. One file, one job. A pre-move copy is in the bundle
  as `sources\v3\yuzmemory-manual.md`.
- The plan is finished before the build starts: all phases, then all checkpoints, then all
  todos. Expansion is not just-in-time anymore.
- Project `AGENTS.md` was reduced to the local restriction layer and points at the agent file.
- Committed and pushed on 2026-12-16: the plan, the manual, this handoff, the review
  bundle, and the `.docs\` -> `docs\legacy-plan\` move.

## ROLES (the commander's words, most important rule right now)

- The commander sets the GOAL (`plan\00-goal.md`, LOCKED, read-only).
- Claude designs the SKELETON (`plan\01-skeleton.md`, LOCKED, read-only): the phases,
  where the end of the last phase = goal achieved. Every technical choice in it is
  Claude's to make and to write down. **Never ask the commander to decide technical
  things.** Only product behavior is his, and the goal already holds it.
- A DIFFERENT agent reviews whether the phases really reach the goal (done: reviewed and
  patched 2026-12-18/19).
- Only after that review passes and the commander locks the plan does it expand into
  checkpoints and todos. Writing those is NOT Claude's job by default.

## OPERATING MODEL (commander's words)

yuzmemory is used by AGENTS. Agents load it, write it and operate it (save, update, tidy,
maintain). The commander does NOT touch the database or the data. He opens the dashboard
to READ and REVIEW, and steps in when something looks wrong. Consequences: dashboard is a
window first; everything it can do an agent can do through the tools; every agent action
leaves a reviewable trace with undo; the system runs unattended; several agents calling
at once is normal load, with one service process owning writes.

## In flight

- The plan has phases. Checkpoints and todos are NOT written yet. Build has NOT started: no
  source code, no `src`, `scripts`, `data` or `docs\journal.md`.
- The `yuzmemory` OpenCode agent at `.opencode\agents\yuzmemory.md` carries the manual:
  expansion brief, task loop, safety and build rules. Select it for plan or build work.
- The old plan and the review bundle are gone from the working tree; they live in git tag `plan-archive-2026-12-18`. Do not read or execute them in build sessions.

## Current file tree

```
C:\Apps\yuzmemory\
  AGENTS.md  HANDOFF.md  MAP.md  .git\  assets\  .agents-temp\  desktop.ini
  .opencode\agents\yuzmemory.md   the yuzmemory agent: manual, expansion brief, version/archive/build rules
  plan\
    00-goal.md               LOCKED (read-only +R)
    01-skeleton.md           LOCKED (read-only +R): eight phases S1-S8
```

## Decisions status

- D1-D11: all commander-approved (D1 SQLite 2026-12-18; D2-D3 and D8 approved 2026-12-15;
  D4-D7 and D9-D11 confirmed 2026-12-19 with Superpowers review fixes).
- D8 Auto/Manual: approved, default Auto. Manual holds all agent saves and learned items
  (including pinned saves) in the Inbox, except handoffs, which always go live immediately
  (versioned).
- D9 absorption: the vault is the interim record; S8 imports it idempotently with
  identity, path and links (skipping `08-sessions/`, `01-law/21-AGENTS.md`, `README.md`,
  `.obsidian/`, `.trash/`, placing global rules/facts in shared scope and pinning a short
  `06-operator.md` digest), repoints OpenCode rules and web-agent PC-agent bootstrap
  pointers, proves parity (including auto-recall and project-less warm start), disables
  (without deleting) `obsidian-bridge` while keeping the vault writable through the 7-day
  real-use check, then removes `obsidian-bridge` and sets the vault read-only only after
  the real-use check passes.
- D10 push: the loop is pushed, not hunted (playbook with pinning and ID citation +
  OpenCode V2 plugin delivering hot context plus bounded per-turn keyword auto-recall,
  pausable globally or per project, logged, following the behavior `obsidian-bridge`
  proved, through its own plugin).
- D11 optional scope: O1-O14 and additive record abilities are inside the product but
  outside v1.0; never on by default, never breaking an invariant.
- Settled: port 6699 on 127.0.0.1; command `yuzmemory`; the build stops at the end of
  every phase demo and reports; Yuzskill is dissolved (vault notes `12` and `13`).

## Next

All plan decisions (D1-D11, real-use check numbers, Superpowers review decisions 1a-5a)
and pre-expansion technical gaps (`MAP.md`, Citadel-concept `VERSION` rule, post-build
`.agents-temp` archive rule) are closed, and `plan\00-goal.md` + `plan\01-skeleton.md`
are **LOCKED (read-only `+R`)**.

1. On the commander's word ("expand"), expand the whole plan as the `yuzmemory` agent:
   every phase S1-S8 into checkpoint maps (`plan\checkpoints\Sx-<phase>.md`), then every
   checkpoint into todo lists (`plan\checkpoints\Sx.y-<checkpoint>.md`). No code until
   expansion is finished.
2. A different agent reviews the expanded checkpoints and todos against the locked goal
   and skeleton; fix anything it finds.
3. Then the build starts, and stops at the end of every phase demo to report.

## Blocked

- Nothing.

## Practical notes

- Everything under `plan\`, `.opencode\agents\`, `MAP.md`, `AGENTS.md` and this handoff
  is tracked. `.gitignore` keeps `.agents-temp\`, `desktop.ini`, runtime `data\` and
  `logs\`, and database files out of git.
- Project rules, the read order for the plan and the PowerShell/ASCII constraints are
  in this folder's `AGENTS.md`, not repeated here.

## Files that matter right now

- Vault `01-law\06-operator.md` - who he is and how to work with him.
- Vault `01-law\12`-`22` - the engineering law and skill rules, triggered from `AGENTS.md`.
- `MAP.md` - root folder tree and file ownership contract.
- `plan\00-goal.md` - the refined goal (LOCKED 2026-12-19, read-only `+R`).
- `plan\01-skeleton.md` - eight phases S1-S8 with handoffs, coverage, and add-ons O1-O14 (LOCKED 2026-12-19, read-only `+R`).
- `.opencode\agents\yuzmemory.md` - the `yuzmemory` agent: manual, expansion brief, version/archive/build rules.
- Git tag `plan-archive-2026-12-18` - the old plan and the review bundle behind the choices (reference only).

## How to continue without asking the operator

Read this file, then only the plan file your task names. The next action is written
above - do not ask "what should I do next", and do not hand the commander technical
choices. If this file is wrong or stale, rewrite it.
