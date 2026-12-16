# 05-now.md

# NOW - current work (vault handoff)

**Read this second, right after `00-index.md`. Then read `06-operator.md`.**

This is the **only file in the vault that gets overwritten instead of appended.** Whoever
finishes a chunk of work rewrites it, so the next session - different chat, different
agent, different day - knows what to do without the operator explaining.

It holds the **vault's** work: memory, law, and the state of the vault itself. A project
keeps its own handoff in its own folder - for `yuzmemory` that is
`C:\Apps\yuzmemory\HANDOFF.md`. The vault keeps memory and law; a project's next step
lives with the project.

_Last updated: 2026-12-16 by OpenCode (local session)_

## What changed 2026-12-16 - this vault became the system of record

- **Yuzskill is gone.** The MCP server, `.agents\skills\`, `skill-map.json`,
  `router.py`/`server.py`/`state.py`, `.venv` and `C:\Users\YUZHA\Yuzskill` are
  deleted. There is no `skills_begin`, `skills_status`, or `skills_catalog` call
  anywhere. Do not try to use them.
- **Engineering law now lives here** as notes `12`-`20`. `.config\opencode\rules\`
  no longer exists. `AGENTS.md` triggers read these vault paths.
- **This vault is the main memory system**, not scaffolding around the build. It is
  what makes building yuzmemory possible. yuzmemory becomes its successor for
  *storage and retrieval*; until then, an agent's memory lives here.
- **Handoffs follow the owner.** This file covers the vault. The yuzmemory project
  handoff is `C:\Apps\yuzmemory\HANDOFF.md`, at the project root.
- Decision record: the `2026-12-16` rows in `01-decisions.md`.

## In flight

- Vault restructure is finished: Yuzskill dissolved into notes `12` and `13`, rules
  moved in as `14`-`20`, `21-AGENTS.md` mirroring the global `AGENTS.md`, and the
  `explain`, `make plan`, `execute`, `check` keyword definitions in place.
- No vault note is half-written. Nothing is waiting on another agent.

## Next

1. `load obsidian` is wired in global `AGENTS.md` and defined in `00-index.md`. A
   fresh-session readback has still not been exercised end to end. Test it once, then
   close the open question in `02-open-questions.md`.
2. The yuzmemory plan's open set continues in `02-open-questions.md` (Active), and is
   worked from `C:\Apps\yuzmemory\HANDOFF.md` - not from this file.

## Blocked

- Nothing.

## Files that matter right now

- `00-index.md` - the map and the `load obsidian` sequence.
- `06-operator.md` - who he is, the four keywords, how to explain and ask.
- `10-operating-rules.md` - the short-form law for every agent on this PC.
- `12`-`20` - the full engineering law.
- `01-decisions.md` and `02-open-questions.md` - the running record.
- `C:\Apps\yuzmemory\HANDOFF.md` - the yuzmemory project's own handoff.

## How to continue without asking the operator

Read this file, then only the note your task names. If the task is yuzmemory work, open
`C:\Apps\yuzmemory\HANDOFF.md` and follow its "Next". Do not ask "what should I do
next", and do not hand the commander technical choices.

Vault rules, locations, machine constraints and how he works are owned by `00-index.md`,
`04-where-things-are.md`, `06-operator.md` and `10-operating-rules.md`. Do not restate
them in this handoff.
