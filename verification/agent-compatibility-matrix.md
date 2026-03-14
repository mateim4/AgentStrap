# Agent Compatibility Matrix

> Which features work with which AI coding agents.

| Feature | Claude Code | Gemini CLI | Copilot | Cursor | Windsurf | Ollama/Msty |
|---------|:-----------:|:----------:|:-------:|:------:|:--------:|:-----------:|
| Auto-reads instruction file | Yes | Yes | Yes | Yes | Yes | No (paste) |
| Can execute shell commands | Yes | Yes | No | Yes | Yes | No |
| Can create/edit files | Yes | Yes | No | Yes | Yes | No |
| Parallel subagent tasks | Yes (Task tool) | No | No | No | No | No |
| Obsidian vault access | Yes (additionalDirs) | Yes (if path given) | No | Yes (if opened) | Yes (if opened) | No |
| Delta tracking (auto) | Full | Full | Manual | Full | Full | Manual |
| Release procedure | Full auto | Full auto | Manual guidance | Full auto | Full auto | Manual guidance |
| Audit procedure | Parallel | Sequential | Manual | Sequential | Sequential | Manual |
| Security audit | Full (deployment ctx) | Full (sequential) | Manual | Full (sequential) | Full (sequential) | Manual |

## Notes

### Claude Code
Most capable agent. Can run parallel audit agents via the Task tool, access Obsidian vault through `additionalDirectories` in `settings.local.json`, and execute the full release procedure end-to-end.

### Gemini CLI
Full file creation and command execution. Cannot parallelize audit agents. Accesses Obsidian if path is provided in GEMINI.md.

### GitHub Copilot
Operates within the VS Code editor. Cannot create files or run commands directly. Agent instructions are auto-loaded but actions require the user to execute. Best for code suggestions and in-editor guidance.

### Cursor / Windsurf
Full file creation and command execution. Cannot parallelize. Rules files are auto-loaded. Similar capability level to Gemini CLI.

### Ollama / Msty
Local inference agents. No file creation or command execution. The `system-prompt.md` file must be manually pasted into the system prompt field. Best for consultation and code review — the user must manually implement suggestions.
