# S2 - Remember

Goal: agents save and recall memory across sessions and identities, through MCP (OpenCode) and the `yuzmem` command (web agents via the PC agent).
Depends on: S1 passed.
Protocol: `..\02-protocol.md`.

## Commander demo (about 5 minutes)

1. Agent A (token A, project P) saves a fact, a decision and an event.
2. Agent B (token B, separate process) searches and gets them, with source (agent and time).
3. A updates the fact; the old version is still in history.
4. Agent C, not allowed on project P, is refused.
5. A secret in a save is rejected.
6. Restart keeps everything; backup then restore into scratch matches.

## Tasks

| ID | Task | Done when |
|---|---|---|
| S2.0 | Write `scripts\demo-s2.ps1` first (the six demo items) | Runs and fails until S2 is built |
| S2.1 | `agents\`: create and revoke an agent; token shown once (32 random bytes), stored as SHA-256; Bearer auth dependency; tokens saved for the CLI in `data\tokens\<agent>.token` | Tests: valid token passes; wrong or revoked token gets 401; the token never appears in the DB or logs in plain text |
| S2.2 | Projects and access: an agent may use only its listed projects plus `shared` | Test: cross-project read and write by an agent without access gets 403 |
| S2.3 | `core\secrets.py`: write-path guard (private keys, common API key shapes, bearer tokens, `password=` style assignments) and log redaction | Fixture of 30 fake secrets: all rejected. 30 normal sentences: all accepted |
| S2.4 | `migrations\0002_memory.sql`: memories with kinds fact, decision, event, preference, note, handoff; FTS5 index kept in sync by triggers; status active, superseded, archived | Tests: insert, update and delete keep the FTS index in sync |
| S2.5 | Memory service: save, get, update (creates a new row, old row becomes `superseded`, chain is linked), archive, owner-only hard delete | Tests for each; history chain readable; hard delete makes the item unfindable by search |
| S2.6 | Search: bm25 ranking, filters (project, kind, status), query sanitizer, snippet, why-matched, source, bounded limit | Seed corpus of 20 notes: at least 7 of 8 known queries return the expected note in the top 3; odd input (quotes, punctuation, `AND OR *`) never crashes |
| S2.7 | Handoff: `handoff_set` and `handoff_get`, one per project, overwritten, records agent and time | Second set replaces the first; get returns the latest with time and agent |
| S2.8 | `memory_context(project)`: pinned memories plus the handoff, hard size cap (default 4000 characters) | Test: cap respected; pinned items come first |
| S2.9 | REST `/v1` routes for all of the above, JSON error model, pagination bounds, one audit row per write | API tests pass; `/openapi.json` is served |
| S2.10 | MCP server (stdio, official SDK, exact pin) as a thin REST client using the agent token. Tools: `memory_context`, `memory_save`, `memory_search`, `memory_get`, `memory_update`, `memory_archive`, `handoff_get`, `handoff_set`. Recalled text is marked as untrusted data. Server instructions carry playbook v0 (see S4.10) | Harness lists tools with schemas; each tool called once; with the backend down the tool returns a clear error and does not crash |
| S2.11 | `yuzmem` CLI: `context`, `save`, `search`, `get`, `update`, `handoff`; JSON output; reads the token from `data\tokens\` | CLI save then search finds it; wrong token exits non-zero |
| S2.12 | `scripts\connect-opencode.ps1` prints the OpenCode MCP config snippet (never edits the commander's config by itself) | Spawning the printed command over stdio completes an MCP handshake |
| S2.13 | `docs\PLAYBOOK-web.md`: paste block for Gemini, ChatGPT and Claude Web with the exact `yuzmem` command forms they run through the PC agent | A test runs those exact commands in a shell and they work |
| S2.14 | Close the step | `demo-s2.ps1` and tests green, `docs\MAP.md` correct, tag `step-2-pass`, vault updated, report sent, STOP. From now on build agents also save decisions and handoffs with `yuzmem` |
