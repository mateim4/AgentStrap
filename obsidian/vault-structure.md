# Obsidian Vault Structure

> This file defines the folder structure and initial files to create in the user's Obsidian vault when Obsidian integration is configured during AgentStrap bootstrapping.

---

## Vault Detection

The bootstrapping agent should detect the Obsidian vault by:

1. **User provides path explicitly** — Most reliable. Ask during the interview.
2. **Common locations to check:**
   - Windows: `%USERPROFILE%\Documents\*Obsidian*\` or `%USERPROFILE%\Documents\*Vault*\`
   - macOS: `~/Documents/*Obsidian*/` or `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/`
   - Linux: `~/Documents/*Obsidian*/` or `~/Obsidian/`
3. **Look for `.obsidian/` directory** — Confirms a directory is an Obsidian vault

If no vault is detected and the user wants Obsidian integration, ask them for the vault path.

---

## Folder Structure

Create this structure inside the vault. The `{vault}` placeholder represents the vault root, and `{projects_folder}` represents the user's Projects folder within the vault (may vary — ask if not obvious).

```
{vault}/{projects_folder}/{project_emoji} {project_name}/
├── Changelog/
│   └── {active_changelog_file}          # e.g., V.1.0.md
├── Feature Pipeline/
│   └── _Feature Template.md             # Template for new feature specs
├── Architecture/
│   └── _Architecture Template.md        # Template for architecture docs
├── Research/
│   └── _Research Template.md            # Template for research notes
├── Sprint Board.md                      # Kanban board (if plugin detected)
│
├── Security Documentation/              # Only if "Security" selected in audit areas
│   ├── Audits/
│   │   └── _Audit Report Template.md
│   ├── Air-Gapped Deployment/           # Only if deployment context includes air-gapped
│   │   └── Security Guide.md
│   └── Internet-Facing Deployment/      # Only if deployment context includes internet-facing
│       └── Security Guide.md
│
└── _Project Dashboard.md               # Overview note with links to all sections
```

---

## Conditional Folders

| Condition | Folder(s) to Create |
|-----------|---------------------|
| Always | `Changelog/`, `Feature Pipeline/`, `Architecture/`, `Research/` |
| "Security" in audit areas (Q15) | `Security Documentation/`, `Security Documentation/Audits/` |
| Air-gapped deployment context | `Security Documentation/Air-Gapped Deployment/` |
| Internet-facing deployment context | `Security Documentation/Internet-Facing Deployment/` |
| Kanban plugin detected in vault | `Sprint Board.md` (with kanban frontmatter) |
| Neither security deployment context | Skip deployment-specific subfolders |

---

## Plugin Detection

### Kanban Plugin

Check for the Kanban community plugin:
```
{vault}/.obsidian/plugins/obsidian-kanban/
```

If present, generate `Sprint Board.md` with Kanban frontmatter:

```markdown
---
kanban-plugin: board
---

## Backlog

- [ ] {placeholder_task}

## In Progress

## Review

## Done
```

If the Kanban plugin is not installed, generate `Sprint Board.md` as a regular checklist:

```markdown
# Sprint Board — {project_name}

## Backlog
- [ ] {placeholder_task}

## In Progress

## Review

## Done
```

---

## Project Emoji Selection

Choose a project emoji based on the project type or ask the user. Suggested defaults:

| Project Type | Emoji |
|-------------|-------|
| Web application | `🌐` |
| Desktop application | `🖥️` |
| Mobile application | `📱` |
| API / Backend service | `⚙️` |
| CLI tool | `💻` |
| Game | `🎮` |
| Data / Analytics | `📊` |
| Infrastructure / DevOps | `🔧` |
| Security tool | `🔒` |
| Documentation | `📚` |
| AI / ML project | `🤖` |
| General / Unknown | `📦` |

---

## Initial File Contents

### _Project Dashboard.md

```markdown
# {project_emoji} {project_name}

> {project_description}

**Version:** {current_version}
**Tech Stack:** {frontend_tech} + {backend_tech} + {database_tech}
**Repository:** {repo_path_or_url}

---

## Quick Links

- [[Changelog/]] — Version history
- [[Feature Pipeline/]] — Upcoming features and specifications
- [[Architecture/]] — System design and architecture documents
- [[Research/]] — Research notes and investigations
{security_link}
{sprint_board_link}

---

## Recent Activity

<!-- Updated automatically via changelog entries -->

*See [[Changelog/{active_changelog_file}]] for current development progress.*

---

## Project Status

| Area | Status | Notes |
|------|--------|-------|
| Development | {status} | |
| Documentation | Initialized | AgentStrap workspace created |
| Testing | {status} | |
| Deployment | {status} | |
```

### Initial Changelog File (e.g., V.1.0.md)

See `obsidian/templates/changelog-entry.md` for the template used to generate this file.

---

## Claude Code Integration

When Obsidian integration is enabled, the Claude Code adapter (`adapters/claude-code.md`) should:

1. Add the Obsidian project folder to `.claude/settings.local.json` as an `additionalDirectories` entry
2. Reference the Obsidian changelog path in CLAUDE.md's "Changelog Location" section
3. Include the Obsidian vault path in CLAUDE.md's "Key Paths" section

Example `settings.local.json` entry:
```json
{
  "additionalDirectories": [
    "{vault}/{projects_folder}/{project_emoji} {project_name}"
  ]
}
```

---

## Cross-Platform Path Notes

- **Windows:** Obsidian vault paths use backslashes. Claude Code on Windows can handle both.
- **macOS/Linux:** Obsidian vault paths use forward slashes.
- **Spaces in paths:** The project folder will contain spaces (emoji + name). Always quote paths in scripts.
- **Git integration:** The Obsidian vault is typically NOT in the same git repository. Do not attempt to git-track Obsidian files from the project repo.
