# Delta Tracking Template — Cross-Session Memory

> This template is used by the bootstrapping agent to generate `{docs_location}/planning/DELTA_TRACKING.md` in the target project. It maintains continuity across AI agent sessions.

---

## Template

```markdown
# Delta Tracking — Cross-Session Memory

> **PURPOSE:** This file maintains continuity across AI agent sessions. It is the single most important file for preventing duplicated work, conflicting changes, and lost context.
>
> **RULE:** Every AI agent MUST read this file FIRST at session start and update it during/after work. No exceptions.

---

## Current Session

<!-- AI AGENT: Log changes here AS YOU MAKE THEM during the current session.
     Use the entry format below. Move entries to "Completed Changes" at session end. -->

*No active session*

### Entry Format
```
### [YYYY-MM-DD HH:MM] — Brief Title
**Type:** Feature | Bugfix | Refactor | Documentation | Architecture | Infrastructure
**Files Changed:**
- path/to/file1.ext
- path/to/file2.ext
**Description:** What was changed and why
**Impact:** What this affects (other files, functionality, tests, docs)
```

---

## Completed Changes

<!-- Archive of completed session work. Most recent first. -->

### [{setup_date}] — Initial Workspace Setup
**Type:** Infrastructure
**Files Changed:**
- agents.md
- .agentstrap/ (all process and template files)
- {docs_location}/planning/DELTA_TRACKING.md
- {docs_location}/planning/ROADMAP.md
- {docs_location}/planning/HANDOFF.md
- Tool-specific instruction files ({tool_files_list})
**Description:** AgentStrap bootstrapping — created AI-assisted development workspace with universal instructions, tool-specific adapters, process documentation, and cross-session tracking.
**Impact:** Foundation for AI-assisted development workflow. All future AI sessions should read agents.md and this file first.

---

## Project Status Summary

<!-- High-level status tracking. Update when milestones change. -->

| Area | Status | Last Updated | Notes |
|------|--------|--------------|-------|
| Core Functionality | {initial_status} | {setup_date} | {status_notes} |
| Documentation | Initialized | {setup_date} | AgentStrap workspace created |
| Testing | {test_status} | {setup_date} | |
| CI/CD | {cicd_status} | {setup_date} | |
| Security | {security_status} | {setup_date} | |

---

## Critical Technical Notes

<!-- Important context that spans sessions. Add notes here when you discover something
     that future AI agents need to know. -->

- **AI Workspace:** This project uses AgentStrap. Read `agents.md` for complete AI instructions.
- **Version Files:** {version_files_brief} — all must match when updating version.
{additional_technical_notes}

---

## Pending Items

<!-- Items to address in future sessions. Check off as completed. -->

- [ ] Review and customize agents.md for project-specific needs
- [ ] Verify all build commands work correctly
- [ ] Set up initial test infrastructure (if not already present)
{additional_pending_items}

---

## Session Handoff Queue

<!-- When ending a session with incomplete work, document what the next session
     needs to know to pick up where you left off. -->

*No pending handoffs*

### Handoff Format
```
### Handoff: [Brief Title]
**Date:** YYYY-MM-DD
**What was in progress:** Description of incomplete work
**What needs to happen next:** Specific next steps
**Blockers:** Any blocking issues
**Files to review:** List of files the next agent should read
```
```

---

## Usage Notes for the Bootstrapping Agent

1. Replace all `{placeholders}` with project-specific values
2. The "Completed Changes" section should include the initial setup entry
3. The "Project Status Summary" should reflect the actual state of the project
4. The "Critical Technical Notes" section should include any warnings from the user questionnaire (Q17)
5. The "Pending Items" section should include any follow-up tasks identified during setup
6. Set initial statuses based on what was detected during the interview:
   - If the project has existing tests: "Active" for Testing
   - If the project has CI/CD: "Active" for CI/CD
   - If the project is new: "Not Started" for most areas
