# Obsidian Feature Specification Template

> This template is used to generate feature specification notes in the Obsidian vault. Each feature gets its own note stored in `{vault}/{projects_folder}/{project_emoji} {project_name}/Feature Pipeline/`.

---

## Template: `{feature_name}.md`

```markdown
# Feature: {feature_name}

**Status:** Proposed | In Design | In Development | Testing | Complete | Deferred
**Priority:** Critical | High | Medium | Low
**Target Version:** {target_version}
**Author:** {author}
**Date Created:** {date}
**Last Updated:** {date}

---

## Summary

<!-- One paragraph describing what this feature does and why it matters. -->

{feature_summary}

---

## Motivation

<!-- Why is this feature needed? What problem does it solve? Who benefits? -->

### Problem Statement
{problem_description}

### User Impact
{who_benefits_and_how}

### Business Value
{business_justification}

---

## Proposed Solution

### Overview
<!-- High-level description of the solution approach. -->

{solution_overview}

### User Flow
<!-- Step-by-step description of how a user interacts with this feature. -->

1. {step_1}
2. {step_2}
3. {step_3}

### Technical Approach
<!-- How will this be implemented? Key architectural decisions. -->

{technical_approach}

### API Changes
<!-- New or modified API endpoints, request/response formats. -->

| Method | Endpoint | Description |
|--------|----------|-------------|
| {method} | {endpoint} | {description} |

### Database Changes
<!-- New tables, columns, indexes, or migrations required. -->

{database_changes}

### UI/UX Changes
<!-- Wireframes, mockups, or descriptions of UI changes. -->

{ui_changes}

---

## Scope

### In Scope
- {in_scope_item}
- {in_scope_item}

### Out of Scope
- {out_of_scope_item}
- {out_of_scope_item}

### Dependencies
<!-- Other features, systems, or changes this depends on. -->

- {dependency}

---

## Acceptance Criteria

<!-- Specific, testable conditions that must be true for this feature to be considered complete. -->

- [ ] {criterion_1}
- [ ] {criterion_2}
- [ ] {criterion_3}
- [ ] {criterion_4}
- [ ] Documentation updated
- [ ] Changelog entry added

---

## Testing Strategy

### Unit Tests
- {test_description}

### Integration Tests
- {test_description}

### Manual Testing
- {test_description}

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| {risk} | Low/Med/High | Low/Med/High | {mitigation} |

---

## Implementation Notes

<!-- Notes accumulated during implementation. Updated as work progresses. -->

### Decisions Made
- {date}: {decision} — {rationale}

### Known Issues
- {issue_description}

### Performance Considerations
- {performance_note}

---

## Related

- Version: [[Changelog/V.{target_version}]]
- Related Features: [[{related_feature}]]
- Architecture: [[Architecture/{related_architecture_doc}]]

---

*Feature spec created {date}. Follow this specification during implementation.*
```

---

## File Naming Convention

Feature spec files should be named using the feature title in title case:
- `User Authentication Flow.md`
- `Dashboard Performance Optimization.md`
- `Export to PDF.md`

Avoid abbreviations and technical jargon in filenames — they should be human-readable in the Obsidian sidebar.

---

## Status Workflow

```
Proposed -> In Design -> In Development -> Testing -> Complete
                |                                       |
                +--------> Deferred <-------------------+
```

- **Proposed:** Idea captured, not yet analyzed
- **In Design:** Being specified and designed
- **In Development:** Implementation in progress
- **Testing:** Implementation complete, being verified
- **Complete:** All acceptance criteria met, merged
- **Deferred:** Postponed — include reason in Implementation Notes
