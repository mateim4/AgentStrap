# AgentStrap Adapters

## What Are Adapters?

Adapters translate the universal `agents.md` content into tool-native instruction files. Each adapter is a **template** with `{placeholders}` that the AgentStrap bootstrapping agent fills in during project setup.

## Design Principle

**Single Source of Truth**: `agents.md` is the canonical instruction file. Adapter outputs **reference** `agents.md` rather than duplicating its content. Each adapter generates the minimum tool-specific configuration needed for that AI tool to discover and follow `agents.md`.

The only exception is `claude-code.md`, which generates a richer standalone file because Claude Code's `CLAUDE.md` supports inline procedures that the agent can execute directly with its tool capabilities (Task tool for parallel audits, Bash for release builds, etc.).

## How Adapters Work

1. The bootstrapping agent reads the user's questionnaire answers
2. It reads `agents.md` (already generated) for the canonical project context
3. For each adapter matching the user's selected tools, it:
   - Reads the adapter template
   - Fills in `{placeholders}` with project-specific values
   - Writes the output file(s) to the correct location

## Adapter Inventory

| Adapter | Output File(s) | Target Tool | Richness |
|---------|----------------|-------------|----------|
| [`claude-code.md`](claude-code.md) | `.claude/CLAUDE.md` + `.claude/settings.local.json` | Claude Code (CLI) | Full — inline procedures, parallel audit agents, release steps |
| [`gemini-cli.md`](gemini-cli.md) | `.gemini/GEMINI.md` | Gemini CLI | Medium — context + references to `.agentstrap/processes/` |
| [`copilot.md`](copilot.md) | `.github/copilot-instructions.md` + `.github/instructions/*.instructions.md` | GitHub Copilot | Medium — principles, DOs/DON'Ts, build commands |
| [`cursor.md`](cursor.md) | `.cursorrules` | Cursor IDE | Condensed (~250 lines) — role, stack, rules, commands |
| [`windsurf.md`](windsurf.md) | `.windsurfrules` | Windsurf IDE | Condensed — same as Cursor + session protocol notes |
| [`local-agent.md`](local-agent.md) | `system-prompt.md` | Ollama / Msty / local LLMs | Compact — under 2000 tokens, paste into system prompt field |

## Placeholder Reference

All adapters use these standard placeholders. The bootstrapping agent replaces them with values gathered during the user interview.

| Placeholder | Source | Example |
|-------------|--------|---------|
| `{project_name}` | Q1 — Project name | `Scout` |
| `{project_description}` | Q2 — Brief description | `Nutanix infrastructure visualization and capacity planning tool` |
| `{current_version}` | Q3 — Current version | `v1.16.0` |
| `{frontend_tech}` | Q4 — Frontend technology | `React 18 + TypeScript + Vite` |
| `{backend_tech}` | Q5 — Backend technology | `Rust + Axum` |
| `{database_tech}` | Q6 — Database | `SQLite` |
| `{other_tech}` | Q7 — Other technologies | `Docker, Tauri, Helm` |
| `{key_paths}` | Q13 — Directory structure | Table of path/purpose pairs |
| `{key_paths_table}` | Q13 — Formatted as markdown table rows | `\| src/ \| Frontend source \|` |
| `{build_commands}` | Q18-Q21 — Build/run/test commands | `npm run dev`, `cargo test` |
| `{install_command}` | Q18 — Install dependencies | `npm install` |
| `{dev_command}` | Q19 — Development server | `npm run dev` |
| `{build_command}` | Q20 — Production build | `npm run build` |
| `{test_command}` | Q21 — Run tests | `npm test` |
| `{version_files_table}` | Q11 — Version file locations | Table of file/field pairs |
| `{changelog_location}` | Q12 — Changelog path | `CHANGELOG.md` or Obsidian vault path |
| `{docs_location}` | Q10 — Documentation folder | `docs/` |
| `{obsidian_vault_path}` | Detected or Q — Obsidian vault | `/home/user/Documents/Vault/Projects/` |
| `{project_emoji}` | Generated — Project emoji | An emoji for Obsidian folder naming |
| `{setup_date}` | Auto — Current date | `2026-03-14` |
| `{existing_conventions}` | Q16 — Existing conventions | Commit format, doc structure notes |
| `{critical_warnings}` | Q17 — Warnings for agents | `Don't modify legacy/ folder` |
| `{ux_design_rules}` | Q14 + project-specific | Text color rules, component standards |
| `{audit_agents_section}` | Q15 — Selected audit areas | Full audit procedure markdown |
| `{security_audit_section}` | Q15 includes Security | Full security audit procedure markdown |
| `{release_procedure}` | Generated from Q11, Q18-Q21 | Full release steps markdown |
| `{agentstrap_processes_path}` | Convention | `.agentstrap/processes/` |

## Adding New Adapters

To add an adapter for a new AI tool:

1. Create `adapters/<tool-name>.md` following the existing pattern
2. Include three sections:
   - **Adapter Metadata** — output path(s), target tool, when to generate
   - **Instructions for the Bootstrapping Agent** — what to customize and how
   - **Template Content** — the actual file content with `{placeholders}`
3. Add the adapter to the inventory table above
4. Update the bootstrapping agent's tool selection logic
