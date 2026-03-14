# AgentStrap

**Universal AI agent workspace bootstrapper.** A meta-prompt that any AI coding agent can execute to set up a fully instrumented development environment with cross-session continuity, standardized release processes, multi-agent auditing, and Obsidian-integrated documentation.

## What Is This?

AgentStrap is not a CLI tool — it's a structured prompt system. You feed `BOOTSTRAP.md` to your AI coding agent, and the agent interactively sets up your project workspace with:

- **`agents.md`** — Universal instruction file that works with any AI agent
- **Agent-specific adapters** — Native instruction files for Claude Code, Gemini CLI, Copilot, Cursor, Windsurf, and Ollama/Msty
- **Subagent definitions** — Specialized instruction files for release management, code auditing, security testing, documentation maintenance, and session continuity
- **Process documents** — Standardized procedures for releases, audits, and documentation
- **Obsidian integration** — Auto-detects your vault and creates a project documentation structure with templates
- **Delta tracking** — Cross-session memory so AI agents never lose context between conversations

## Quick Start

### 1. Clone this repo

```bash
git clone https://github.com/mateim4/AgentStrap.git
```

### 2. Open your project in your AI agent

Open the project you want to bootstrap (not the AgentStrap repo) in your preferred AI coding agent.

### 3. Run the bootstrap

Tell your agent:

> Read the BOOTSTRAP.md file from `/path/to/AgentStrap/BOOTSTRAP.md` and set up my project.

The agent will:
1. Detect your environment (OS, Obsidian, installed AI tools, project tech stack)
2. Ask you ~14 questions (most pre-filled from detection)
3. Generate all workspace files customized for your project
4. Brief you on how to use the system

## Supported AI Agents

| Agent | Instruction File | Auto-loaded? | Full Capability? |
|-------|-----------------|:------------:|:----------------:|
| Claude Code | `.claude/CLAUDE.md` | Yes | Yes — parallel audits, file creation, Obsidian access |
| Gemini CLI | `.gemini/GEMINI.md` | Yes | Yes — file creation, sequential audits |
| GitHub Copilot | `.github/copilot-instructions.md` | Yes | Partial — no file creation |
| Cursor | `.cursorrules` | Yes | Yes — file creation, sequential audits |
| Windsurf | `.windsurfrules` | Yes | Yes — file creation, sequential audits |
| Ollama / Msty | `system-prompt.md` | No (paste) | Manual — output-only, user creates files |

## What Gets Generated

```
your-project/
├── agents.md                    # Universal entry point (all agents read this)
├── .agentstrap/
│   ├── config.json              # Bootstrap config (gitignored)
│   ├── subagents/               # Specialized agent instructions
│   ├── processes/               # Release, audit, documentation procedures
│   └── templates/               # Changelog, finding, tracking templates
├── .claude/CLAUDE.md            # (if Claude Code selected)
├── .gemini/GEMINI.md            # (if Gemini CLI selected)
├── .github/copilot-instructions.md  # (if Copilot selected)
├── .cursorrules                 # (if Cursor selected)
├── .windsurfrules               # (if Windsurf selected)
├── system-prompt.md             # (if Ollama/Msty selected)
└── docs/planning/
    ├── DELTA_TRACKING.md        # Cross-session memory
    ├── ROADMAP.md               # Project priorities
    └── HANDOFF.md               # Session handoff notes
```

## Key Features

### Cross-Session Continuity (Delta Tracking)
AI agents lose memory between sessions. Delta tracking solves this with a structured change log that agents read at session start and update at session end. Every significant change is timestamped with files affected and impact noted.

### Multi-Agent Audit System
Run comprehensive code audits with up to 9 specialized audit agents:
- Code Quality, Security, Architecture, Performance, Documentation, Testing, UX/Accessibility, DevOps, Adversarial/Red Team
- Results are consolidated with deduplication, priority scoring (P0-P3), and implementation batching

### Standardized Release Process
Version-synchronized releases across all project files (package.json, Cargo.toml, Chart.yaml, etc.) with changelog management, build verification, and artifact checksums.

### Obsidian Integration
Auto-detects your Obsidian vault, creates a project folder with templates for changelogs, feature specs, audit reports, and research notes. Supports the Kanban plugin for sprint boards.

## Repo Structure

```
AgentStrap/
├── BOOTSTRAP.md              # The meta-prompt (the product)
├── core/                     # Questionnaire, templates, detection logic
├── adapters/                 # Agent-specific instruction generators
├── subagents/                # Specialized agent definitions
├── processes/                # Release, audit, documentation procedures
├── templates/                # File templates for generated workspace
├── obsidian/                 # Obsidian vault structure and note templates
├── examples/                 # Example generated outputs
└── verification/             # Post-bootstrap checklists
```

## Philosophy

- **The meta-prompt IS the product** — no CLI, no npm, no pip. Just markdown that any AI can execute.
- **Single source of truth** — `agents.md` is the canonical instruction file. Agent-specific files are thin wrappers that reference it.
- **Detect, don't ask** — Auto-detect everything possible (OS, tools, tech stack, build commands) and confirm with the user rather than making them type it all.
- **Modular building blocks** — Each file in the repo is self-contained. Adapters, subagents, and processes can be added or removed independently.

## License

MIT
