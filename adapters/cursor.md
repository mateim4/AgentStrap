# Cursor Adapter

## Adapter Metadata

- **Target Tool:** Cursor IDE (AI-powered code editor)
- **Output Files:**
  - `.cursorrules` — Single instruction file (auto-loaded by Cursor)
- **Richness Level:** Condensed (~250 lines) — Cursor reads `.cursorrules` fully into context, so it should be compact but comprehensive.
- **When to Generate:** When user selects "Cursor" in their tool choices

## Instructions for the Bootstrapping Agent

### Generating .cursorrules

Cursor reads `.cursorrules` as a single file. Keep it under ~250 lines to avoid consuming too much context window. Structure:

1. **Role definition** — One paragraph establishing the AI's role
2. **Project overview** — Name, description, tech stack in a compact table
3. **Design system standards** — Only if frontend (compact list)
4. **Key file locations** — Compact table
5. **DOs and DON'Ts** — Bullet lists
6. **Build commands** — Code block
7. **Session protocol** — Brief delta tracking instructions
8. **Pointer to agents.md** — For complete context

**Pattern reference:** Archer's `.cursorrules` uses a role definition, project overview, design standards, file structure, DOs/DON'Ts, and commands — all in a condensed format.

---

## Template: `.cursorrules`

```markdown
# Cursor Rules — {project_name}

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

## Session Protocol

1. Read `{docs_location}/planning/DELTA_TRACKING.md` at session start
2. Log changes as you work (timestamp, files, description)
3. Update DELTA_TRACKING.md at session end
4. Follow conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`)

## DOs

- Read existing patterns before writing new code
- Use the project's design system components and tokens
- Update documentation when changing functionality
- Handle errors explicitly — never silently fail
- Use constants and configuration — no magic numbers
- Ask clarifying questions when requirements are ambiguous
- Log changes to DELTA_TRACKING.md as you work

## DON'Ts

- Hardcode values that should be configurable
- Create redundant documentation files
- Assume previous context is current — verify first
- Introduce new dependencies without justification
- Use mock data unless explicitly requested
- Bypass established patterns without explaining why
- Skip reading project context files

## Version Files

When updating versions, ALL of these must match:

{version_files_table}

## Special Commands

| Command | Action |
|---------|--------|
| "Prepare release" | Read `.agentstrap/processes/RELEASE_PROCEDURE.md` and execute |
| "Run full audit" | Read `.agentstrap/processes/AUDIT_PROCEDURE.md` and execute |
| "Start session" | Read DELTA_TRACKING.md, summarize recent changes |
| "End session" | Update DELTA_TRACKING.md with completed work |

## Critical Notes

{critical_warnings}

---

*This file provides Cursor-specific condensed instructions. For complete context including detailed procedures, audit configurations, and design rules, read `agents.md` in the project root.*
```

---

## Conditional Section Templates

### Design System Section (include if frontend_tech != "None")

```markdown
## Design System

{ux_design_rules}

### Component Standards
{component_standards}

### CSS / Styling Rules
{styling_rules}
```

Example for a React project:
```markdown
## Design System

- All spacing uses design tokens — no magic numbers
- All colors via CSS custom properties — no hardcoded hex values
- Both light and dark themes must be supported
- All interactive elements need: default, hover, focus, active, disabled states

### Component Standards
- Use the project's component library for all UI elements
- Never use raw HTML form elements when design system equivalents exist
- Follow established naming conventions for new components

### CSS / Styling Rules
- No inline styles except for truly dynamic values
- Use CSS modules or the project's styling approach
- Responsive design required for all new views
```
