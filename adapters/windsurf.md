# Windsurf Adapter

## Adapter Metadata

- **Target Tool:** Windsurf IDE (Codeium-powered AI editor)
- **Output Files:**
  - `.windsurfrules` — Single instruction file (auto-loaded by Windsurf)
- **Richness Level:** Condensed (~250 lines) — Same format as Cursor adapter but with Windsurf-specific session protocol notes.
- **When to Generate:** When user selects "Windsurf" in their tool choices

## Instructions for the Bootstrapping Agent

### Generating .windsurfrules

Windsurf reads `.windsurfrules` as a single file, similar to Cursor's `.cursorrules`. The format is nearly identical, with these Windsurf-specific considerations:

1. **Cascade session protocol** — Windsurf's AI (Cascade) maintains session state differently. Include explicit "read these files first" instructions because Cascade may not auto-discover project structure as aggressively.
2. **Flow actions** — Windsurf supports "flows" (multi-step actions). Reference process files as flows when applicable.
3. **Context window management** — Windsurf indexes the codebase but may not load all files. Be explicit about which files are critical context.
4. **Terminal integration** — Windsurf can run terminal commands. Include build commands inline.

**Structure matches Cursor adapter:** role, project overview, design system, file locations, DOs/DON'Ts, build commands, session protocol, pointer to agents.md.

---

## Template: `.windsurfrules`

```markdown
# Windsurf Rules — {project_name}

## Role
You are a senior software engineer working on {project_name}. {project_description}. Read `agents.md` for complete project context before starting significant work.

## Project Overview

| Layer | Technology |
|-------|------------|
| Frontend | {frontend_tech} |
| Backend | {backend_tech} |
| Database | {database_tech} |
| Other | {other_tech} |

**Current Version:** {current_version}

{design_system_section}

## Key File Locations

{key_paths}

## Build Commands

```bash
{install_command}      # Install dependencies
{dev_command}          # Development server
{build_command}        # Production build
{test_command}         # Run tests
```

## Session Protocol (Windsurf / Cascade)

Windsurf's Cascade AI should follow this protocol for every session:

### Session Start — Critical Context Loading
Before responding to ANY user request, read these files in order:
1. `{docs_location}/planning/DELTA_TRACKING.md` — Cross-session memory (MOST IMPORTANT)
2. `agents.md` — Complete project instructions and rules
3. `{docs_location}/planning/ROADMAP.md` — Current priorities

These files provide essential context that Cascade does not automatically discover. Skipping them leads to duplicated work, conflicting changes, and broken conventions.

### During Session
- Log significant changes to DELTA_TRACKING.md as you make them
- Use this entry format:
  ```
  ### [YYYY-MM-DD HH:MM] — Brief Title
  **Type:** Feature | Bugfix | Refactor | Documentation
  **Files Changed:** list of files
  **Description:** What changed and why
  **Impact:** What this affects
  ```

### Session End
- Move "Current Session" entries to "Completed Changes" in DELTA_TRACKING.md
- Update project status summary if milestones changed
- Clear the "Current Session" section

### Context Refresh
If Cascade loses context during a long session (common with large changesets), re-read DELTA_TRACKING.md to restore awareness of what has been done in this session.

## DOs

- Read existing patterns before writing new code
- Use the project's design system components and tokens
- Update documentation when changing functionality
- Handle errors explicitly — never silently fail
- Use constants and configuration — no magic numbers
- Ask clarifying questions when requirements are ambiguous
- Log changes to DELTA_TRACKING.md as you work
- Follow conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`)

## DON'Ts

- Hardcode values that should be configurable
- Create redundant documentation files
- Assume previous context is current — verify first
- Introduce new dependencies without justification
- Use mock data unless explicitly requested
- Bypass established patterns without explaining why
- Skip reading project context files at session start

## Version Files

When updating versions, ALL of these must match:

{version_files_table}

## Special Commands

| Command | Action |
|---------|--------|
| "Prepare release" | Read `.agentstrap/processes/RELEASE_PROCEDURE.md` and execute |
| "Run full audit" | Read `.agentstrap/processes/AUDIT_PROCEDURE.md` and execute |
| "Start session" | Execute Session Start protocol above |
| "End session" | Execute Session End protocol above |

## Process Files (Read on Demand)

These files contain detailed step-by-step procedures. Read them when the user triggers the corresponding command:

| Process | File |
|---------|------|
| Release Procedure | `.agentstrap/processes/RELEASE_PROCEDURE.md` |
| Audit Procedure | `.agentstrap/processes/AUDIT_PROCEDURE.md` |
| Documentation Protocol | `.agentstrap/processes/DOCUMENTATION_PROTOCOL.md` |
| Security Audit | `.agentstrap/processes/SECURITY_AUDIT_PROCEDURE.md` |

## Critical Notes

{critical_warnings}

---

*This file provides Windsurf-specific condensed instructions. For complete context including detailed procedures, audit configurations, and design rules, read `agents.md` in the project root.*
```

---

## Conditional Section Templates

### Design System Section (include if frontend_tech != "None")

Same as Cursor adapter — see `cursor.md` for the design system conditional section template.

```markdown
## Design System

{ux_design_rules}

### Component Standards
{component_standards}

### CSS / Styling Rules
{styling_rules}
```
