# Obsidian Research Note Template

> This template is used to generate research notes in the Obsidian vault. Research notes capture investigations, technology evaluations, design explorations, and architectural analysis. Stored in `{vault}/{projects_folder}/{project_emoji} {project_name}/Research/`.

---

## Template: `{research_topic}.md`

```markdown
# Research: {research_topic}

**Date:** {date}
**Author:** {author}
**Status:** In Progress | Complete | Abandoned
**Related Feature:** [[Feature Pipeline/{related_feature}]] | None
**Tags:** #{tag1} #{tag2}

---

## Question / Objective

<!-- What are you trying to figure out? What question needs answering? -->

{research_question}

---

## Background

<!-- Context that led to this research. Why is this important now? -->

{background_context}

---

## Findings

### Option 1: {option_name}

**Description:** {description}

**Pros:**
- {pro}
- {pro}

**Cons:**
- {con}
- {con}

**Effort Estimate:** {effort}

### Option 2: {option_name}

**Description:** {description}

**Pros:**
- {pro}

**Cons:**
- {con}

**Effort Estimate:** {effort}

### Option 3: {option_name}
...

---

## Comparison Matrix

| Criteria | Option 1 | Option 2 | Option 3 |
|----------|----------|----------|----------|
| {criterion_1} | {rating} | {rating} | {rating} |
| {criterion_2} | {rating} | {rating} | {rating} |
| {criterion_3} | {rating} | {rating} | {rating} |
| **Overall** | {rating} | {rating} | {rating} |

---

## Experiments / Proof of Concept

<!-- If you built anything to test the options, document it here. -->

### Experiment: {experiment_name}
**What was tested:** {description}
**Setup:** {how_it_was_set_up}
**Results:** {what_happened}
**Conclusion:** {what_this_means}

---

## Recommendation

<!-- Your recommended approach based on the research. -->

**Recommended Option:** {option_name}

**Rationale:** {why_this_option}

**Trade-offs Accepted:** {what_we_are_giving_up}

**Next Steps:**
1. {next_step}
2. {next_step}

---

## Sources and References

- [{source_title}]({url}) — {brief_description}
- [{source_title}]({url}) — {brief_description}
- Internal: [[{related_obsidian_note}]] — {brief_description}

---

## Open Questions

<!-- Questions that remain unanswered after this research. -->

- [ ] {open_question}
- [ ] {open_question}

---

## Decision Log

<!-- Record decisions made based on this research. -->

| Date | Decision | Decided By | Rationale |
|------|----------|-----------|-----------|
| {date} | {decision} | {who} | {why} |

---

*Research note created {date}. Update status to "Complete" when the research objective has been answered.*
```

---

## File Naming Convention

Research notes should be named descriptively:
- `Authentication Library Comparison.md`
- `Database Migration Strategy.md`
- `WebSocket vs SSE for Real-Time Updates.md`
- `Performance Profiling Results 2026-03.md`

Use the topic as the filename. If the research is dated (e.g., benchmark results), include the date.

---

## Status Workflow

```
In Progress -> Complete
     |
     +-------> Abandoned (include reason in notes)
```

- **In Progress:** Actively being researched
- **Complete:** Question answered, recommendation made
- **Abandoned:** Research no longer relevant — document why in the note

---

## Tag Suggestions

Use Obsidian tags to categorize research notes:

| Tag | Usage |
|-----|-------|
| `#research/technology` | Technology evaluation or comparison |
| `#research/architecture` | Architectural analysis or design exploration |
| `#research/performance` | Performance investigation or benchmarking |
| `#research/security` | Security analysis or threat assessment |
| `#research/ux` | UX research, user testing, design exploration |
| `#research/integration` | Third-party integration research |
| `#research/migration` | Migration strategy research |
