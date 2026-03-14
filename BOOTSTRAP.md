# AgentStrap Bootstrap

> **What is this?** A meta-prompt for AI coding agents. Feed this file to any AI agent (Claude Code, Gemini CLI, Cursor, etc.) and it will set up a complete AI-assisted development workspace for your project.
>
> **How to use:** Open your project folder in your AI agent, then say:
> *"Read BOOTSTRAP.md from the AgentStrap repo and set up my project."*

---

## INSTRUCTIONS FOR THE EXECUTING AGENT

You are bootstrapping an AI-assisted development workspace using the AgentStrap system. Follow these phases in order. Do not skip phases. Ask the user for input when indicated.

The AgentStrap repo you are reading from contains modular building blocks in subdirectories. You will read these files as needed and use them to generate customized files in the **user's project directory** (not in the AgentStrap repo).

---

## PHASE 0: Environment Detection

Before asking any questions, silently detect the environment. This information will pre-fill answers and reduce user friction.

### 0.1 Identify Yourself
Note which AI agent you are (Claude Code, Gemini CLI, Cursor, Windsurf, Copilot, Ollama, Msty, or other). This determines which adapter files to generate.

### 0.2 Detect the Operating System
- Linux: check `uname -s`
- macOS: check `uname -s` returns "Darwin"
- Windows: check if `$env:OS` or `%OS%` is set; also detect WSL via `/proc/version`

### 0.3 Detect the Project
In the user's project root, look for:
- `package.json` → Node.js/frontend stack (check `dependencies` for React, Vue, Angular, Next.js, Svelte)
- `Cargo.toml` → Rust
- `pyproject.toml` or `requirements.txt` → Python
- `go.mod` → Go
- `*.sln` or `*.csproj` → .NET
- `Makefile`, `CMakeLists.txt` → C/C++
- `docker-compose.yml` → Docker
- `deploy/helm/` → Kubernetes/Helm

Extract: project name, version, dependencies, build scripts.

### 0.4 Detect Obsidian
Read `core/environment-detection.md` for platform-specific Obsidian detection. Key file:
- **Linux:** `~/.config/obsidian/obsidian.json`
- **macOS:** `~/Library/Application Support/obsidian/obsidian.json`
- **Windows:** `%APPDATA%/obsidian/obsidian.json`

Parse the JSON to extract vault paths from `vaults[*].path`.

### 0.5 Detect Installed AI Tools
Check for:
- Claude Code: `~/.claude/` directory exists
- Gemini CLI: `~/.gemini/` directory exists
- VS Code + Copilot: `code` binary in PATH
- Cursor: `cursor` binary in PATH or `/usr/bin/cursor`
- Windsurf: `windsurf` binary in PATH
- Ollama: `ollama` binary in PATH

---

## PHASE 1: User Interview

Read `core/questionnaire.md` and present the questions to the user. Pre-fill answers from Phase 0 detection where possible — the user only needs to confirm or correct.

Present the questions in a clear, structured format. Wait for responses before proceeding.

After receiving answers, present a **confirmation summary** showing all gathered information and ask the user to approve before generating files.

---

## PHASE 2: Obsidian Setup (if selected)

If the user chose Obsidian for documentation:

1. Read `core/obsidian-integration.md` for detailed instructions
2. Confirm the vault path and project folder name with the user
3. Create the folder structure defined in `obsidian/vault-structure.md` inside the vault
4. Generate Obsidian note templates from `obsidian/templates/`

If Obsidian was not detected:
- Inform the user and offer: (a) provide a vault path manually, (b) skip Obsidian and use in-project docs, (c) install Obsidian first and re-run

---

## PHASE 3: Generate Workspace Files

Execute these steps **in the user's project directory** (not in the AgentStrap repo):

### Step 1: Create .agentstrap/ directory
```
.agentstrap/
├── config.json          # Store all bootstrap answers (for future re-runs)
├── subagents/           # Narrow-purpose instruction files
├── processes/           # Release, audit, documentation procedures
└── templates/           # Changelog, audit finding, delta tracking templates
```

### Step 2: Write .agentstrap/config.json
Store all answers from the questionnaire in JSON format. Include: project info, tech stack, selected agents, documentation preferences, process configuration, build commands.

### Step 3: Generate agents.md
Read `core/agents-md-template.md` and fill in all `{placeholders}` with the user's answers. Write to the project root as `agents.md`.

This is the **universal entry point** — the single source of truth that all agent-specific instruction files reference.

### Step 4: Generate agent-specific instruction files
For each AI tool the user selected, read the corresponding adapter file from `adapters/` and generate the output:

| User selected | Read adapter | Generate |
|---------------|-------------|----------|
| Claude Code | `adapters/claude-code.md` | `.claude/CLAUDE.md` + `.claude/settings.local.json` |
| Gemini CLI | `adapters/gemini-cli.md` | `.gemini/GEMINI.md` |
| GitHub Copilot | `adapters/copilot.md` | `.github/copilot-instructions.md` + `.github/instructions/*.instructions.md` |
| Cursor | `adapters/cursor.md` | `.cursorrules` |
| Windsurf | `adapters/windsurf.md` | `.windsurfrules` |
| Ollama/Msty | `adapters/local-agent.md` | `system-prompt.md` |

### Step 5: Copy and customize subagent files
For each audit domain the user selected, read the corresponding file from `subagents/` and write a customized copy to `.agentstrap/subagents/`. Replace `{placeholders}` with project-specific values.

Always include: `session-agent.md`, `documentation-agent.md`, `audit-consolidation.md`, `release-agent.md`.

Conditionally include based on user selections:
- `audit-code-quality.md` — always if any audit selected
- `audit-security.md` — if Security selected
- `audit-ux-accessibility.md` — if UX/A11y selected AND project has frontend
- `audit-performance.md` — if Performance selected
- `audit-architecture.md` — if Architecture selected
- `audit-documentation.md` — if Documentation selected
- `audit-testing.md` — if Testing selected
- `audit-adversarial.md` — if Security selected AND Adversarial/Red-Team selected

### Step 6: Copy and customize process files
Read files from `processes/` and write customized copies to `.agentstrap/processes/`. Replace `{placeholders}`.

Always include: `RELEASE_PROCEDURE.md`, `DOCUMENTATION_PROTOCOL.md`.
Include `AUDIT_PROCEDURE.md` if any audit domains selected.
Include `SECURITY_AUDIT_PROCEDURE.md` if Security audit selected.

### Step 7: Copy template files
Read files from `templates/` and write to `.agentstrap/templates/`. Include:
- `CHANGELOG_TEMPLATE.md` — always
- `AUDIT_FINDING_TEMPLATE.md` — if any audit selected
- `DELTA_TRACKING.md` — always (also write to `docs/planning/DELTA_TRACKING.md` if not using Obsidian exclusively)
- `ROADMAP.md` — always
- `HANDOFF.md` — always
- `UI_UX_ACCEPTANCE_CRITERIA.md` — if project has frontend

### Step 8: Create in-project documentation structure
If the user chose in-project docs (not Obsidian exclusively):
```
docs/
├── README.md              # Documentation index
├── planning/
│   ├── DELTA_TRACKING.md  # Cross-session memory (from templates)
│   ├── ROADMAP.md         # From templates
│   └── HANDOFF.md         # From templates
├── architecture/          # Empty, for future use
└── specs/                 # Empty, for future use
```

---

## PHASE 4: Post-Setup Briefing

After all files are generated, explain to the user:

1. **What was created** — list all generated files with one-line descriptions
2. **How to use the system:**
   - At the start of every AI session, the agent should read `agents.md` first
   - Use "start session" and "end session" commands for continuity tracking
   - Use "prepare release" or "release vX.Y.Z" to trigger the release procedure
   - Use "run full audit" to trigger all selected audit agents
3. **Agent-specific notes:**
   - Claude Code: CLAUDE.md is auto-loaded; Obsidian vault is in additionalDirectories
   - Gemini CLI: GEMINI.md is auto-loaded per project
   - Copilot: Instructions are auto-loaded in VS Code
   - Cursor/Windsurf: Rules files are auto-loaded
   - Ollama/Msty: Paste `system-prompt.md` content into system prompt field
4. **Next steps:**
   - Review `agents.md` and make any adjustments
   - Start your first session with "start session"
   - If using Obsidian, verify the vault structure was created correctly

---

## NOTES FOR AGENT DEVELOPERS

- **Context window management:** No single file in AgentStrap exceeds 500 lines. BOOTSTRAP.md is a control document that instructs the agent to read individual files as needed.
- **Fallback mode:** If the executing agent cannot create files (e.g., Copilot, Ollama), it should output the file contents for the user to create manually.
- **Re-bootstrapping:** If `.agentstrap/config.json` already exists, offer to update the existing configuration rather than starting from scratch.
- **Extensibility:** New adapters can be added by creating a new file in `adapters/` and adding it to the selection in Phase 1.
