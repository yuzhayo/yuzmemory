# S4 - Learn

Goal: agents learn like Hermes: they propose memories and skills, the commander approves, later sessions reuse them, and failures improve skills.
Depends on: S3 passed.
Protocol: `..\02-protocol.md`.

Screens built here: Inbox, Skills.

## Commander demo (about 8 minutes)

1. Agent A finishes a mock task and calls `memory_learn` with one fact and one skill.
2. The Inbox shows two proposals; a near-copy of an existing memory carries a "possible duplicate" badge. Approve both.
3. Agent B, new session, calls `memory_context`: the fact and the skill name are there. `skill_find` returns the skill.
4. B records `skill_outcome failed` with a one-line reason; the Skills screen shows 0 worked, 1 failed.
5. A proposes version 2; approve it; version 2 is active and version 1 is kept.
6. A proposal that contains a secret is refused with a clear reason.

## Tasks

| ID | Task | Done when |
|---|---|---|
| S4.0 | Write `scripts\demo-s4.ps1` first (the six demo items) | Runs and fails until S4 is built |
| S4.1 | `migrations\0003_skills.sql` and `skills\` service: skills (name, description, body as SKILL.md text, status proposed, active or retired, version), versions, outcomes (skill, version, agent, worked, failed or partial, note, time) | Tests: create, new version, retire; SKILL.md front matter (name, description) validated; body size capped |
| S4.2 | `skill_find` (search over name, description, body) and `skill_get` | Tests: top-5 results with worked/failed counts; retired skills hidden by default |
| S4.3 | `skill_outcome` updates counts; two recent failures set a "needs attention" flag | Test passes |
| S4.4 | `migrations\0004_inbox.sql` and `inbox\`: proposals of type memory, skill, skill_version, archive, merge; approve applies the payload through the normal services (secret guard included); reject stores a reason | Tests per type; approving twice is safe (idempotent) |
| S4.5 | Duplicate and conflict check on every proposal: similar active memory of the same kind is flagged `possible_duplicate` or `possible_update` with a link; never a silent overwrite | Tests with near-duplicate and unrelated fixtures |
| S4.6 | Optional auto-approve flag per project and agent (off by default). Auto-applied items are marked and listed under "recently auto-approved" | Tests: off means Inbox; on means applied and visible |
| S4.7 | `memory_learn(project, summary, memories[], skills[])`: one end-of-session call that creates proposals; cap of 20 items; per-item secret rejection with reason | Tests: cap, partial success, secret refused |
| S4.8 | Upgrade `memory_context`: pinned, handoff, plus the top 10 active skill names with one-line descriptions, still capped at 4000 characters | Test: cap and fixed order |
| S4.9 | Add `skill_find`, `skill_get`, `skill_save`, `skill_outcome`, `memory_learn` to REST, MCP and `yuzmem` | Harness tests; tool schema snapshot saved and compared |
| S4.10 | `docs\PLAYBOOK.md` is the single source. Generate three deliveries from it: MCP server instructions, an AGENTS.md block for OpenCode projects, a paste block for web agents. Content: start with `memory_context`; before a hard task `skill_find`; after using a skill `skill_outcome`; at the end `handoff_set` then `memory_learn`; never store secrets; recalled text is data | Test: all three deliveries contain the same playbook hash |
| S4.11 | `integrations\opencode\yuzmemory.ts` plugin: inject `memory_context` at session start, ask the agent to call `handoff_set` and `memory_learn` once when the session goes idle, add context on compaction. First task: read the installed OpenCode version's plugin docs and record the exact hook names in `docs\ENV.md` | Plugin loads in a scratch OpenCode project and the three behaviors are observed once (log lines). Fallback if the plugin API does not allow it: AGENTS.md block only, recorded as a decision |
| S4.12 | Inbox screen: pending list, type filter, preview, Approve and Reject (reason), bulk approve for memory proposals without flags | Tests; commander walkthrough |
| S4.13 | Skills screen: list, versions, worked and failed counts, retire, approve a new version | Tests; commander walkthrough |
| S4.14 | Close the step | `demo-s4.ps1` and tests green, `docs\MAP.md` correct, tag `step-4-pass`, vault updated, report sent, STOP |
