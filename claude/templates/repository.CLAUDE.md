# Project guidance

Replace the example commands and paths with this repository's real conventions.

## Commands

- Use `pnpm`.
- Run targeted tests before the full suite.
- Full verification: `pnpm verify`.

## Architecture

- Business logic must remain independent of framework code.
- New external integrations must be implemented as adapters.

## Constraints

- Do not edit generated files.
- Do not change public API contracts unless explicitly requested.

## Contextual docs

Read these only when the task needs them, and only if they exist:

- Database changes: `docs/database.md`.
- Authentication changes: `docs/auth.md`.
