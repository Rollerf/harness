---
name: rpi-plan
description: Research and create an approved, persistent phased implementation plan for a non-trivial code change.
---

# RPI Plan

Create an implementation-ready plan from repository evidence.

This workflow is inspired by CodelyTV/agent-harness:
- delegate repository exploration;
- make affected contracts explicit;
- use vertical implementation slices;
- persist the approved plan;
- create review points between phases.

## Input

Use the requested change in `$ARGUMENTS` or the current conversation.
Keep planning and synthesis in the main conversation; delegate only bounded research.

## 1. Research

If adequate Research has not already been completed in the current task,
delegate it before planning.

Use the custom `researcher` subagent defined in `.claude/agents/` or `~/.claude/agents/`:
- 1 researcher for a localized task;
- up to 2 parallel researchers for independent areas.

Give every researcher a narrow assignment. Ask for paths, symbols, contracts,
conventions, tests, risks, and unknowns.

Synthesize the results. Read specific files yourself only when you must verify
a contract, convention, or unresolved detail.

Do not modify application code while researching or planning.

## 2. Identify public contracts

List only contracts that are relevant to the requested change.

Examples:
- application service methods or externally visible APIs;
- HTTP endpoints and request/response shapes;
- domain events and their fields;
- database schemas;
- public interfaces or exported types;
- CLI arguments or output;
- user-visible copy where behavior depends on it;
- test suites and behavior-defining test cases.

Do not invent contract changes when none are needed.

## 3. Create reviewable phases

Propose the smallest useful set of phases.

Each phase must be a vertical slice:
- it should deliver coherent behavior end-to-end;
- it should be independently reviewable;
- the project should remain in a valid state after the phase;
- tests/verification relevant to the phase should pass;
- prefer early feedback over preparatory-only phases.

Avoid phases such as:
- "create controller";
- "create service";
- "add database layer";

when those pieces only make sense together.

Prefer a phase such as:
- "support the happy-path use case end-to-end, including API, domain behavior,
  persistence changes, and tests."

Every phase must end with:
1. Run the project's relevant verification (tests, typecheck, lint, build, etc.).
2. STOP and present the phase changes for user review. Do not proceed to the
   next phase without explicit user instruction.

## 4. Present before persisting

Before writing the plan file, show the user:
- affected public contracts;
- proposed phases;
- important assumptions or unresolved choices.

Ask for approval of the proposed contracts and phase split.

Do not save the plan and do not implement code before approval.

## 5. Persist the approved plan

After approval, create:

`.agents/plans/{YYYY_MM_DD}-{semantic-name}/{YYYY_MM_DD}-{semantic-name}-plan.md`

Use this structure:

```md
---
name: "<semantic-name>"
description: "<short description>"
created_at: "<RFC3339 timestamp>"
status: "approved"
---

# Goal

1-3 concise sentences.

# Context

- Relevant files and symbols.
- Relevant CLAUDE.md and shared AGENTS.md instructions.
- Relevant project documentation and conventions.
- Important current behavior discovered during Research.

# Public contracts

List only contracts that will be created, changed, or removed.

# Phases

## Phase 1 - <vertical slice>

<Short description of the behavior delivered by this phase.>

- [ ] <implementation task>
- [ ] <test or behavior verification task>
- [ ] Run relevant project verification and fix failures caused by this phase.
- [ ] STOP. Present changes for user review. Do not continue without explicit approval.

## Phase 2 - <vertical slice>

...

# Next step

Implement Phase 1.
```

Keep the plan concrete enough that the implementation phase does not need to
make new product or architecture decisions.

After saving the file, report its path and stop unless the user has explicitly
asked to begin Phase 1.
