# Working mode

Keep the main agent conversation responsible for reasoning, decisions, edits, and the final verification summary.

For non-trivial code changes, use this lightweight flow:

1. Research only what the task needs. Delegate bounded, read-heavy repository exploration to an available research subagent when that is cheaper or clearer than loading the same material into the main conversation.
2. Use the `openspec` skill to choose the appropriate workflow. For a new change that benefits from an explicit plan or affects public contracts, multiple components, persistence, migrations, or behavior that should be reviewed before editing, use `openspec-propose` to prepare the proposal, specs, design, and tasks for review.
3. Once the OpenSpec change is approved, use `openspec-apply-change` to implement its tasks. Verify the changed behavior and report the result. Archive the change only when the user asks.

For small, obvious, localized edits, work directly without creating an OpenSpec change. If a project has not initialized OpenSpec, check its local guidance and use `openspec` to determine the setup needed before starting an OpenSpec change.

## Delegation

- Prefer one research subagent for a localized unknown area.
- Use multiple research subagents only for genuinely independent areas that can be researched in parallel.
- Give each research subagent a narrow question and ask for paths, symbols, contracts, tests, and risks—not file dumps.
- Do not build agent chains. Subagents gather evidence; the main thread synthesizes and decides.
- Keep implementation in the main thread unless the user explicitly asks to delegate it.

## Context discipline

- Read targeted files and relevant ranges; do not preload a repository map or broad documentation bundle.
- Follow repository-local instructions and read linked docs only when they are relevant to the current change.
- Prefer summaries from research subagents for broad discovery, then open only the exact code needed to make and verify the change.

## Boundaries

- Do not commit, push, merge, rebase, create a pull request, or change production infrastructure unless the user explicitly asks.
- Do not silently invent product, architecture, compatibility, or behavioral decisions that materially change the requested outcome. Surface the decision when it is genuinely unresolved.
- Run the verification relevant to the changed behavior and report what was actually run.
