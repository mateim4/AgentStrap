# Full Audit Procedure

> **Trigger:** User says "run full audit" or "run a full audit"

This document orchestrates a comprehensive codebase audit using specialized subagent definitions. Each subagent has a focused persona, scope, and checklist.

---

## Overview

The audit system launches multiple specialist agents, each examining the codebase from a different perspective. After all agents complete, a consolidation agent deduplicates findings, assigns priorities, and produces an actionable implementation plan.

---

## Execution Model

### Parallel Execution (Preferred)

Platforms that support parallel subagent execution (e.g., Claude Code with the Task tool) should launch all audit agents simultaneously in a single message. This is the fastest approach.

### Sequential Execution (Fallback)

On platforms without parallel execution support, run each audit agent one at a time. Collect the output from each before proceeding to the next. Run the consolidation agent last, after all specialist agents have completed.

---

## Audit Agents

Launch the following agents. Each agent definition is in the `subagents/` directory.

### Phase 1: Specialist Audits (Run in Parallel)

| # | Agent | Definition File | Persona |
|---|-------|----------------|---------|
| 1 | Code Quality | `subagents/audit-code-quality.md` | Senior Software Engineer |
| 2 | Security | `subagents/audit-security.md` | Application Security Engineer |
| 3 | UX/Accessibility | `subagents/audit-ux-accessibility.md` | Senior UX/Accessibility Engineer |
| 4 | Performance | `subagents/audit-performance.md` | Performance Engineer |
| 5 | Architecture | `subagents/audit-architecture.md` | Software Architect |
| 6 | Documentation | `subagents/audit-documentation.md` | Technical Writer / DevOps Engineer |
| 7 | Testing | `subagents/audit-testing.md` | QA Engineer / Test Specialist |

**Agent selection:** Include only agents relevant to the project. For backend-only projects, skip the UX/Accessibility audit. For projects without a database, skip database-specific checklist items within agents.

**Agent prompt construction:** For each agent, read its definition file and inject the full contents as the agent's system prompt. Add the project-specific context (source directories, tech stack) to customize the scope.

### Phase 2: Consolidation (Run After Phase 1 Completes)

| # | Agent | Definition File | Persona |
|---|-------|----------------|---------|
| 8 | Consolidation | `subagents/audit-consolidation.md` | Audit Program Manager |

The consolidation agent receives all Phase 1 agent reports as input.

---

## Agent Prompt Template

When launching each agent, construct the prompt as follows:

```
You are conducting an audit of the {project_name} project.

Tech Stack: {tech_stack}
Source Directories: {source_directories}
Date: {current_date}

{Full contents of the agent's subagent definition file}

Begin the audit now. Read all files within your scope and produce your findings report.
```

---

## Finding Format

All agents use the same severity classification:

| Severity | Meaning |
|----------|---------|
| CRITICAL | Will cause bugs, data loss, security issues, or accessibility barriers in production |
| MAJOR | Significant issue affecting maintainability, performance, or user experience |
| MINOR | Style, convention, or minor improvement opportunity |

Each finding includes:
- Unique ID (agent-specific prefix + number)
- Title
- Severity
- File path and line number
- Description of the issue
- Description of the fix

---

## Consolidation Output

The consolidation agent produces:

1. **Severity table** -- counts by priority tier (P0-P3)
2. **Findings register** -- all findings with IDs, priorities, and batch assignments
3. **Implementation batches** -- grouped findings with effort estimates and dependencies
4. **Dependency graph** -- batch execution order
5. **Sprint execution order** -- recommended sequence for addressing batches

See `subagents/audit-consolidation.md` for the full output format.

---

## Post-Audit Actions

After the consolidation report is produced:

1. Review the P0 (critical) findings with the user immediately
2. Create issues/tasks for P1 and P2 findings
3. Add P3 findings to the backlog
4. Update DELTA_TRACKING.md with the audit results
5. Schedule the first implementation batch

---

## Customization Points

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{project_name}` | Name of the project being audited | "MyApp" |
| `{tech_stack}` | Technologies in use | "React + Node.js + PostgreSQL" |
| `{source_directories}` | Directories to scan | `src/`, `server/`, `lib/` |
| `{current_date}` | Date of the audit run | "2026-03-14" |
