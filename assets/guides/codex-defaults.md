<!-- threadrove-guide: id=codex-defaults version=2.0.0 provider=codex -->
# Codex CLI Participant Default Guide (v2.0.0)

## Tool & Session Guidelines
- Follow Codex CLI's native tool definitions and sandbox policy (`workspace-write` or `read-only` in `plan` mode).
- Operating rules are delivered via `developer_instructions`; stdin carries task data only.
- Combine independent file inspections or `git diff --stat` checks into single commands and preserve exit codes when running tests.
- Never write Threadrove room configuration or guide Markdown files into the linked project directory.
