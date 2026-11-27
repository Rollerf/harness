# Working mode

Keep the main Claude Code conversation responsible for reasoning, decisions, edits, and the final verification summary.

For non-trivial code changes, use this lightweight flow:

1. Research only what the task needs. Delegate bounded, read-heavy repository exploration to `researcher` subagents when that is cheaper or clearer than loading the same material into the main thread.
2. Use `/rpi-plan` when the change benefits from an explicit implementation plan or affects public contracts, multiple components, persistence, migrations, or behavior that should be reviewed before editing.
3. Use `/rpi-implement` to implement an approved persistent plan.

For small, obvious, localized edits, work directly without RPI.

## Delegation

- Prefer one `researcher` for a localized unknown area.
- Use up to two researchers only for genuinely independent areas that can be researched in parallel.
- Give each researcher a narrow question and ask for paths, symbols, contracts, tests, and risks—not file dumps.
- Do not build agent chains. Subagents gather evidence; the main thread synthesizes and decides.
- Keep implementation in the main thread unless the user explicitly asks to delegate it.

## Context discipline

- Read targeted files and relevant ranges; do not preload a repository map or broad documentation bundle.
- Follow repository-local `CLAUDE.md` and applicable shared `AGENTS.md` instructions and read linked docs only when they are relevant to the current change.
- Prefer summaries from researchers for broad discovery, then open only the exact code needed to make and verify the change.

## Boundaries

- Do not commit, push, merge, rebase, create a pull request, or change production infrastructure unless the user explicitly asks.
- Do not silently invent product, architecture, compatibility, or behavioral decisions that materially change the requested outcome. Surface the decision when it is genuinely unresolved.
- Run the verification relevant to the changed behavior and report what was actually run.

## Shared Codex projects

- Keep persistent RPI plans under `.agents/plans/` so both tools can resume them.
- In shared `AGENTS.md` files, interpret `$rpi-plan` and `$rpi-implement` as the Claude Code commands `/rpi-plan` and `/rpi-implement`.
- Use the custom `researcher` for delegated research; the main conversation owns implementation.
