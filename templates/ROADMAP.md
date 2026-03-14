# Roadmap Template

> This template is used by the bootstrapping agent to generate `{docs_location}/planning/ROADMAP.md` in the target project. It tracks strategic priorities, phases, and milestones.

---

## Template

```markdown
# {project_name} — Project Roadmap

> **Last Updated:** {setup_date}
> **Current Phase:** {current_phase}
> **Current Version:** {current_version}

---

## Vision

{project_description_long}

---

## Phase Overview

| Phase | Name | Status | Target | Key Deliverables |
|-------|------|--------|--------|-----------------|
| 1 | {phase_1_name} | {phase_1_status} | {phase_1_target} | {phase_1_deliverables} |
| 2 | {phase_2_name} | {phase_2_status} | {phase_2_target} | {phase_2_deliverables} |
| 3 | {phase_3_name} | {phase_3_status} | {phase_3_target} | {phase_3_deliverables} |
| 4 | {phase_4_name} | {phase_4_status} | {phase_4_target} | {phase_4_deliverables} |

**Status Legend:** Not Started | In Progress | Complete | Deferred

---

## Phase 1: {phase_1_name}

**Status:** {phase_1_status}
**Target:** {phase_1_target}
**Description:** {phase_1_description}

### Milestones

| ID | Milestone | Status | Completion Date | Notes |
|----|-----------|--------|-----------------|-------|
| M1.1 | {milestone_name} | {status} | | |
| M1.2 | {milestone_name} | {status} | | |
| M1.3 | {milestone_name} | {status} | | |

### Key Tasks

- [ ] {task_description}
- [ ] {task_description}
- [ ] {task_description}

---

## Phase 2: {phase_2_name}

**Status:** {phase_2_status}
**Target:** {phase_2_target}
**Description:** {phase_2_description}

### Milestones

| ID | Milestone | Status | Completion Date | Notes |
|----|-----------|--------|-----------------|-------|
| M2.1 | {milestone_name} | {status} | | |
| M2.2 | {milestone_name} | {status} | | |

### Key Tasks

- [ ] {task_description}
- [ ] {task_description}

---

## Phase 3: {phase_3_name}

**Status:** {phase_3_status}
**Target:** {phase_3_target}
**Description:** {phase_3_description}

### Milestones

| ID | Milestone | Status | Completion Date | Notes |
|----|-----------|--------|-----------------|-------|
| M3.1 | {milestone_name} | {status} | | |
| M3.2 | {milestone_name} | {status} | | |

### Key Tasks

- [ ] {task_description}
- [ ] {task_description}

---

## Phase 4: {phase_4_name}

**Status:** {phase_4_status}
**Target:** {phase_4_target}
**Description:** {phase_4_description}

### Milestones

| ID | Milestone | Status | Completion Date | Notes |
|----|-----------|--------|-----------------|-------|
| M4.1 | {milestone_name} | {status} | | |
| M4.2 | {milestone_name} | {status} | | |

### Key Tasks

- [ ] {task_description}
- [ ] {task_description}

---

## Backlog

Items not yet assigned to a phase:

| Priority | Item | Rationale | Blocked By |
|----------|------|-----------|------------|
| High | {item} | {rationale} | {blocker_or_none} |
| Medium | {item} | {rationale} | |
| Low | {item} | {rationale} | |

---

## Decision Log

| Date | Decision | Rationale | Impact |
|------|----------|-----------|--------|
| {setup_date} | Adopted AgentStrap AI workflow | Standardize AI-assisted development | All AI agents follow agents.md |
| | | | |

---

## Review Schedule

- **Weekly:** Check milestone progress, update task statuses
- **Per-phase completion:** Review phase deliverables, plan next phase
- **Per-release:** Update version, finalize changelog, review roadmap alignment

---

*This roadmap is a living document. Update it when priorities shift, milestones are completed, or new phases are identified.*
```

---

## Usage Notes for the Bootstrapping Agent

1. If the project is new (not started yet), create 3-4 phases with placeholder names and ask the user to fill them in
2. If the project is in progress, try to infer phases from the existing codebase and ask the user to confirm
3. The Phase Overview table should always be present as a quick-reference summary
4. Keep the Decision Log — it is valuable for understanding why the project evolved in a certain direction
5. The Backlog section catches ideas that do not fit into current phases
6. If the user provides fewer than 4 phases, reduce the template accordingly — do not pad with empty phases
