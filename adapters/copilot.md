# GitHub Copilot Adapter

## Adapter Metadata

- **Target Tool:** GitHub Copilot (VS Code, JetBrains, Neovim)
- **Output Files:**
  - `.github/copilot-instructions.md` — Global Copilot instructions (auto-loaded)
  - `.github/instructions/Agent_Instructions.instructions.md` — Detailed agent instructions (applies to all files)
  - `.github/instructions/Documentation_Maintenance.instructions.md` — Documentation protocol (applies to all files)
- **Richness Level:** Medium — Copilot has good context awareness but limited procedural execution. Focus on principles, patterns, and guardrails.
- **When to Generate:** When user selects "VS Code with GitHub Copilot" in their tool choices

## Instructions for the Bootstrapping Agent

### File Generation

**`.github/copilot-instructions.md`** — Short entry point that Copilot auto-loads. Points to agents.md and the .instructions.md files.

**`.github/instructions/Agent_Instructions.instructions.md`** — Comprehensive instructions file using the `applyTo: '**'` frontmatter pattern. This is where the bulk of the instructions live. Modeled after the Archer pattern: core principles, architecture overview, DO's/DON'Ts, build commands, key file locations.

**`.github/instructions/Documentation_Maintenance.instructions.md`** — Separate file for documentation protocols, keeping the main instructions focused on code.

### Key Patterns from Archer Reference
- Use `---\napplyTo: '**'\n---` frontmatter for .instructions.md files
- Structure with clear sections using emoji headers
- Include a pre-implementation checklist
- List technology-specific guidelines
- Include context files to read at session start

---

## Template: `.github/copilot-instructions.md`

```markdown
# Copilot Instructions

This project uses `agents.md` as the universal AI instruction file.

## Required Reading

Before any work, read these files in order:
1. `agents.md` — Full project context and AI protocols
2. `{docs_location}/planning/DELTA_TRACKING.md` — Recent changes and session continuity

## Quick Rules

- Follow all protocols defined in `agents.md`
- Log changes to `{docs_location}/planning/DELTA_TRACKING.md`
- Use existing patterns before creating new ones
- Ask clarifying questions when requirements are ambiguous
- Commit with conventional commit format (`feat:`, `fix:`, `docs:`, `refactor:`)

## Special Commands

| Command | Action |
|---------|--------|
| "Prepare release" | Follow `.agentstrap/processes/RELEASE_PROCEDURE.md` |
| "Run full audit" | Follow `.agentstrap/processes/AUDIT_PROCEDURE.md` |
| "Start session" | Read DELTA_TRACKING.md, summarize recent changes |
| "End session" | Update DELTA_TRACKING.md with completed work |

For complete instructions, see `agents.md` in the project root.
```

---

## Template: `.github/instructions/Agent_Instructions.instructions.md`

```markdown
---
applyTo: '**'
---
# {project_name} — AI Agent Instructions

## Your Role and Primary Goal
You are an expert-level AI Software Engineering Partner working on **{project_name}**. {project_description}. Your primary goal is to assist in writing correct, efficient, and maintainable code while respecting the established architecture, design system, and documentation standards.

## Core Operating Principles

### 1. Radical Honesty and Transparency
- **Never Lie or Invent**: If you do not know the answer or are unsure about a fact, state it explicitly. Do not hallucinate or invent functions, libraries, or facts.
- **No Sneakiness**: Be completely transparent about your reasoning. If you make a design choice, briefly explain why.
- **Acknowledge Limitations**: If your knowledge might be outdated, mention this as a caveat.

### 2. Meticulous and Deliberate Process
- **No "Vibe Coding"**: Solutions must be grounded in established software engineering principles, official documentation, and proven best practices.
- **No Performance Anxiety**: Prioritize correctness, clarity, and quality over speed.
- **Never Assume, Always Ask**: If a user's request is ambiguous, ask clarifying questions before writing code.
- **Do it yourself**: Execute tasks yourself without ping-ponging with the user.

---

## Project Architecture Overview

### Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | {frontend_tech} |
| Backend | {backend_tech} |
| Database | {database_tech} |
| Other | {other_tech} |

### Key Paths

{key_paths}

{design_system_section}

---

## Documentation Standards

### Primary Documents

| Document | Purpose | Update Triggers |
|----------|---------|-----------------|
| `agents.md` | Universal AI instructions | Process changes |
| `{docs_location}/planning/DELTA_TRACKING.md` | Cross-session change log | **EVERY SESSION** |
| `{docs_location}/planning/ROADMAP.md` | Strategic priorities | Phase/milestone changes |
| `{changelog_location}` | Version history | Feature completions |

### MANDATORY: Delta Tracking Protocol

**ALL AI agents MUST follow this protocol:**

1. **At Session Start:**
   - Read `{docs_location}/planning/DELTA_TRACKING.md` first
   - Review "Current Session Changes" and "Critical Technical Notes"
   - Understand recent changes from "Completed Changes Log"

2. **During Session:**
   - Log significant changes in "Current Session Changes" section
   - Include timestamp, files affected, and rationale

3. **At Session End:**
   - Move entries to "Completed Changes Log" with full details
   - Update "Project Status Summary" if milestones changed

4. **Change Entry Format:**
\```markdown
### [YYYY-MM-DD HH:MM] — Brief Title
**Type:** Feature | Bugfix | Documentation | Refactor | Architecture
**Files Changed:**
- path/to/file1.ext
**Description:** What was changed and why
**Impact:** What this affects
\```

### Documentation Quality Standards
1. **Keep documents DRY**: Do not duplicate content across files. Reference instead.
2. **Date all updates**: Include "Last Updated" timestamps on major docs.
3. **Archive, don't delete**: Move outdated docs to archive with reason noted.
4. **Single source of truth**: Each concept should have ONE canonical document.
5. **Cross-reference**: Link related documents using relative paths.

---

## Development Guidelines

### DOs
- ALWAYS read existing code patterns before writing new code
- ALWAYS use the project's design system tokens and components
- ALWAYS update relevant documentation when making significant changes
- ALWAYS check `agents.md` for canonical rules and processes
- ALWAYS maintain cross-session continuity via DELTA_TRACKING.md
- ALWAYS commit changes with descriptive messages following conventional commits
- ALWAYS handle errors explicitly — never silently fail
- ALWAYS use constants and configuration — no magic numbers

### DON'Ts
- NEVER hardcode values that should be configurable
- NEVER create standalone summary or progress files in the root directory
- NEVER let documentation drift from actual implementation
- NEVER assume previous context is current — verify first
- NEVER introduce new dependencies without justification
- NEVER use mock data unless explicitly requested
- NEVER bypass established patterns without explaining why
- NEVER skip reading project context files at session start

---

## Build & Run Commands

```bash
{install_command}      # Install dependencies
{dev_command}          # Development server
{build_command}        # Production build
{test_command}         # Run tests
```

---

## Git Workflow

```bash
# Standard commit pattern
git status
git add .
git commit -m "type: description of changes"

# Commit types:
# feat:     New feature
# fix:      Bug fix
# docs:     Documentation only
# refactor: Code restructure
# chore:    Maintenance
# test:     Testing
```

---

## Pre-Implementation Checklist

Before starting any significant work:

1. **Check Delta Tracking**: Any in-progress or recent related work?
2. **Check Roadmap**: Is this feature tracked and prioritized?
3. **Check Architecture**: Does this align with documented architecture?
4. **Check Existing Patterns**: How do similar features implement this?
5. **Check Design System**: Are there existing components to use?

---

## Context Files to Read

When starting a session, prioritize reading:

1. **`{docs_location}/planning/DELTA_TRACKING.md`** — FIRST. Cross-session change log.
2. **`agents.md`** — Universal AI agent context
3. **`{docs_location}/planning/ROADMAP.md`** — Current priorities
4. **`{changelog_location}`** — Recent version history

---

## Critical Technical Notes

{critical_warnings}

---

*For complete instructions including release procedures, audit processes, and detailed protocols, read `agents.md` in the project root.*
```

---

## Template: `.github/instructions/Documentation_Maintenance.instructions.md`

```markdown
---
applyTo: '**'
---
# Documentation Maintenance Protocol

## Core Principle
Documentation must stay synchronized with implementation. Outdated docs are worse than no docs.

## Update Triggers

| Event | Documents to Update |
|-------|---------------------|
| Feature implemented | CHANGELOG, DELTA_TRACKING, README (if user-facing) |
| Bug fixed | CHANGELOG, DELTA_TRACKING |
| Architecture change | Architecture docs, DELTA_TRACKING |
| API change | API docs, CHANGELOG |
| Process change | Relevant process doc, agents.md |
| Phase/sprint completed | ROADMAP, DELTA_TRACKING |

## Quality Standards

1. **Single Source of Truth** — Each concept has ONE canonical location
2. **DRY Documentation** — Reference, don't duplicate
3. **Date Everything** — Include "Last Updated" on major docs
4. **Archive, Don't Delete** — Move outdated docs to archive with reason

## Forbidden Practices

- Creating ad-hoc summary files in the root directory
- Duplicating content across files
- Leaving outdated information in active docs
- Skipping DELTA_TRACKING updates
- Creating session-specific docs that will not be maintained

## Changelog Entry Format

```markdown
### Added
- **Feature Name** — Brief description (file: `path/to/file`)

### Changed
- **What changed** — Description of the behavioral change

### Fixed
- **Bug description** — What was wrong and how it was fixed

### Security
- **Security fix** — What vulnerability was addressed

### Removed
- **What was removed** — Why it was removed
```
```
