---
name: rpi-implement
description: Implement exactly one phase from an approved RPI plan, verify it, update the plan, and stop for review.
---

# RPI Implement

Implement one phase of an approved plan.

## Input

Use the plan path in `$ARGUMENTS`, provided by the user, or in the current conversation.
Keep implementation and final verification in the main conversation.

The plan must be under `.agents/plans/` and must have `status: "approved"`.

If no approved plan is available, do not invent one. Return:

`PLAN_REQUIRED`

## 1. Determine the current phase

The current phase is the first phase containing at least one unchecked
`- [ ]` item.

If every phase is complete, report `PLAN_COMPLETE` and do not modify code.

## 2. Re-read only the context you need

Before editing:
- read the current phase;
- read the plan Context and Public contracts sections;
- read repository-local CLAUDE.md and applicable shared AGENTS.md files that apply;
- read only the specific project documentation needed for the phase.

Do not repeat broad Research unless the plan evidence is stale, contradictory,
or insufficient.

## 3. Implement one phase only

Implement all reasonable tasks in the current phase, but no work from later
phases.

Rules:
- keep scope within the phase;
- follow existing architecture and conventions;
- keep unrelated files untouched;
- preserve public contracts unless the plan explicitly changes them;
- add or update tests when required by the plan;
- do not perform opportunistic refactors unrelated to the phase.

If you discover that the phase requires a new product, architectural, or
behavioral decision that the plan did not resolve, STOP and return:

`PLAN_GAP`

Explain:
- the missing decision;
- what evidence exposed it;
- which part of the plan needs revision.

Do not silently choose a direction.

## 4. Verify

Run the relevant verification requested by the plan and the repository:
- targeted tests;
- typechecking;
- lint;
- build;
- other repository-specific checks.

Fix failures caused by the current phase when feasible.

Do not claim a command passed if it was not run successfully.

## 5. Update the plan

After the implementation and verification:
- check completed tasks in the current phase;
- leave incomplete tasks unchecked;
- change `# Next step` to the next incomplete phase;
- if all phases are complete, set the next step to `Plan complete`.

Do not rewrite the original Goal, Context, or Public contracts merely to make
the implementation look compliant.

## 6. Stop for review

After exactly one phase, STOP.

Return:

`PHASE_COMPLETE`

Then report:
- phase implemented;
- files changed;
- validation commands and results;
- any deviations or remaining concerns;
- the plan path;
- the next phase, if one remains.

Never implement the next phase automatically.

Never commit or push automatically.
