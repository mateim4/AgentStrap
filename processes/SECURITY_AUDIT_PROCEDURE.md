# Security Audit Procedure

> **Trigger:** User says "run a full security audit" or "run a security audit"

This document orchestrates a focused security audit using specialized security subagent definitions. It extends the general audit procedure with deployment context awareness, STRIDE threat categorization, and deployment-specific severity adjustments.

---

## Deployment Context (REQUIRED)

Before launching any agents, determine the deployment context:

- **"Run a full security audit (air-gapped)"** -- Air-gapped threat model
- **"Run a full security audit (internet-facing)"** -- Internet-facing threat model

**If the deployment context is not specified or ambiguous, ASK the user before proceeding.** Do not assume.

---

## Deployment Context Preamble

Inject this preamble into EVERY agent prompt, replacing `[CONTEXT]` with the appropriate value:

```
DEPLOYMENT CONTEXT: [AIR-GAPPED | INTERNET-FACING]

Reference materials (if available):
- Previous audit report: {previous_audit_path}
- Threat model: {threat_model_path}
- Security guide: {security_guide_path}

When classifying severity:

- AIR-GAPPED: Apply threat model adjustments for air-gapped deployment.
  External attackers are eliminated. Network eavesdropping requires physical tap.
  Compensating controls (physical access restrictions, isolated network) may
  reduce severity. Annotate each finding with a deployment context badge:
    - APPLIES  -- Finding applies at full severity in this deployment context
    - REDUCED  -- Finding severity is reduced due to compensating controls
    - N/A      -- Finding does not apply in this deployment context

- INTERNET-FACING: All findings apply at full severity. No compensating controls
  from network position. All STRIDE threats apply at their maximum rating.
  All findings receive the badge: APPLIES
```

---

## Execution Model

### Parallel Execution (Preferred)

Launch all security audit agents simultaneously using the Task tool (if available). All agents should be launched in a single message for maximum parallelism.

### Sequential Execution (Fallback)

Run each agent one at a time. Collect output between runs. Run the consolidation agent last.

---

## Security Audit Agents

### Phase 1: Specialist Security Audits (Run in Parallel)

| # | Agent | Definition File | Persona |
|---|-------|----------------|---------|
| 1 | Application Security | `subagents/audit-security.md` | Application Security Engineer |
| 2 | Adversarial / Red Team | `subagents/audit-adversarial.md` | Offensive Security Tester |

Additionally, the following general audit agents have security-relevant findings. Include them if a comprehensive security picture is needed:

| # | Agent | Definition File | Security Relevance |
|---|-------|----------------|-------------------|
| 3 | Code Quality | `subagents/audit-code-quality.md` | Error handling, type safety, dead code |
| 4 | Architecture | `subagents/audit-architecture.md` | Dependency management, API consistency |
| 5 | Performance | `subagents/audit-performance.md` | Resource exhaustion, DoS vectors |
| 6 | Testing | `subagents/audit-testing.md` | Security test coverage gaps |

### Phase 2: Consolidation (Run After Phase 1 Completes)

| # | Agent | Definition File | Persona |
|---|-------|----------------|---------|
| 7 | Consolidation | `subagents/audit-consolidation.md` | Audit Program Manager |

---

## Agent Prompt Template (Security)

When launching each security agent, construct the prompt as follows:

```
You are conducting a SECURITY audit of the {project_name} project.

DEPLOYMENT CONTEXT: {AIR-GAPPED | INTERNET-FACING}

Tech Stack: {tech_stack}
Source Directories: {source_directories}
Date: {current_date}

Reference materials:
- Previous audit report: {previous_audit_path} (read this to identify regressions)
- Threat model: {threat_model_path}
- Security guide for this deployment context: {security_guide_path}

{Full contents of the agent's subagent definition file}

Begin the security audit now. Read all files within your scope and produce your findings report. Annotate every finding with the deployment context badge.
```

---

## Badge System

Every security finding MUST be annotated with a deployment context badge:

| Badge | Meaning | When to Use |
|-------|---------|-------------|
| **APPLIES** | Finding applies at full severity | Internet-facing: always. Air-gapped: when compensating controls do not mitigate |
| **REDUCED** | Severity is reduced by compensating controls | Air-gapped only: when physical/network isolation partially mitigates the finding |
| **N/A** | Finding does not apply in this context | Air-gapped only: when the threat is entirely eliminated by the deployment model |

### Badge Decision Guide (Air-Gapped)

| Finding Type | Typical Badge | Rationale |
|-------------|---------------|-----------|
| Authentication bypass | APPLIES | Insider threat remains |
| SQL injection | APPLIES | Insider threat remains |
| XSS | REDUCED | No external attacker, but insider can exploit |
| SSRF to cloud metadata | N/A | No cloud metadata service in air-gapped |
| CORS misconfiguration | REDUCED | No cross-origin requests from external domains |
| Missing HTTPS | REDUCED | Physical network tap required for eavesdropping |
| Weak password policy | APPLIES | Insider threat, compliance requirements |
| Missing rate limiting | REDUCED | Reduced attack surface, but insider DoS possible |
| Secrets in git history | APPLIES | Anyone with repo access can extract |

---

## Finding Format (Security-Specific)

```markdown
### S-XX: {Title}
**Severity:** CRITICAL | HIGH | MEDIUM | LOW
**Deployment Context:** APPLIES | REDUCED | N/A
**STRIDE Category:** Spoofing | Tampering | Repudiation | Info Disclosure | DoS | Elevation of Privilege
**File:** `path/to/file.ext:line`
**Attack Scenario:** {how an attacker exploits this}
**What happens:** {current vulnerable behavior}
**What should happen:** {secure behavior and fix description}
**Regulatory Reference:** {DORA Art. X / NIS2 Art. Y / OWASP ASVS X.Y.Z, if applicable}
```

---

## Consolidation (Security-Specific)

The consolidation agent, when processing a security audit, performs additional steps:

1. **Compare against previous audit** -- If a previous audit report exists at `{previous_audit_path}`, compare findings to identify:
   - **Regressions** -- Issues that were fixed but have reappeared
   - **Improvements** -- Issues that have been resolved since the last audit
   - **New findings** -- Issues not present in the previous audit

2. **STRIDE categorization** -- Group findings by STRIDE category for threat model alignment

3. **Compute domain scores** -- Score each audit domain as PASS / PARTIAL / FAIL

4. **Generate executive summary** -- Overall security posture assessment with a single PASS / PARTIAL / FAIL rating

---

## Post-Audit Actions

1. Review all CRITICAL findings with the user immediately
2. If an Obsidian vault is configured, write the audit report to `{security_audit_output_path}`
3. Update the project's security documentation with latest audit results
4. Create issues/tasks for remediation items
5. Schedule follow-up audit after critical fixes are implemented
6. Update DELTA_TRACKING.md with audit results

---

## Customization Points

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{project_name}` | Name of the project | "MyApp" |
| `{tech_stack}` | Technologies in use | "React + Rust + SQLite" |
| `{source_directories}` | Directories to scan | `src/`, `crates/`, `deploy/` |
| `{current_date}` | Date of the audit | "2026-03-14" |
| `{previous_audit_path}` | Path to the last security audit report | `docs/security/audits/2026-01-15.md` |
| `{threat_model_path}` | Path to the STRIDE threat model | `docs/security/threat-model.md` |
| `{security_guide_path}` | Path to the deployment-specific security guide | `docs/security/air-gapped-guide.md` |
| `{security_audit_output_path}` | Where to write the audit report | `docs/security/audits/` |
