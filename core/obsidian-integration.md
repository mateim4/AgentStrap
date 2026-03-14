# Obsidian Integration

> **For the executing agent:** This file contains instructions for setting up the Obsidian vault structure for the user's project. Execute these steps only if the user selected Obsidian for documentation in the questionnaire.

---

## Step 1: Confirm Vault and Path

The environment detection phase found vault(s) at `{obsidian_vaults}`.

Present to the user:
```
I found your Obsidian vault at: {vault_path}

I'll create the project documentation folder at:
  {vault_path}/Projects/{project_emoji} {project_name}/

Is this correct? You can:
  a) Confirm this path
  b) Change the folder name or emoji
  c) Use a different vault
```

Default emoji suggestions by project type:
- Web app: `🌐`
- Mobile app: `📱`
- CLI tool: `⚡`
- Library/Package: `📦`
- Infrastructure: `🏗️`
- Game: `🎮`
- Data/ML: `🧠`
- General: `🚀`

---

## Step 2: Create Folder Structure

Create the following directories inside the confirmed path:

```
{vault_path}/Projects/{emoji} {project_name}/
├── Changelog/                          # Per-version files: V.1.0.md, V.1.1.md, ...
├── Feature Pipeline/                   # Feature specs, research, proposals
├── Architecture/                       # Architecture decision records, diagrams
├── Research/                           # Research notes, technology evaluations
```

### Conditional Folders

If **Security** audit domain was selected:
```
├── Security Documentation/
│   ├── Audits/                         # Security audit reports
│   ├── {deployment_context_folders}    # Air-Gapped Deployment/ and/or Internet-Facing Deployment/
│   └── Risk Register.md               # Security risk tracking
```

If **Testing** audit domain was selected:
```
├── Testing/                            # Test plans, coverage reports
```

---

## Step 3: Create Initial Files

### Changelog Entry (if version exists)

Create `{vault_path}/Projects/{emoji} {project_name}/Changelog/V.{current_version}.md`:

Use the template from `obsidian/templates/changelog-entry.md`, filling in:
- `{version}` = current version
- `{date}` = today's date
- `{status}` = "In Development"

### Sprint Board (if kanban plugin detected)

Check if the Obsidian Kanban plugin is installed:
```bash
ls "{vault_path}/.obsidian/plugins/obsidian-kanban/" 2>/dev/null
```

If found, create `{vault_path}/Projects/{emoji} {project_name}/Sprint Board.md`:
```markdown
---
kanban-plugin: basic
---

## Backlog



## In Progress



## Review



## Done


```

---

## Step 4: Link to Project

Update `agents.md` documentation map to reference the Obsidian vault:

```markdown
## Documentation Map

| Document | Location | Purpose |
|----------|----------|---------|
| Strategic Docs | Obsidian: `Projects/{emoji} {project_name}/` | Architecture, research, feature pipeline |
| Changelogs | Obsidian: `Projects/{emoji} {project_name}/Changelog/` | Per-version changelog files |
| Security Docs | Obsidian: `Projects/{emoji} {project_name}/Security Documentation/` | Audit reports, risk register |
| Delta Tracking | `docs/planning/DELTA_TRACKING.md` (in repo) | Cross-session change log |
| Roadmap | `docs/planning/ROADMAP.md` (in repo) | Current priorities |
| Implementation | `docs/` (in repo) | Technical specs, architecture docs |
```

---

## Step 5: Configure AI Agent Access

### Claude Code
If Claude Code is a selected agent, add the Obsidian vault path to `.claude/settings.local.json`:

```json
{
  "additionalDirectories": [
    "{vault_path}/Projects/{emoji} {project_name}"
  ]
}
```

This grants Claude Code permission to read and write files in the Obsidian vault, which is outside the project root.

### Gemini CLI
Gemini CLI can access the vault if the path is provided in instructions. Add to `.gemini/GEMINI.md`:
```
Obsidian vault: {vault_path}/Projects/{emoji} {project_name}/
```

### Other Agents
Cursor, Windsurf, and Copilot operate within the project directory and cannot natively access external paths. For these agents, reference the Obsidian path in their instruction files so the user knows where to look, but file operations must be done by agents with filesystem access (Claude Code, Gemini CLI).

---

## Handling Missing Obsidian

If Obsidian was not detected but the user wants it:

### Option A: Install Obsidian
Provide platform-specific instructions:

**Linux:**
```bash
# Flatpak (recommended)
flatpak install flathub md.obsidian.Obsidian

# Snap
sudo snap install obsidian --classic

# AppImage
# Download from https://obsidian.md/download
```

**macOS:**
```bash
brew install --cask obsidian
```

**Windows:**
```powershell
winget install Obsidian.Obsidian
```

After installation, the user should:
1. Open Obsidian and create or open a vault
2. Re-run the bootstrap (or provide the vault path manually)

### Option B: Manual Path
Ask the user to provide the full path to their Obsidian vault:
```
Please enter the full path to your Obsidian vault:
Example: /home/username/Documents/MyVault
```

Verify the path exists and contains `.obsidian/` directory (which confirms it's a vault).

### Option C: Skip Obsidian
Fall back to in-project documentation only. All docs live in `docs/` within the project repo.
