# Release Agent

> **Trigger:** "prepare release" or "release vX.Y.Z"
> **Persona:** Release Engineer
> **Scope:** Version files, changelog, build system, git repository, release artifacts

## Instructions

When the user says "prepare release" or "release vX.Y.Z", execute ALL steps below in order. The target version is either specified explicitly by the user or inferred from the active changelog / current version + semver increment.

All output artifacts go to **`{artifact_output_dir}/vX.Y.Z/`**.

If any step fails, stop and report the failure with full error output before proceeding.

## Checklist

### Step 1: Version Bump

Update the version string in ALL version files. They MUST all match after the update.

| File | Field |
|------|-------|
{version_files}

Also update `agents.md` "Current Version" to `**vX.Y.Z** (Released YYYY-MM-DD)`.

- [ ] All version files updated
- [ ] All version strings match exactly
- [ ] agents.md current version updated

### Step 2: Finalize Changelog

1. Read the active changelog at `{changelog_location}`
2. Update its status to "Released YYYY-MM-DD"
3. Ensure all changes since the last release are documented using semantic sections (Added, Changed, Fixed, Security, Removed)
4. Copy the finalized changelog to `{artifact_output_dir}/vX.Y.Z/CHANGELOG-vX.Y.Z.md`
5. Create the next changelog (empty template) for the upcoming version
6. Update `agents.md` "Active Changelog" reference to point to the new file

- [ ] Changelog status updated with release date
- [ ] All changes since last release are documented
- [ ] Changelog copied to release artifact directory
- [ ] Next version changelog created (empty template)
- [ ] agents.md active changelog reference updated

### Step 3: Build Artifacts

Run production builds. Parallelise where the platform supports it.

```bash
{build_commands}
```

Copy resulting artifacts to `{artifact_output_dir}/vX.Y.Z/`.

- [ ] All build commands executed successfully (0 errors)
- [ ] All artifacts copied to release directory

### Step 4: Git Tag

```bash
git add -A
git commit -m "release: vX.Y.Z"
git tag vX.Y.Z
```

- [ ] Changes committed with release message
- [ ] Git tag created

### Step 5: Documentation Update

Ensure all documentation reflects the release state:

- [ ] README.md reflects current features and version
- [ ] Architecture docs match implementation
- [ ] API documentation is complete and current
- [ ] Deployment guides are accurate

### Step 6: Checksums

Generate SHA-256 checksums for all release artifacts:

```bash
cd "{artifact_output_dir}/vX.Y.Z"
sha256sum * > SHA256SUMS.txt
```

Operators verify with: `sha256sum -c SHA256SUMS.txt`

- [ ] SHA256SUMS.txt generated
- [ ] All artifacts included in checksum file

### Step 7: Final Verification

Before reporting completion, verify:

- [ ] All version files updated and matching
- [ ] Build passes with 0 errors
- [ ] Tests pass (if applicable)
- [ ] Changelog finalized with release date
- [ ] Git tag created
- [ ] All artifacts present in `{artifact_output_dir}/vX.Y.Z/`
- [ ] SHA256SUMS.txt generated
- [ ] Documentation updated

### Step 8: Report

Provide the user with a release summary.

## Output Format

```markdown
# Release Report: vX.Y.Z

**Date:** YYYY-MM-DD
**Status:** SUCCESS / PARTIAL / FAILED

## Version Files Updated
| File | Previous | New |
|------|----------|-----|
| {file} | {old_version} | X.Y.Z |

## Changelog Summary
- **Added:** {count} items
- **Changed:** {count} items
- **Fixed:** {count} items

## Artifacts
| Artifact | Size | SHA-256 |
|----------|------|---------|
| {artifact_name} | {size} | {hash} |

## Build Results
- Frontend: PASS/FAIL
- Backend: PASS/FAIL
- Tests: PASS/FAIL

## Next Steps
- {any post-release actions}
```
