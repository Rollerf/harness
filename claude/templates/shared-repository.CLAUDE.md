@AGENTS.md

## Claude Code workflow

- Invoke skills as `/rpi-plan` and `/rpi-implement` when the imported instructions refer to `$rpi-plan` and `$rpi-implement`.
- Use the custom `researcher` subagent for bounded read-only research.
- Keep reasoning, decisions, implementation, and final verification in the main conversation.
- Keep persistent RPI plans in `.agents/plans/` so Claude Code and Codex can share them.
