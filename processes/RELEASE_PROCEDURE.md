# Release Procedure

> **Trigger:** User says "prepare release" or "release vX.Y.Z"
> **Agent Definition:** `subagents/release-agent.md`

Execute ALL steps in order. The target version is either specified by the user or inferred from the active changelog / current version with a semver increment.

All output artifacts go to **`{artifact_output_dir}/vX.Y.Z/`**.

---

## Step 1: Version Bump

Update the version string in ALL version files. They MUST all match after the update.

| File | Field |
|------|-------|
{version_files}

Also update `agents.md` "Current Version" to `**vX.Y.Z** (Released YYYY-MM-DD)`.

**Verification:** Read each file back and confirm the version string matches.

---

## Step 2: Finalize Changelog

1. Read the active changelog at `{changelog_location}`
2. Update its status/header to include the release date: `Released YYYY-MM-DD`
3. Ensure all changes since the last release are documented under semantic sections:
   - **Added** -- new features
   - **Changed** -- changes in existing functionality
   - **Fixed** -- bug fixes
   - **Security** -- security-related changes
   - **Removed** -- removed features
4. Copy the finalized changelog to `{artifact_output_dir}/vX.Y.Z/CHANGELOG-vX.Y.Z.md`
5. Create the next changelog file (empty template with "Unreleased" status)
6. Update `agents.md` "Active Changelog" reference to point to the new file

---

## Step 3: Build Artifacts

Run production builds. Parallelise where the platform supports it.

```bash
{build_commands}
```

Copy resulting artifacts to `{artifact_output_dir}/vX.Y.Z/`.

**Failure handling:** If any build command fails, stop and report the full error output to the user before proceeding.

---

## Step 4: Run Tests

```bash
{test_commands}
```

All tests must pass. If any tests fail, report the failures and ask the user whether to proceed or abort.

---

## Step 5: Git Tag

```bash
git add -A
git commit -m "release: vX.Y.Z"
git tag vX.Y.Z
```

Do NOT push to remote unless the user explicitly requests it.

---

## Step 6: Documentation Update

Ensure all documentation reflects the release state:

- [ ] README.md reflects current features and version
- [ ] Architecture docs match implementation
- [ ] API documentation is complete and current
- [ ] Deployment guides are accurate for this version

If the project uses an Obsidian vault, sync the changelog per the documentation protocol.

---

## Step 7: Checksums

Generate SHA-256 checksums for all release artifacts:

```bash
cd "{artifact_output_dir}/vX.Y.Z"
sha256sum *.{tgz,msi,exe,bundle,tar.gz,zip} > SHA256SUMS.txt 2>/dev/null
# Or for all files:
sha256sum * > SHA256SUMS.txt
```

Operators verify integrity with: `sha256sum -c SHA256SUMS.txt`

---

## Step 8: Final Checklist

Before reporting completion, verify every item:

- [ ] All version files updated and matching
- [ ] Build passes with 0 errors
- [ ] Tests pass
- [ ] Changelog finalized with release date
- [ ] Next changelog created (empty template)
- [ ] Git tag created
- [ ] All artifacts present in `{artifact_output_dir}/vX.Y.Z/`
- [ ] SHA256SUMS.txt generated and includes all artifacts
- [ ] Documentation updated
- [ ] agents.md updated (current version + active changelog)

Report the final list of artifacts with file sizes and SHA-256 hashes.

---

## Customization Points

Projects using this procedure must define the following placeholders in their `agents.md` or project configuration:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{version_files}` | Table of files containing version numbers | `package.json`, `Cargo.toml` |
| `{changelog_location}` | Path to the active changelog | `CHANGELOG.md` or Obsidian vault path |
| `{build_commands}` | Commands to produce release artifacts | `npm run build` |
| `{test_commands}` | Commands to run the test suite | `npm test` |
| `{artifact_output_dir}` | Directory for release artifacts | `./releases/` or external path |
