# Documentation Maintenance Protocol

> **Purpose:** Defines when, what, and how to update project documentation
> **Agent Definition:** `subagents/documentation-agent.md`

---

## Core Principle

Documentation must stay synchronized with implementation. Outdated documentation is worse than no documentation -- it actively misleads developers, operators, and AI agents.

---

## Primary Documents

| Document | Purpose | Update Frequency | Canonical Location |
|----------|---------|------------------|--------------------|
| `agents.md` | AI agent instructions, project context | When processes or project context change | Project root |
| `{delta_tracking_path}` | Cross-session change log | **Every session** | `{docs_location}/planning/` |
| `{roadmap_path}` | Strategic priorities and milestones | Phase/milestone changes | `{docs_location}/planning/` |
| `{changelog_location}` | Version history (user-facing) | Each feature, fix, or release | Project root or Obsidian vault |
| `README.md` | Project overview, setup, quick start | Feature additions, structural changes | Project root |
| `processes/*.md` | Process documentation | Process changes | `processes/` |
| `subagents/*.md` | Subagent definitions | Agent behavior changes | `subagents/` |

---

## Update Triggers

| Event | Documents to Update |
|-------|---------------------|
| Feature implemented | CHANGELOG, README (if user-facing), DELTA_TRACKING |
| Bug fixed | CHANGELOG, DELTA_TRACKING |
| Architecture change | Architecture docs, README (if structural), DELTA_TRACKING |
| API change | API docs, CHANGELOG, README (if public API) |
| Process change | Relevant process doc, agents.md |
| Configuration change | README (setup steps), deployment docs |
| Dependency added/removed | README (prerequisites), CHANGELOG |
| Version released | CHANGELOG (finalize), agents.md (version + active changelog), README (badges) |
| Security fix | CHANGELOG (Security section), security docs (if applicable) |
| Audit completed | DELTA_TRACKING, security docs (if security audit) |

---

## Quality Standards

### 1. DRY (Don't Repeat Yourself)

Each piece of information has ONE canonical location. Other documents reference it -- they never duplicate it.

**Example:**
- Build commands live in `agents.md`. The README links to `agents.md` for build instructions rather than duplicating them.
- Version number is defined in version files. `agents.md` references it. Do not hardcode the version in multiple prose documents.

### 2. Single Source of Truth

When information could live in multiple places, choose one authoritative location:

| Information | Canonical Location |
|-------------|-------------------|
| Current version | Version files (`{version_files}`) |
| Build commands | `agents.md` |
| Change history | `{changelog_location}` |
| Architecture decisions | `{docs_location}/architecture/` |
| Process definitions | `processes/` |
| Agent definitions | `subagents/` |

### 3. Date Everything

- Major documents include a "Last Updated: YYYY-MM-DD" field
- Changelog entries include dates
- Architecture Decision Records include decision dates
- Audit reports include the audit date
- DELTA_TRACKING entries include timestamps

### 4. Archive, Don't Delete

When documentation becomes outdated:
1. Move it to an archive location (e.g., `{docs_location}/archive/`)
2. Add a header note: `> Archived YYYY-MM-DD. Replaced by {new_document}. Reason: {reason}`
3. Remove links to the archived document from active navigation/indexes
4. Never silently delete documentation

### 5. Accuracy Over Completeness

A short, accurate document is better than a long, partially-outdated one. If you cannot verify a claim against the current codebase, either:
- Verify it (read the code)
- Mark it as unverified: `(unverified -- last checked YYYY-MM-DD)`
- Remove it

---

## Forbidden Practices

| Practice | Why It's Forbidden |
|----------|-------------------|
| Creating ad-hoc summary files (`SUMMARY.md`, `NOTES.md`, `QUICK_REF.md`) | Duplicates information, becomes stale immediately |
| Duplicating content across files | Creates synchronization burden, guarantees drift |
| Leaving outdated information in active docs | Actively misleads developers and AI agents |
| Skipping DELTA_TRACKING updates | Breaks cross-session continuity, causes lost/duplicated work |
| Committing documentation with placeholder text | Signals incompleteness and is easily mistaken for real content |
| TODO comments in docs without issue references | Creates invisible backlog items that are never addressed |

---

## Obsidian Vault Sync Rules

*Applicable when the project uses an Obsidian vault for documentation at `{obsidian_vault_path}`.*

### Canonical Locations

Determine which location is canonical for each document type:

| Document Type | Canonical Location | Mirror Location |
|--------------|-------------------|-----------------|
| Changelogs | `{changelog_canonical_location}` | `{changelog_mirror_location}` |
| Architecture docs | `{architecture_canonical_location}` | `{architecture_mirror_location}` |
| Security docs | `{security_canonical_location}` | `{security_mirror_location}` |
| Process docs | Always in-repo (`processes/`) | N/A (not mirrored) |
| Subagent definitions | Always in-repo (`subagents/`) | N/A (not mirrored) |

### Sync Direction

Changes flow FROM canonical TO mirror. Never edit the mirror directly.

### Sync Triggers

| Event | Sync Action |
|-------|-------------|
| Release prepared | Sync changelog from canonical to mirror |
| Audit completed | Write audit report to canonical, sync to mirror |
| Architecture decision made | Write ADR to canonical, sync to mirror |

### Conflict Resolution

If the canonical and mirror have diverged (both modified independently):
1. The canonical version wins
2. Diff the two versions to identify any unique content in the mirror
3. Manually merge any valuable mirror-only content back to canonical
4. Overwrite the mirror with the canonical version
5. Note the conflict and resolution in DELTA_TRACKING.md

---

## Documentation Review Checklist

Before merging/committing documentation changes:

- [ ] Information is accurate (verified against current codebase)
- [ ] No content duplication introduced
- [ ] "Last Updated" date is current
- [ ] All cross-references and links are valid
- [ ] No placeholder text remaining
- [ ] Follows the project's formatting conventions
- [ ] Obsidian vault synced (if applicable)
- [ ] DELTA_TRACKING.md updated with the documentation change
