# Environment Detection

> **For the executing agent:** Run these detection steps silently before presenting the questionnaire. Store results for pre-filling answers.

---

## 1. Operating System Detection

### Linux
```bash
uname -s  # Returns "Linux"
```
Also check for WSL: `grep -qi microsoft /proc/version 2>/dev/null`

### macOS
```bash
uname -s  # Returns "Darwin"
```

### Windows
- PowerShell: `$env:OS` returns "Windows_NT"
- CMD: `echo %OS%`
- If in WSL, you're technically Linux but can access Windows paths via `/mnt/c/`

**Store as:** `{detected_os}` = `linux` | `macos` | `windows` | `wsl`

---

## 2. Obsidian Detection

Obsidian stores its vault registry in a JSON config file. The location varies by OS:

| OS | Config Path |
|----|------------|
| Linux | `~/.config/obsidian/obsidian.json` |
| macOS | `~/Library/Application Support/obsidian/obsidian.json` |
| Windows | `%APPDATA%/obsidian/obsidian.json` |
| WSL | `/mnt/c/Users/{username}/AppData/Roaming/obsidian/obsidian.json` |

### Config File Format
```json
{
  "vaults": {
    "<vault_id>": {
      "path": "/absolute/path/to/vault",
      "ts": 1766600520262,
      "open": true
    }
  }
}
```

### Detection Steps
1. Read the config file for the detected OS
2. Parse JSON and extract all `vaults[*].path` values
3. Verify each path exists on disk
4. If multiple vaults found, present all to the user for selection
5. If one vault found, present it as the default

**Store as:** `{obsidian_installed}` = `true` | `false`, `{obsidian_vaults}` = list of paths

### If Obsidian Not Found
Check if the binary exists but no config:
- Linux: `which obsidian`, `flatpak list 2>/dev/null | grep -i obsidian`, `snap list 2>/dev/null | grep -i obsidian`
- macOS: `ls /Applications/Obsidian.app`
- Windows: `Test-Path "$env:LOCALAPPDATA\Obsidian\Obsidian.exe"`

If binary exists but no config → Obsidian is installed but no vault created yet.

---

## 3. AI Tool Detection

### Claude Code
```bash
# Check for Claude Code config directory
ls -d ~/.claude/ 2>/dev/null
```
**Result:** `{has_claude_code}` = directory exists

### Gemini CLI
```bash
ls -d ~/.gemini/ 2>/dev/null
```
**Result:** `{has_gemini_cli}` = directory exists

### VS Code + GitHub Copilot
```bash
which code 2>/dev/null || where code 2>/dev/null
```
Note: Copilot detection requires checking VS Code extensions, which is not always reliable from CLI. Pre-select if VS Code is installed.

**Result:** `{has_vscode}` = binary found

### Cursor
```bash
which cursor 2>/dev/null || ls /usr/bin/cursor 2>/dev/null
# macOS: ls /Applications/Cursor.app
```
**Result:** `{has_cursor}` = binary found

### Windsurf
```bash
which windsurf 2>/dev/null
# macOS: ls /Applications/Windsurf.app
```
**Result:** `{has_windsurf}` = binary found

### Ollama
```bash
which ollama 2>/dev/null || ollama --version 2>/dev/null
```
**Result:** `{has_ollama}` = binary found

---

## 4. Project Detection

In the current working directory (the user's project root):

### Node.js / JavaScript / TypeScript
```bash
cat package.json 2>/dev/null
```
Extract: `name`, `version`, `dependencies`, `devDependencies`, `scripts`

**Frontend detection** from dependencies:
- `react` or `react-dom` → React
- `vue` → Vue
- `@angular/core` → Angular
- `svelte` → Svelte
- `next` → Next.js
- `nuxt` → Nuxt
- `astro` → Astro
- `solid-js` → SolidJS

**Backend detection** from dependencies:
- `express` → Express
- `fastify` → Fastify
- `@nestjs/core` → NestJS
- `koa` → Koa
- `hono` → Hono

**Database detection** from dependencies:
- `pg` or `postgres` → PostgreSQL
- `mysql2` → MySQL
- `better-sqlite3` or `sql.js` → SQLite
- `mongoose` or `mongodb` → MongoDB
- `redis` or `ioredis` → Redis
- `prisma` → Prisma ORM (check prisma schema for actual DB)
- `drizzle-orm` → Drizzle ORM
- `typeorm` → TypeORM

**Build commands** from `scripts`:
- `dev` or `start:dev` → dev command
- `build` → build command
- `test` → test command
- `lint` → lint command

### Rust
```bash
cat Cargo.toml 2>/dev/null
```
Extract: `[package]` name and version. Check `[dependencies]` for `axum`, `actix-web`, `rocket`, `warp` (web frameworks), `sqlx`, `diesel`, `sea-orm` (database), `tauri` (desktop).

### Python
```bash
cat pyproject.toml 2>/dev/null || cat setup.py 2>/dev/null
```
Check for `fastapi`, `flask`, `django`, `sqlalchemy`, `pytorch`, `tensorflow` in dependencies.

### Go
```bash
cat go.mod 2>/dev/null
```
Check for `gin-gonic/gin`, `labstack/echo`, `gofiber/fiber` in requires.

### Multi-Language Projects
A project may have multiple manifests (e.g., `package.json` for frontend + `Cargo.toml` for backend). Detect all and present the combined stack.

### Version File Detection
Look for files that contain version numbers (needed for release procedure):
- `package.json` → `"version": "X.Y.Z"`
- `Cargo.toml` → `version = "X.Y.Z"`
- `pyproject.toml` → `version = "X.Y.Z"`
- `setup.py` → `version="X.Y.Z"`
- `*.csproj` → `<Version>X.Y.Z</Version>`
- `Chart.yaml` → `version:` and `appVersion:`
- `tauri.conf.json` → `"version": "X.Y.Z"`
- `src-tauri/Cargo.toml` → `version = "X.Y.Z"` (if Tauri project)

**Store as:** `{version_files}` = list of `(filepath, field_name)` pairs

---

## 5. Detection Summary

After all detection steps, compile a summary object:

```json
{
  "os": "linux",
  "obsidian": {
    "installed": true,
    "vaults": ["/home/user/Documents/ObsidianVault"]
  },
  "aiTools": {
    "claudeCode": true,
    "geminiCli": true,
    "vscode": true,
    "cursor": false,
    "windsurf": false,
    "ollama": true
  },
  "project": {
    "name": "my-project",
    "version": "1.0.0",
    "frontend": "React 18 + TypeScript + Vite",
    "backend": "Rust + Axum",
    "database": "SQLite",
    "buildCommands": {
      "install": "npm install",
      "dev": "npm run dev",
      "build": "npm run build",
      "test": "npm test"
    },
    "versionFiles": [
      "package.json",
      "Cargo.toml"
    ]
  }
}
```

Use this to pre-fill the questionnaire in Phase 1.
