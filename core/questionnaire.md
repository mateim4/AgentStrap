# AgentStrap Questionnaire

> **For the executing agent:** Present these questions to the user in a clear, structured format. Pre-fill answers from environment detection (Phase 0) where possible. The user confirms or corrects — most answers should require only a "yes" or minor edit.

---

## Category 1: Project Identity

```
PROJECT IDENTITY
---------------------------------------------------

Q1. What is the project name?
    [Auto-detected from package.json "name", Cargo.toml [package] name, or folder name]
    Default: {detected_name}

Q2. Briefly describe what this project does (1-2 sentences):

Q3. What is the current version?
    [Auto-detected from package.json "version", Cargo.toml version, pyproject.toml version]
    Default: {detected_version} (or "0.1.0" if not detected)
```

---

## Category 2: Tech Stack

```
TECH STACK
---------------------------------------------------

Q4. I detected the following tech stack — is this correct?

    Frontend: {detected_frontend or "None detected"}
    Backend:  {detected_backend or "None detected"}
    Database: {detected_database or "None detected"}

    [Respond with corrections or "Correct"]

Q5. Any additional technologies not auto-detected?
    Examples: Docker, Redis, AWS, Terraform, GraphQL, gRPC
    [Respond with additions or "None"]
```

**Auto-detection rules for Q4:**
- Frontend: Check `package.json` dependencies for `react`, `vue`, `@angular/core`, `svelte`, `next`, `nuxt`, `astro`
- Backend: Check for `express`, `fastapi`, `flask`, `django` in deps; `Cargo.toml` with `axum`/`actix`/`rocket`; `go.mod` with `gin`/`echo`/`fiber`; `.csproj` with `Microsoft.AspNetCore`
- Database: Check for `pg`, `mysql2`, `better-sqlite3`, `mongoose`, `prisma`, `sqlx`, `diesel`, `sqlalchemy`, `typeorm`, `drizzle` in deps; presence of `docker-compose.yml` with postgres/mysql/redis services

---

## Category 3: AI Tools

```
AI CODING AGENTS
---------------------------------------------------

Q6. Which AI coding agents will you use with this project?
    [Pre-selected based on detection. Check all that apply.]

    [x] Claude Code        {detected: ~/.claude/ exists}
    [x] Gemini CLI         {detected: ~/.gemini/ exists}
    [ ] GitHub Copilot     {detected: code binary in PATH}
    [ ] Cursor             {detected: cursor binary}
    [ ] Windsurf           {detected: windsurf binary}
    [ ] Ollama / Msty      {detected: ollama binary}

    [Add or remove as needed]
```

---

## Category 4: Documentation

```
DOCUMENTATION
---------------------------------------------------

Q7. Where should project documentation live?

    {If Obsidian detected:}
    I found an Obsidian vault at: {vault_path}

    a) Obsidian vault (recommended) — rich notes with templates, cross-linking, kanban
    b) In-project docs/ folder — simple markdown, version-controlled with code
    c) Both — Obsidian for strategic docs, repo docs/ for implementation reference

    {If Obsidian NOT detected:}
    Obsidian was not detected on this system.

    a) In-project docs/ folder (recommended)
    b) I have Obsidian elsewhere — let me provide the vault path
    c) Help me install Obsidian

Q8. {Only if Obsidian selected}
    Confirm the project folder path in your vault:
    Default: {vault_path}/Projects/{project_name}/

    Optional: Add an emoji prefix? (e.g., "Projects/🚀 {project_name}/")

Q9. Where should changelogs live?

    a) Obsidian vault — per-version files (V.1.0.md, V.1.1.md, ...) {only if Obsidian selected}
    b) CHANGELOG.md in project root
    c) docs/changelog/ folder in project
```

---

## Category 5: Process Configuration

```
PROCESS CONFIGURATION
---------------------------------------------------

Q10. Does this project have a frontend that needs UI/UX acceptance criteria?

     a) Yes — full checklist (WCAG 2.2 AA, Core Web Vitals, responsive, states)
     b) Minimal — basic accessibility only
     c) No — backend/CLI/library only

Q11. Which audit domains are relevant for this project?
     [Check all that apply]

     [x] Code Quality      — type safety, dead code, duplication, complexity
     [ ] Security           — auth, injection, CORS, secrets, cryptography
     [ ] Architecture       — separation of concerns, dependencies, API design
     [ ] Performance        — queries, caching, bundle size, memory leaks
     [ ] Documentation      — README, changelog, inline docs, API docs
     [ ] Testing            — coverage gaps, edge cases, test quality
     [ ] UX / Accessibility — ARIA, keyboard nav, contrast, responsive
     [ ] DevOps / CI-CD     — build config, secrets, logging, deployment
     [ ] Adversarial / Red Team — attack surface, privilege escalation, abuse scenarios

Q12. What is the deployment context for security audits?
     {Only ask if Security selected in Q11}

     a) Air-gapped — isolated network, physical access controls
     b) Internet-facing — publicly accessible
     c) Both — need to consider both scenarios
     d) Not applicable yet — will decide later

Q13. Any critical notes or warnings for AI agents working on this project?
     Examples:
     - "Don't modify the legacy/ folder"
     - "API keys live in .env.local — never commit"
     - "The parser module is fragile — always run tests after changes"
     - "We use tabs, not spaces"
     [Free text, or "None"]
```

---

## Category 6: Build Commands

```
BUILD COMMANDS
---------------------------------------------------

Q14. I detected these build commands — correct or adjust:

     Install:  {detected from package.json scripts, Makefile, Cargo.toml}
     Dev:      {detected}
     Build:    {detected}
     Test:     {detected}
     Lint:     {detected or "Not configured"}

     [Respond with corrections or "Correct"]
```

**Auto-detection rules for Q14:**
- Node.js: Read `package.json` scripts → `install` = `npm install`, `dev` = scripts.dev, `build` = scripts.build, `test` = scripts.test, `lint` = scripts.lint
- Rust: `install` = N/A, `dev` = `cargo run`, `build` = `cargo build --release`, `test` = `cargo test`, `lint` = `cargo clippy`
- Python: `install` = `pip install -r requirements.txt` or `pip install -e .`, `dev` = from pyproject.toml scripts, `test` = `pytest`, `lint` = `ruff check .` or `flake8`
- Go: `install` = `go mod download`, `build` = `go build ./...`, `test` = `go test ./...`, `lint` = `golangci-lint run`

---

## Confirmation

After all questions are answered, present a summary table:

```
BOOTSTRAP SUMMARY
===================================================
Project:        {name} v{version}
Description:    {description}
Tech Stack:     {frontend} + {backend} + {database}
AI Agents:      {selected agents}
Documentation:  {Obsidian at path / In-project docs / Both}
Changelog:      {location}
Frontend UI/UX: {Yes/Minimal/No}
Audit Domains:  {selected domains}
Deploy Context: {air-gapped/internet-facing/both/N-A}
Critical Notes: {notes or "None"}
===================================================

Proceed with workspace generation? (yes/no)
```
