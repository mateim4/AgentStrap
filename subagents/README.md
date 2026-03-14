# Subagent System

## What Are Subagents?

Subagents are specialized AI agent definitions, each with a focused persona, scope, and checklist. They are the atomic units of the AgentStrap audit and process framework.

Each subagent file defines:
- **Trigger** -- the phrase or condition that activates the agent
- **Persona** -- the expert role the agent adopts (shapes reasoning and priorities)
- **Scope** -- the files, directories, or domains the agent examines
- **Instructions** -- detailed behavioral rules
- **Checklist** -- specific items to review or execute
- **Output Format** -- the expected structure of the agent's report

## How Subagents Are Invoked

Subagents are referenced by orchestration documents (process files in `../processes/`). There are two invocation patterns:

1. **Parallel launch** -- Platforms that support a Task/subagent tool (e.g., Claude Code) can launch multiple subagents simultaneously. The orchestration document lists which agents to launch together.

2. **Sequential execution** -- On platforms without parallel execution, the orchestrator runs each subagent one at a time, collecting results between runs.

In both cases, the orchestrator injects the subagent's instructions into the agent prompt and collects the structured output.

## Relationship to agents.md

The project's `agents.md` file is the universal entry point. It contains trigger phrases (e.g., "run full audit", "prepare release") that reference process files, which in turn reference subagent definitions. The chain is:

```
agents.md (trigger phrases)
  -> processes/*.md (orchestration)
    -> subagents/*.md (specialized agent definitions)
```

## File Index

| File | Persona | Trigger |
|------|---------|---------|
| `release-agent.md` | Release Engineer | "prepare release" / "release vX.Y.Z" |
| `audit-code-quality.md` | Senior Software Engineer | Launched by audit orchestrator |
| `audit-security.md` | Application Security Engineer | Launched by audit/security orchestrator |
| `audit-ux-accessibility.md` | Senior UX/Accessibility Engineer | Launched by audit orchestrator |
| `audit-performance.md` | Performance Engineer | Launched by audit orchestrator |
| `audit-architecture.md` | Software Architect | Launched by audit orchestrator |
| `audit-documentation.md` | Technical Writer / DevOps Engineer | Launched by audit orchestrator |
| `audit-testing.md` | QA Engineer / Test Specialist | Launched by audit orchestrator |
| `audit-adversarial.md` | Offensive Security Tester / Red Team | Launched by security audit orchestrator |
| `audit-consolidation.md` | Audit Program Manager | After all audit agents complete |
| `documentation-agent.md` | Documentation Specialist | Referenced by other agents |
| `session-agent.md` | Session Continuity Manager | "start session" / "end session" |

## Customization

All subagent files use `{placeholders}` where project-specific data is needed. When AgentStrap generates a project workspace, these placeholders are replaced with actual values from the project configuration.
