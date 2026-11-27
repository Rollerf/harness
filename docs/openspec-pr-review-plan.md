# OpenSpec schema and PR review skill

Status: approved by the user on 2026-11-27.

## Goal

Provide a lean OpenSpec workflow that produces reviewable, phased changes and a reusable skill that evaluates PRs with evidence appropriate to frontend and backend work.

## Context

- This repository contains agent configuration and guidance, not an OpenSpec application project.
- OpenSpec 1.8.0 is installed locally.
- Codely's `codely-spec-plan` supplies the two-artifact starting point: behavior specs and a phased plan.
- `.agents/` is read-only in this workspace, so this approved plan is stored in `docs/`.

## Public contracts

- Schema `reviewable-change`: `specs/**/*.md` followed by `plan.md`; apply tracks phase tasks in `plan.md`.
- Skill `review-pr`: a Markdown review grounded in a PR or local diff, with relevant verification and visual or backend evidence. It does not publish or modify a PR.

## Phases

### Phase 1: Generate and exercise a reviewable OpenSpec change

- [x] Create a project-local custom schema with spec and plan templates.
- [x] Document installation and run an isolated OpenSpec smoke test.
- [x] Verify schema resolution, artifact instructions and change validation.

### Phase 2: Evaluate changes with appropriate evidence

- [x] Create a reusable PR review skill for frontend and backend changes.
- [x] Document installation and invocation in Codex, Claude and Copilot.
- [x] Validate skill metadata and inspect the complete workflow for unsupported claims.

## Next step

Plan complete.
