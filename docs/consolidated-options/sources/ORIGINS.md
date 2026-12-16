# Where each copy came from

Every file in this folder is a copy. The original still sits at the path on the right. The report itself is the only file that moved.

Relative links inside a copied file still assume its original folder. Use the original for live paths; these copies are for reading.

| Bundle path | Original path | How |
|---|---|---|
| `v1\AGENT_MEMORY_OS_PROJECT_SUMMARY.md` | `C:\Users\YUZHA\Downloads\AGENT_MEMORY_OS_PROJECT_SUMMARY.md` | Copied |
| `v1\AGENT_MEMORY_OS_BUILD_PLAN.md` | `C:\Users\YUZHA\Downloads\AGENT_MEMORY_OS_BUILD_PLAN.md` | Copied |
| `v2\Agent Memory OS — Autonomous Build Plan (v2).md` | `C:\Users\YUZHA\Downloads\Agent Memory OS — Autonomous Build Plan (v2).md` | Copied |
| `v2\agent_memory_os_plan_fixes.md` | `C:\Users\YUZHA\Downloads\agent_memory_os_plan_fixes.md` | Copied |
| `v2\agent_memory_os_plan_fixes (1).md` | `C:\Users\YUZHA\Downloads\agent_memory_os_plan_fixes (1).md` | Copied |
| `v2\agent_memory_os_plan_fixes (2).md` | `C:\Users\YUZHA\Downloads\agent_memory_os_plan_fixes (2).md` | Copied |
| `v2\legacy-plan\` | `C:\Apps\yuzmemory\docs\legacy-plan\` | Copied, 254 files |
| `v3\README.md` | `C:\Apps\yuzmemory\plan\README.md` | Copied |
| `v3\00-goal.md` | `C:\Apps\yuzmemory\plan\00-goal.md` | Copied |
| `v3\01-skeleton.md` | `C:\Apps\yuzmemory\plan\01-skeleton.md` | Copied |
| `v3\01-skeleton-proposal.md` | `C:\Apps\yuzmemory\plan\01-skeleton-proposal.md` | Copied |
| `v3\02-protocol.md` | `C:\Apps\yuzmemory\plan\02-protocol.md` | Copied |
| `v3\_draft\steps\S1..S5` | `C:\Apps\yuzmemory\plan\_draft\steps\` | Copied, 5 files |
| `v3\repo-AGENTS.md` | `C:\Apps\yuzmemory\AGENTS.md` | Copied, renamed so it is not loaded as instructions |
| `v3\HANDOFF.md` | `C:\Apps\yuzmemory\HANDOFF.md` | Copied |
| `built-v2\BUILD_PLAN.md` | `C:\VSCODE\agent-memory-os\BUILD_PLAN.md` | Copied |
| `built-v2\VERSION` | `C:\VSCODE\agent-memory-os\VERSION` | Copied |
| `built-v2\STATUS.md` | `C:\VSCODE\agent-memory-os\docs\STATUS.md` | Copied |
| `built-v2\MCP_TOOLS.md` | `C:\VSCODE\agent-memory-os\docs\MCP_TOOLS.md` | Copied |
| `built-v2\v0.1.0.md` | `C:\VSCODE\agent-memory-os\docs\releases\v0.1.0.md` | Copied |
| `built-v2\p6-release.json` | `C:\VSCODE\agent-memory-os\docs\evidence\p6\release-2026-12-13t190716z.json` | Copied |
| `vam\README.md` | `C:\ARTEFACT-1\Vault-Agent-Memory\README.md` | Copied |
| `vam\pyproject.toml` | `C:\ARTEFACT-1\Vault-Agent-Memory\pyproject.toml` | Copied |
| `vam\SCHEMA.md` | `C:\ARTEFACT-1\Vault-Agent-Memory\SCHEMA.md` | Copied |
| `vam\LICENSE` | `C:\ARTEFACT-1\Vault-Agent-Memory\LICENSE` | Copied |
| `vam\CHANGELOG.md` | `C:\ARTEFACT-1\Vault-Agent-Memory\CHANGELOG.md` | Copied |
| `notes\01-decisions.md` | `C:\Apps\obsidian\vault\01-decisions.md` | Copied |
| `notes\02-open-questions.md` | `C:\Apps\obsidian\vault\02-open-questions.md` | Copied |
| `notes\05-now.md` | `C:\Apps\obsidian\vault\05-now.md` | Copied |
| `notes\07-references.md` | `C:\Apps\obsidian\vault\07-references.md` | Copied |

## Not copied

| Source | Why |
|---|---|
| The old build's live runtime | `data\` 1.49 GB, `.tools\` 4.7 GB, `services\` 380 MB. Too large, and the running PostgreSQL would not benefit from a frozen copy. The cited documents are in `built-v2\`; the workspace stays at `C:\VSCODE\agent-memory-os\`. |
| The full VAM tree | 1,511 files, 18.9 MB. The cited files are in `vam\`; the package stays at `C:\ARTEFACT-1\Vault-Agent-Memory\`. |
| The vault itself | Notes are in `notes\`; the live memory system stays at `C:\Apps\obsidian\vault\`. |
| Hermes | No local file; the report used a web summary. |
| The old build's `env.json`, `status.json` and evidence tree | `env.json` can carry environment detail; the rest is large. `STATUS.md`, `MCP_TOOLS.md`, the release note and the P6 gate are enough to support the report. |
