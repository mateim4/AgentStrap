# Obsidian Changelog Entry Template

> This template is used to generate individual version changelog files in the Obsidian vault. Each version gets its own note file (e.g., `V.1.0.md`, `V.1.1.md`) stored in `{vault}/{projects_folder}/{project_emoji} {project_name}/Changelog/`.

---

## Template: `V.{X}.{Y}.md`

```markdown
# {project_name} — Version {X}.{Y}.{Z}

**Status:** In Development
**Date Started:** {date}
**Release Date:** —
**Previous Version:** [[V.{prev_version}]]

---

## Added
<!-- New features, new capabilities, new files/modules -->

- **{feature_name}** — {description} (file: `{path}`)

## Changed
<!-- Changes to existing behavior, API modifications, UI updates -->

## Fixed
<!-- Bug fixes, error corrections, crash fixes -->

## Security
<!-- Vulnerability patches, security hardening, dependency updates for CVEs -->

## Removed
<!-- Features, files, or capabilities that have been removed -->

---

## Migration Notes
<!-- Include if there are breaking changes, database migrations, or upgrade steps -->

None for this release.

---

## Technical Notes
<!-- Internal notes for developers — architectural decisions, known issues, trade-offs -->

---

## Release Checklist
- [ ] All version files updated and matching
- [ ] `{build_command}` passes with 0 errors
- [ ] `{test_command}` passes
- [ ] All items above documented
- [ ] CLAUDE.md / agents.md version references updated
- [ ] Git tag created: `v{X}.{Y}.{Z}`
- [ ] Status updated to "Released" with date
- [ ] Next changelog file created: [[V.{next_version}]]
```

---

## When Status Changes to Released

When the user triggers a version release, update the file:

1. Change `**Status:** In Development` to `**Status:** Released`
2. Fill in `**Release Date:** {YYYY-MM-DD}`
3. Complete the Release Checklist
4. Create the next version file using this template

---

## Naming Convention

| Version | File Name | Obsidian Link |
|---------|-----------|---------------|
| 1.0.0 | `V.1.0.md` | `[[V.1.0]]` |
| 1.1.0 | `V.1.1.md` | `[[V.1.1]]` |
| 1.2.0 | `V.1.2.md` | `[[V.1.2]]` |
| 2.0.0 | `V.2.0.md` | `[[V.2.0]]` |

The patch version (`.Z`) is omitted from the filename for cleanliness. The full semver version is inside the file content.
