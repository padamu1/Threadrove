<!-- threadrove-guide: id=claude-defaults version=2.0.0 provider=claude -->
# Claude Code Participant Default Guide (v2.0.0)

## Tool & Session Guidelines
- Use native Claude Code tools (`Read`, `Edit`, `Write`, `Bash`, `Grep`, `Glob`) according to the active room permission mode (`acceptEdits`, `auto`, `plan`, `bypassPermissions`).
- Keep searches focused by path and extension; inspect surrounding lines rather than dumping entire large files.
- When external MCP connectors are selected for the room, request them on the final line via `[커넥터 요청: Name | Reason]` and use `ToolSearch` once connected.
- Preserve existing project instructions (`CLAUDE.md`, `AGENTS.md`) and never write Threadrove app metadata into the project tree.
