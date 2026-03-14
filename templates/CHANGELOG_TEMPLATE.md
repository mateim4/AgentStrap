# Changelog Template

> Based on [Keep a Changelog](https://keepachangelog.com/) format with semantic sections.
> The bootstrapping agent uses this template when generating initial changelog files and when creating new version changelog entries.

---

## Template: Single-File Changelog (CHANGELOG.md)

Use this format when the project uses a single `CHANGELOG.md` file in the project root.

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New features that have been added

### Changed
- Changes in existing functionality

### Deprecated
- Features that will be removed in upcoming releases

### Fixed
- Bug fixes

### Security
- Vulnerability fixes

### Removed
- Features that have been removed

---

## [{current_version}] - {release_date}

### Added
- Initial release features

---

[Unreleased]: https://github.com/{org}/{repo}/compare/v{current_version}...HEAD
[{current_version}]: https://github.com/{org}/{repo}/releases/tag/v{current_version}
```

---

## Template: Versioned Changelog Files (V.X.Y.md)

Use this format when the project uses separate version files (e.g., in an Obsidian vault or docs/changelog/ directory).

```markdown
# {project_name} — Version {version_number}

**Status:** In Development | Released YYYY-MM-DD
**Previous Version:** V.X.(Y-1)
**Next Version:** V.X.(Y+1)

---

## Added
- **Feature Name** — Brief description (file: `path/to/file`)
- **Feature Name** — Brief description

## Changed
- **What changed** — Description of the behavioral change

## Fixed
- **Bug description** — What was wrong and how it was fixed (file: `path/to/file`)

## Security
- **Security fix** — What vulnerability was addressed

## Removed
- **What was removed** — Why it was removed

---

## Migration Notes
<!-- Include if there are breaking changes or upgrade steps -->

None for this release.

---

## Release Checklist
- [ ] All version files updated
- [ ] Build passes
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Git tag created
```

---

## Section Definitions

| Section | What Goes Here |
|---------|---------------|
| **Added** | New features, new capabilities, new files/modules |
| **Changed** | Changes to existing behavior, API modifications, UI updates |
| **Deprecated** | Features marked for removal in a future version |
| **Fixed** | Bug fixes, error corrections, crash fixes |
| **Security** | Vulnerability patches, security hardening, dependency updates for CVEs |
| **Removed** | Features, files, or capabilities that have been removed |

## Entry Format Guidelines

- Start each entry with `- **Title** —` followed by a brief description
- Include file paths when relevant: `(file: \`path/to/file\`)`
- Be specific enough that someone can understand what changed without reading the diff
- Group related entries under a single bullet when they are part of the same change
- Use present tense for descriptions ("Add", "Fix", "Change", not "Added", "Fixed", "Changed")
