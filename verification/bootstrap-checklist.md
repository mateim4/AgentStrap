# Post-Bootstrap Verification Checklist

> Run through this checklist after the bootstrap completes to verify everything was generated correctly.

---

## File Existence

### Always Generated
- [ ] `agents.md` exists in project root
- [ ] `.agentstrap/config.json` exists with valid JSON
- [ ] `.agentstrap/subagents/session-agent.md` exists
- [ ] `.agentstrap/subagents/documentation-agent.md` exists
- [ ] `.agentstrap/subagents/release-agent.md` exists
- [ ] `.agentstrap/processes/RELEASE_PROCEDURE.md` exists
- [ ] `.agentstrap/processes/DOCUMENTATION_PROTOCOL.md` exists
- [ ] `.agentstrap/templates/CHANGELOG_TEMPLATE.md` exists
- [ ] `.agentstrap/templates/DELTA_TRACKING.md` exists
- [ ] `.agentstrap/templates/ROADMAP.md` exists
- [ ] `.agentstrap/templates/HANDOFF.md` exists

### Conditional Files
- [ ] Agent-specific instruction files exist for each selected agent
- [ ] Audit subagent files exist for each selected audit domain
- [ ] `.agentstrap/subagents/audit-consolidation.md` exists (if any audit selected)
- [ ] `.agentstrap/processes/AUDIT_PROCEDURE.md` exists (if any audit selected)
- [ ] `.agentstrap/processes/SECURITY_AUDIT_PROCEDURE.md` exists (if Security selected)
- [ ] `.agentstrap/templates/UI_UX_ACCEPTANCE_CRITERIA.md` exists (if frontend project)
- [ ] `.agentstrap/templates/AUDIT_FINDING_TEMPLATE.md` exists (if any audit selected)

### Documentation Structure
- [ ] If in-project docs: `docs/planning/DELTA_TRACKING.md` exists
- [ ] If in-project docs: `docs/planning/ROADMAP.md` exists
- [ ] If in-project docs: `docs/planning/HANDOFF.md` exists
- [ ] If Obsidian: project folder exists in vault at confirmed path
- [ ] If Obsidian: Changelog/ subfolder exists
- [ ] If Obsidian + Kanban: Sprint Board.md exists

---

## Content Validation

- [ ] `agents.md` contains correct project name and description
- [ ] `agents.md` contains correct tech stack
- [ ] `agents.md` lists correct build commands
- [ ] `agents.md` references correct documentation paths
- [ ] `agents.md` version files table lists all detected version files
- [ ] `.agentstrap/config.json` matches user's confirmed answers
- [ ] Release procedure references correct version files and changelog location
- [ ] Audit procedure only includes selected audit domains
- [ ] If Claude Code: `.claude/settings.local.json` additionalDirectories includes Obsidian vault path

---

## Cross-Reference Validation

- [ ] All agent-specific files reference `agents.md` as source of truth
- [ ] All process files use correct documentation paths
- [ ] Changelog location is consistent across all files
- [ ] Version number is consistent across all files

---

## Smoke Tests

1. **Agent reads instructions:** Open project in selected AI tool, ask "What is this project?" — should respond with correct name and description
2. **Delta tracking:** Ask agent to "start a session" — should read DELTA_TRACKING and summarize
3. **Build commands:** Ask agent to "run the dev server" — should use correct command
4. **Release knowledge:** Ask "What are the steps to prepare a release?" — should reference procedure with correct version files
5. **Obsidian access:** (If applicable) Ask agent to "create a changelog entry" — should write to correct vault path
