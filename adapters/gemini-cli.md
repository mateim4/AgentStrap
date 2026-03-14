# Gemini CLI Adapter

## Adapter Metadata

- **Target Tool:** Gemini CLI (`gemini` command)
- **Output Files:**
  - `.gemini/GEMINI.md` — Main instruction file (auto-loaded by Gemini CLI)
- **Richness Level:** Medium — Gemini CLI has fewer tool capabilities than Claude Code (no parallel Task tool), so procedures are referenced rather than inlined.
- **When to Generate:** When user selects Gemini CLI in their tool choices

## Instructions for the Bootstrapping Agent

### Generating GEMINI.md

Gemini CLI reads `.gemini/GEMINI.md` automatically at session start. This file should be:
- Concise but complete project context
- References to `.agentstrap/processes/` for detailed procedures (Gemini reads files on demand)
- Build commands inline (frequently needed)
- Key rules inline (always needed)
- "Read agents.md for complete instructions" as a fallback

**Gemini CLI limitations to account for:**
- No parallel Task tool — audit procedures must be sequential or manual
- Limited file editing capabilities compared to Claude Code
- No subagent spawning — consolidation steps are single-threaded

**Structure:**
1. Project context (name, description, tech stack)
2. Key paths and build commands (inline — frequently referenced)
3. Core rules (inline — always needed)
4. Process references (point to files — occasionally needed)
5. Changelog protocol (inline — needed every session)
6. Pointer to agents.md for anything not covered

---

## Template: `.gemini/GEMINI.md`

```markdown
# {project_name} — Gemini CLI Instructions

> Read `agents.md` in the project root for complete AI agent instructions. This file provides Gemini CLI-specific context.

## Project Overview

**{project_name}** is {project_description}.

**Current Version:** {current_version}

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | {frontend_tech} |
| Backend | {backend_tech} |
| Database | {database_tech} |
| Other | {other_tech} |

## Key Paths

{key_paths}

## Build Commands

```bash
{install_command}      # Install dependencies
{dev_command}          # Development server
{build_command}        # Production build
{test_command}         # Run tests
```

## Session Protocol

### At Session Start
1. Read `{docs_location}/planning/DELTA_TRACKING.md` — understand recent changes
2. Read this file — understand project context
3. Check `{docs_location}/planning/ROADMAP.md` — understand current priorities
4. Proceed with the user's request

### During Session
- Log significant changes to `{docs_location}/planning/DELTA_TRACKING.md`
- Follow the entry format defined in `agents.md`

### At Session End
- Move entries to "Completed Changes" in DELTA_TRACKING.md
- Update status summaries if milestones changed

## Core Rules

### DO
- Read DELTA_TRACKING.md at session start
- Log changes as you make them
- Use existing patterns and components
- Update documentation when changing functionality
- Commit with descriptive messages (`feat:`, `fix:`, `docs:`, `refactor:`)
- Ask clarifying questions when requirements are ambiguous

### DO NOT
- Skip reading project context files
- Hardcode values that should be configurable
- Create redundant documentation files
- Assume previous context is current — verify first
- Make changes without updating delta tracking
- Use mock data unless explicitly requested

## Changelog Protocol

### Active Changelog
**{active_changelog_file}**

### Rules
1. Log all user-requested changes in the active changelog
2. Use semantic sections: Added, Changed, Fixed, Security, Removed
3. Be specific — include file paths or component names
4. On version increment: update status, create new file, update references

## Process References

For detailed procedures, read these files when triggered:

| Trigger | Procedure File |
|---------|---------------|
| "Prepare release" / "Release vX.Y.Z" | `.agentstrap/processes/RELEASE_PROCEDURE.md` |
| "Run full audit" | `.agentstrap/processes/AUDIT_PROCEDURE.md` |
| "Run security audit" | `.agentstrap/processes/SECURITY_AUDIT_PROCEDURE.md` |
| Documentation standards | `.agentstrap/processes/DOCUMENTATION_PROTOCOL.md` |

**Note:** Gemini CLI does not support parallel Task tool agents. When executing audit procedures, run each audit domain sequentially and consolidate findings at the end.

## Version Files

When updating versions, ALL of these files must match:

{version_files_table}

{critical_warnings_section}

---

*For complete instructions, design rules, and detailed procedures, read `agents.md` in the project root.*
```

---

## Conditional Section Templates

### Critical Warnings Section (include if critical_warnings is not empty)

```markdown
## Critical Notes

{critical_warnings}
```

### Frontend Notes (include if frontend_tech != "None")

Add to the Core Rules / DO section:
```markdown
- Follow the project's design system standards (see agents.md for details)
- Test UI changes in both light and dark themes
- Ensure all interactive elements have proper states (hover, focus, active, disabled)
```
