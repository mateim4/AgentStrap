# Claude Code Adapter

## Adapter Metadata

- **Target Tool:** Claude Code (CLI agent — `claude` command)
- **Output Files:**
  - `.claude/CLAUDE.md` — Main instruction file (auto-loaded by Claude Code)
  - `.claude/settings.local.json` — Tool permissions and additional directories
- **Richness Level:** Full — Claude Code has the richest tool capabilities (Task tool for parallel agents, Bash for builds, file editing, etc.), so this adapter inlines procedures directly rather than just referencing them.
- **When to Generate:** Always (Claude Code is the primary target for AgentStrap)

## Instructions for the Bootstrapping Agent

### Generating CLAUDE.md

This is the most comprehensive adapter output. Unlike other adapters that reference `agents.md`, CLAUDE.md should be **self-contained** because Claude Code reads it automatically and can execute inline procedures directly.

**Required sections:**
1. Project Overview — from `{project_name}` and `{project_description}`
2. Current Version — `{current_version}` with release date
3. Version Files Table — all files containing version numbers
4. Key Paths — directory structure with purposes
5. Build Commands — install, dev, build, test
6. UX Design Rules — only if `{frontend_tech}` is not "None"
7. Versioning & Changelog Process — rules, format, Obsidian path references
8. Release Procedure — full inline steps (Claude Code executes these)
9. Full Audit Procedure — parallel Task tool agents (Claude Code-specific)
10. Security Audit Procedure — only if "Security" was selected in audit areas
11. Special Commands — trigger phrases and what they execute

**Conditional sections:**
- If the project has a frontend: include UX Design Rules section
- If the project has security audits: include Full Security Audit Procedure
- If the project uses Obsidian: include vault path references in changelog
- If the project has deployment artifacts: include deployment README generation in release

### Generating settings.local.json

Generate permissions based on the project's tech stack:
- Always allow: `Bash(git *)`, `Bash(ls *)`, `Bash(mkdir *)`
- If Node.js/npm: `Bash(npm *)`, `Bash(npx *)`
- If Python: `Bash(pip *)`, `Bash(python *)`
- If Rust: `Bash(cargo *)`
- If Helm: `Bash(helm *)`
- If Docker: `Bash(docker *)`
- If Obsidian vault configured: add `additionalDirectories` entry

---

## Template: `.claude/CLAUDE.md`

```markdown
# {project_name} Project Instructions

## Project Overview
{project_name} is {project_description}.

## Current Version
**{current_version}** (Released {release_date})

## Versioning & Changelog Process

### Changelog Location
{changelog_location_description}

### Active Changelog
The current development changelog is: **{active_changelog_file}**

### Rules
1. **Log all changes** — Every user-requested change must be logged in the active changelog
2. **Use semantic sections** — Added, Changed, Fixed, Security, Removed
3. **Be specific** — Include file paths or component names when relevant
4. **On version increment** — When user says to increment version:
   - Update the "Status" in current changelog to "Released" with date
   - Create new changelog file (e.g., {next_changelog_example})
   - Update this file's "Active Changelog" reference

### Changelog Entry Format
\```markdown
### Added
- **Feature Name** — Brief description (file: `path/to/file`)

### Fixed
- **Bug description** — What was wrong and how it was fixed
\```

## Key Paths
{key_paths}

## Build Commands
{build_commands}

{ux_design_rules_section}

---

## Prepare Release Procedure

When the user says **"Prepare release"** or **"Release vX.Y.Z"**, execute ALL of the following steps. The target version is either specified by the user or inferred from the active changelog filename. All output artifacts go to **{release_output_path}**.

### Step 1: Version Bump (all version files)

Update the version string in these files — they MUST all match:

{version_files_table}

Also update `CLAUDE.md` -> "Current Version" to `**vX.Y.Z** (Released YYYY-MM-DD)`.

### Step 2: Finalize Changelog

1. Read the active changelog from {changelog_location}
2. Update its `Status` line to `**Released** YYYY-MM-DD`
3. Copy it to the release output directory as `CHANGELOG-vX.Y.Z.md`
4. Create the next changelog file with empty template
5. Update `CLAUDE.md` -> "Active Changelog" to point to the new file

### Step 3: Build Artifacts

Run these builds (parallelise where possible):

{build_steps}

### Step 4: Git Tag

```bash
git add -A && git commit -m "release: vX.Y.Z"
git tag vX.Y.Z
```

{additional_release_steps}

### Step 5: Final Checklist

Before reporting completion, verify:
- [ ] All version files updated and matching
- [ ] Build passes with 0 errors
- [ ] Tests pass
- [ ] Changelog finalised with release date
- [ ] Git tag created
- [ ] All artifacts present in release directory

Report the final list of artifacts with file sizes.

---

## Full Audit Procedure

When the user says **"Run a Full Audit"**, launch all audit agents **in parallel** using the Task tool. Each agent should:
1. Read all relevant source files for their domain
2. Produce a structured report with findings categorized by severity (Critical / Major / Minor)
3. Include file paths, line numbers, and specific fix descriptions

After all agents complete, run a **consolidation agent** that:
1. Reads all agent reports
2. Deduplicates findings (same root cause reported by multiple agents)
3. Assigns unique IDs (F-01, F-02, ...) and priority tiers (P0-P3)
4. Groups findings into implementation batches with dependency graph
5. Writes a consolidated audit plan

### Audit Agents

Each agent is launched as a `Task` (subagent_type: `general-purpose`). All agents should be launched in a **single message** for maximum parallelism.

{audit_agents_section}

### Issue Format

Each agent should produce findings with this structure:
\```markdown
# [Domain] Audit: [Title]

*Generated by [Persona]*
*Audit Date: [date]*

## Findings

### CRITICAL
#### C1. [Title]
**Severity:** CRITICAL
**File:** `path/to/file.ext:line`
**What happens:** [description]
**What should happen:** [fix description]

### MAJOR
#### M1. [Title]
...

### MINOR
#### m1. [Title]
...
\```

### Consolidation Step

After all agents complete, launch a consolidation agent that:
1. Reads all agent reports
2. Deduplicates (same root cause from multiple agents -> single finding)
3. Assigns F-XX IDs and P0-P3 priority tiers
4. Groups into implementation batches (A-N) with dependency graph
5. Writes consolidated plan
6. Recommends execution order

{security_audit_section}
```

---

## Template: `.claude/settings.local.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(ls *)",
      "Bash(mkdir *)",
      {package_manager_permissions}
      {build_tool_permissions}
      {additional_permissions}
    ],
    "deny": []
  },
  "additionalDirectories": [
    {additional_directories}
  ]
}
```

### Permission Generation Rules

The bootstrapping agent should generate permissions based on the detected tech stack:

| Tech Stack | Permissions to Add |
|------------|-------------------|
| Node.js / npm | `"Bash(npm *)"`, `"Bash(npx *)"` |
| Node.js / pnpm | `"Bash(pnpm *)"` |
| Node.js / yarn | `"Bash(yarn *)"` |
| Python / pip | `"Bash(pip *)"`, `"Bash(python *)"` |
| Python / poetry | `"Bash(poetry *)"` |
| Rust / cargo | `"Bash(cargo *)"` |
| Go | `"Bash(go *)"` |
| .NET | `"Bash(dotnet *)"` |
| Docker | `"Bash(docker *)"` |
| Helm | `"Bash(helm *)"` |
| Terraform | `"Bash(terraform *)"` |

### Additional Directories Rules

| Condition | Directory to Add |
|-----------|-----------------|
| Obsidian vault configured | `"{obsidian_vault_path}"` |
| Monorepo with separate workspace | Path to the workspace root |
| External documentation location | Path to the docs directory |

---

## Conditional Section Templates

### UX Design Rules Section (include if frontend_tech != "None")

```markdown
## UX Design Rules
{ux_design_rules}
```

Example content (adapt to the project's design system):
```markdown
## UX Design Rules
- **Text color rule**: Body/label text uses ONLY `--text-primary`, `--text-secondary`, or `--text-muted`. Semantic colors (`--color-warning`, `--color-error`, `--color-success`) are reserved for icons, status-badge backgrounds, and inline-alert borders — never applied to text directly.
- **Component standards**: Always use the project's design system components. Never use raw HTML form elements.
- **Spacing**: All spacing uses design tokens. No magic numbers.
- **Dark mode**: All new UI must work in both light and dark themes.
```

### Security Audit Section (include if "Security" selected in audit areas)

```markdown
---

## Full Security Audit Procedure

When the user says **"Run a full security audit"**, determine the **deployment context** from the prompt:
- **"Run a full security audit (air-gapped)"** -> Air-gapped threat model
- **"Run a full security audit (internet-facing)"** -> Internet-facing threat model

If the deployment context is not specified or ambiguous, **ask before proceeding**.

Launch all security audit agents **in parallel** using the Task tool. Each agent prompt MUST include the deployment context preamble.

After all agents complete, run a **consolidation agent** that produces a formal security audit report.

### Deployment Context Preamble

Inject this into **every** agent prompt:

\```
DEPLOYMENT CONTEXT: [AIR-GAPPED | INTERNET-FACING]

When classifying severity:
- AIR-GAPPED: Compensating controls (physical access, isolated network) may reduce severity.
  Use deployment context badges: APPLIES / REDUCED / N/A
- INTERNET-FACING: All findings apply at full severity. No compensating controls.
  All findings get badge: APPLIES
\```

### Security Audit Agents

{security_audit_agents}

### Agent Report Format

Each agent produces findings in this structure:

\```markdown
# [Domain] Security Audit

*Agent: [Persona]*
*Date: [date]*
*Deployment Context: [Air-Gapped|Internet-Facing]*

## Findings

### S-XX: [Title]
**Severity:** CRITICAL | HIGH | MEDIUM | LOW
**Deployment Context:** APPLIES | REDUCED | N/A
**File:** `path/to/file.ext:line`
**STRIDE Category:** Spoofing | Tampering | Repudiation | Info Disclosure | DoS | Elevation of Privilege
**What happens:** [description]
**What should happen:** [fix description]
**Regulatory Reference:** (if applicable)
\```

### Consolidation Step

After all agents complete, launch a consolidation agent that:
1. Reads all agent reports
2. Deduplicates findings
3. Assigns unique IDs (S-01, S-02, ...) and scores each as PASS / PARTIAL / FAIL
4. Groups findings by audit domain
5. Annotates each finding with the deployment context badge
6. Compares against the previous audit report (if one exists)
7. Computes domain scores and overall score
8. Writes the full report to {security_audit_output_path}
```
