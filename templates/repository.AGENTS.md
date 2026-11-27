# Repository guidance

<!-- Copy this file to the repository root as AGENTS.md. Replace the placeholders and remove sections that do not apply. Keep general working rules in the global AGENTS.md. -->

## Project

- Purpose: [What this repository builds or maintains.]
- Main components: [Directories and the responsibility of each.]
- Runtime and package manager: [Versions or files that define them.]

## Commands

- Install dependencies: `[command]`
- Run locally: `[command]`
- Lint and format: `[command]`
- Test: `[command]`
- Build: `[command]`

Run commands from the repository root unless a component says otherwise. Replace or remove commands that do not apply.

## Local contracts and conventions

- Public interfaces: [APIs, schemas, events, configuration keys, or files that consumers depend on.]
- Code conventions: [Only rules that differ from the toolchain or existing code.]
- Generated files: [Where they come from and how to regenerate them.]
- Migrations and deployment: [Order, compatibility requirements, and any commands that must be reviewed first.]

## OpenSpec

<!-- Keep this section when the repository uses OpenSpec. -->

- Configuration: `openspec/config.yaml`
- Current behavior: `openspec/specs/`
- Proposed changes: `openspec/changes/`
- Project-specific schema or workflow: [Name and location, if any.]

Follow the applicable global OpenSpec workflow. Read only the specs and change artifacts relevant to the task.

## Documentation and verification

- Read [document path] when [specific topic or component] is involved.
- Before reporting a change complete, run [relevant checks] for [affected components].
- If a check cannot run, report why and what was checked instead.
