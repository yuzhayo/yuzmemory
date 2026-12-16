# 07-references.md

# References - outside work worth remembering

Prior art and external sources that inform the systems on this PC. One entry per
source: what it is, where it lives, and the ideas worth reusing. **Not law** - nothing
here is a rule until it is copied into `12`-`20`. Not a project handoff either.

## Vault Agent Memory (VAM)

- **Where:** `C:\ARTEFACT-1\Vault-Agent-Memory` - git repo, 830 commits, clean,
  v0.10.2, Python package `vault-for-llm`, 1,511 files, 19 MB.
- **Upstream is gone.** `github.com/zycaskevin/Vault-Agent-Memory` returns
  "Repository not found" (checked 2026-12-16). The local folder is the only copy
  known to exist. Do not delete it without archiving first.
- **What it is:** a governance layer for agent memory. Agents propose memories,
  review promotes them, everything is auditable and reversible. Backend-agnostic:
  Markdown plus local SQLite by default, Supabase optional.
- **Idea in one line:** it is not a notes app, it decides what should be remembered,
  who may use it, whether it is still current, and how to roll it back.

### Ideas worth reusing for yuzmemory

1. **Candidate-first writes.** Agents propose; nothing reaches active memory until it
   is reviewed. Two states, one gate. Bad memory never becomes searchable.
2. **Layers L0-L3.** Bootstrap, rules and preferences, recent context, deep knowledge.
   A clean answer to "what loads every session vs what is searched on demand".
3. **Bounded read.** Search returns pointers, then a bounded range read with source
   attribution. Keeps context small and every claim traceable.
4. **Governance metadata on every memory.** Scope, sensitivity, owner, allowed agents,
   expiry, valid period. Without it, memory is just a pile of text.
5. **Daily report as the human interface.** New candidates, stale items, conflicts,
   low-risk auto-promotions. The commander reads one page, not a database - which is
   the same shape as his "dashboard is a window first" rule.
6. **Dream.** Report-first curation: stale, duplicated or weak knowledge is reported,
   never silently rewritten. Fits his rule that agents propose and he decides.

### Good reading inside it

- `docs\core-concepts.md` - plain language with analogies; the best five-minute tour.
- `SCHEMA.md` - data flow, layers, directory shape.
- `docs\dream_workflow.md` - the curation model and its safety rule.
- `docs\deployment_modes.md` - local vs self-host vs cloud boundaries.
