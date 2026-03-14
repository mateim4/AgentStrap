# Handoff Template

> This template is used by the bootstrapping agent to generate `{docs_location}/planning/HANDOFF.md` in the target project. It provides a structured format for session-to-session handoffs between AI agents (or between AI and human developers).

---

## Template

```markdown
# Session Handoff — {project_name}

> **Purpose:** Structured notes for the next AI agent (or developer) picking up where the previous session left off. This file captures context that DELTA_TRACKING.md's entry format is too compact to hold.
>
> **When to use:** At the end of a session where significant work is incomplete, or when the next session will need deep context about what was done and why.
>
> **Relationship to DELTA_TRACKING.md:** DELTA_TRACKING captures *what* changed. This file captures *why*, *what's next*, and *what to watch out for*.

---

## Latest Handoff

### Session: {date} — {brief_title}

**Agent/Developer:** {who}
**Duration:** {approximate_duration}
**Overall Status:** {Completed | Partially Complete | Blocked}

#### What Was Done
<!-- Narrative description of what was accomplished. More detail than DELTA_TRACKING entries. -->

- {description_of_work_done}
- {description_of_work_done}

#### What's Pending
<!-- Specific tasks that still need to be done. Ordered by priority. -->

1. **{task_title}** — {description}
   - Files involved: `path/to/file`
   - Current state: {what's been done so far}
   - Next step: {what to do next}

2. **{task_title}** — {description}
   - Files involved: `path/to/file`
   - Next step: {what to do next}

#### Blockers
<!-- Anything preventing progress. Include workarounds if known. -->

- **{blocker_title}:** {description}
  - Workaround: {workaround_or_none}
  - Who can unblock: {person_or_action_needed}

#### Context for Next Session
<!-- Key decisions, trade-offs, and context that the next agent/developer needs to understand. -->

- {important_context_point}
- {important_context_point}

#### Files to Review First
<!-- Ordered list of files the next agent should read before starting work. -->

1. `{file_path}` — {why_to_read_it}
2. `{file_path}` — {why_to_read_it}

#### Open Questions
<!-- Questions that need answers before proceeding. Tag the user if needed. -->

- [ ] {question_for_user_or_team}
- [ ] {question_for_user_or_team}

---

## Previous Handoffs

<!-- Move old handoffs here when writing a new one. Keep the 3 most recent. Archive older ones by deleting them (the information is preserved in DELTA_TRACKING.md and git history). -->

### Session: {date} — {brief_title}
...

---

## Handoff Protocol

### When to Write a Handoff

Write a handoff entry when:
- The session ends with incomplete work
- Complex decisions were made that need explanation
- The next session will be by a different agent or developer
- There are blockers that need human intervention
- Architecture or design trade-offs were made that affect future work

### When NOT to Write a Handoff

Skip the handoff when:
- All requested work was completed cleanly
- The DELTA_TRACKING entry is sufficient context
- The next task is unrelated to current work

### Handoff Quality Checklist

Before finalizing a handoff, verify:
- [ ] "What's Pending" has specific, actionable next steps (not vague descriptions)
- [ ] "Files to Review" lists the minimum set needed (not everything you touched)
- [ ] "Blockers" includes workarounds where possible
- [ ] "Context" explains *why*, not just *what*
- [ ] "Open Questions" are specific enough to answer
```

---

## Usage Notes for the Bootstrapping Agent

1. Generate this file with the "Latest Handoff" section filled with the initial setup handoff
2. The "Previous Handoffs" section starts empty
3. The "Handoff Protocol" section should remain as-is — it is instructional for future agents
4. Keep the handoff limit at 3 most recent to prevent the file from growing unbounded
5. The initial handoff from bootstrapping should note:
   - What was set up (AgentStrap workspace)
   - What the user should review/customize
   - Any open questions from the setup process
