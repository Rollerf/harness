---
name: review-pr
description: Evaluate a pull request or local branch and produce a concise, evidence-backed review with desktop/mobile screenshots for visual changes and diagrams for changed backend flows or architecture.
---

# Review a change

Use the PR's base and head, or an explicit local diff. Read repository guidance and the changed code. Check the affected public behavior and run relevant verification when practical. Report commands and results exactly; distinguish observed facts, inferences, and checks that could not run.

Produce a review in Markdown with: scope, findings ordered by severity with file/line references, verification, evidence, and remaining risks. If no findings are supported, say so. Do not manufacture issues to fill the format.

## Evidence

- For changed visual UI, capture the affected feature at desktop (about 1440 px) and mobile (about 390 px). Use the same route, state and data for base and head when comparing them. Include meaningful states only. Inspect each image before using it. If the app cannot run, record the blocker and avoid claiming a visual check.
- For backend behavior, show a short request/response, command/output, or test result that proves the changed behavior. Remove secrets and personal data.
- Add a small Mermaid `flowchart`, `sequenceDiagram`, or `classDiagram` only when the change affects that relationship. Derive names and edges from code. For changed architecture, show before and after, labeling inferred edges. A behavior diagram can stand alone when it communicates the change better.
- Keep generated media in a temporary directory until the user chooses where to store or publish it. Markdown can reference local artifacts for a local review. Do not insert unusable local paths into a remote PR description.

Review and evidence creation are read-only with respect to the remote PR. Updating a PR, uploading images, commenting, committing, or pushing requires explicit user authorization.
