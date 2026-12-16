# 02-open-questions.md

# Open Questions

Unresolved items, blockers, and known limits. Append; strike through when answered.
One list per state - do not add dated "update" sections that restate the lists above.

## Active

- **Bootstrap paradox** - the agent that builds yuzmemory needs memory to work well,
  but yuzmemory is not finished. This vault is the answer: it is the main memory
  system, not a stopgap. yuzmemory becomes its successor for storage and retrieval.
  Revisit when yuzmemory can hold this content.
- **Hot memory home** - `memory.md` currently resolves inside the agent install folder
  (`C:\Apps\gemnini\gemini-pc-agent-v1.7.0\memory.md`). It survives restarts but not a
  reinstall/move. Decide whether to move it outside the app folder. Scope: web agents
  load it through `agent_bootstrap`; OpenCode uses its global `AGENTS.md` instead and
  never reads `memory.md`.
- **Session-start enforcement** - nothing forces a web agent to read memory first. The
  `load obsidian` wiring (hot memory, `AGENT_RULES.md`) and the global `AGENTS.md`
  section are both in place, but no fresh-session readback has been exercised yet.
  Test once, then close this.
- **Concurrent writes (vault notes)** - two agents writing the same note means
  last-write-wins. Mitigation: append-only notes, one file per session, and `05-now.md`
  as the single rewrite file.
- **D1 SQLite vs PostgreSQL** - undecided, does NOT block the skeleton (phases are the
  same either way). Claude's view: keep SQLite while only the service writes (many
  agents are clients, one writer); the honest case for PostgreSQL is avoiding a later
  migration. The skeleton proves it with the 5-agents-at-once demo.
- **Plan gaps against his own rules, NOT yet in the proposal** - (a) no version rule
  (one version source, X.Y.Z counter, bump -> verify -> commit -> push, update the
  project's own AGENTS.md "Latest change" line, never commit generated output);
  (b) demos are commands he runs, but his rules have agents verify and leave the app
  open for him to look at; (c) checkpoints need his `make plan` contents: target
  folders, file ownership, contracts, preservation boundaries, cleanup, completion
  criteria; (d) the plan must carry his rules as its own text, because web agents
  still cannot read `.config` (the law is now in this vault, so point at `12`-`20`);
  (e) his rule removes completed temporary working plans after lasting facts move to
  durable docs: decide what that means for `steps\` and `steps-detailed\`.
- **Plan layers not written** - the skeleton exists only as a proposal. `plan\steps\`
  (checkpoints, by Claude) and `plan\steps-detailed\` (todo lists, by Gemini) do not
  exist. `plan\_draft\steps\` is raw material only and is deleted after approval.
- **Skeleton clean rewrite (Claude's job)** - rewrite `plan\01-skeleton-proposal.md` as
  a clean skeleton with a table mapping EVERY goal line (abilities 1-7, invariants 1-9,
  the definition of done, who uses it) to the phase and proof that deliver it; Auto and
  Manual both proven; end of the last phase = goal achieved; drop proposal extras the
  goal does not need. A different agent then reviews it against the goal.
- **Protocol still describes the old model** - `02-protocol.md` sections 1, 2 and 4
  assume one step file of rows with `Sx.0` demo rows and "stop and wait for go"; they
  need rewriting once the layers exist. Project `AGENTS.md` still lacks
  `06-operator.md` in its read order. Both come after the skeleton review.
- **App tree not shown anywhere** - the plan nowhere shows the target folder tree of
  the app itself (only hints in the protocol). Decide it in the skeleton or the first
  checkpoint, before any code.
- **Agent wiring must be proven, not assumed** - the goal already wires agents three
  ways (MCP server instructions, the OpenCode `AGENTS.md` playbook block, the paste
  block for web agents), and its loop starts at `memory_context`. What is missing is
  proof in the definition of done: nothing there shows that a connected agent actually
  loads memory at session start and actually saves at session end without being
  reminded. Vault Agent Memory failed exactly here - candidates had no obvious
  approval door and no agent was wired to read it, so it looked broken while the code
  was fine. Add to the skeleton and to the v1 scenario: one line per connected agent,
  showing it loaded the hot tier and saved something. The approval half needs no
  change - D8 and invariant 6 already default to Auto.

## Answered

- ~~Can two Google accounts share memory?~~ Yes - same server, same files; each account
  has its own OAuth grant only.
- ~~Does the 5-hour plan limit affect memory?~~ No - it limits usage, not storage.
  Memory is on this PC.
- ~~Old plan: settle P6/P7 micro-task strategy before kickoff~~ Moot (2026-12-15): old
  P0-P13 plan replaced by the lean plan in `C:\Apps\yuzmemory\plan\`.
- ~~Should the old plan stay as a reference?~~ No (2026-12-15): `plan\` is the single
  source; old ideas are rewritten into it, the old plan leaves the workspace after the
  new skeleton is approved. See `01-decisions.md`.
- ~~D2 server-rendered dashboard, D3 keyword search first~~ Approved by the commander
  (2026-12-15). See `01-decisions.md`.
- ~~Where the build stops~~ (2026-12-15) At the end of every detailed todo list
  (Claude's reading of his words).
- ~~Invariant 6: do learned items wait for approval~~ (2026-12-15) No: agents apply them
  at once, he reviews afterwards with undo. `00-goal.md` changed on approval (D8).
- ~~Handoff key and handoff collision~~ (2026-12-15) Project + task.
- ~~How yuzmemory Skills relate to Yuzskill~~ Superseded (2026-12-16): Yuzskill was
  dissolved. Its surviving content is vault notes `12` and `13`; the MCP server,
  skills collection and receipts are deleted. It is not "baked into yuzmemory later".
- ~~Project scoping per agent, not per task; no demo of two agents on two projects~~
  Addressed in the proposal: S2 demo (d) - carried into the clean rewrite.
- ~~Skeleton proposal awaiting the commander's review~~ Superseded (2026-12-15): the
  proposal is being replaced by a clean rewrite, not approved as-is.
- ~~Five assumptions to confirm with the commander~~ Superseded (2026-12-15): they are
  no longer his to answer. They are technical choices Claude makes inside the
  skeleton (shared space, archive vs hard-delete, the trust ladder, phase ids and
  names, D1 default). He sets the goal only.
- ~~Text that must change in `00-goal.md` when the proposal is approved~~ Done
  (2026-12-15, D8 and goal-update rows in `01-decisions.md`). The goal is read-only
  again.
- ~~Skeleton gaps: web agent demo, OpenCode demo, what "agents learn" is proven as,
  probes, 5 agents at once~~ Addressed in the proposal (S2 demos (a) to (d), S4 proof of
  learning = same task run twice, probes in rule 6). Carried into the clean rewrite.
