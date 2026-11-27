---
name: git-conventional-commit
description: Create a git commit following the team's Conventional Commit conventions. Use when the user asks to commit changes or create a commit.
metadata:
  author: Chema <rollerfdeveloper@gmail.com>
  version: "1.0"
  license: MIT
---

## Authorization

Use this skill only when the user explicitly asks to create a commit, including
an explicit `/git-conventional-commit` invocation. Loading this skill alone is
not authorization to commit. Never push or amend unless separately requested.

## Context

If the user does not specify the commit message, gather context about the current Git changes to determine it: `git status`, `git diff HEAD`, the untracked files, the current branch and the recent commits.

## Your task

Create a single Git commit containing only the requested changes.
Use a message from `$ARGUMENTS` when supplied; otherwise infer it from the diff.
Inspect the staged diff before committing and preserve unrelated user changes. Follow the conventions in [`resources/commit-messages.md`](resources/commit-messages.md) to determine the commit message if it has not been already specified.

## Co-authors

Always add a co-author trailer to the commit message with the following format:

```text
Co-Authored-By: {tool} - {model.name} {model.version} ({model.reasoning_effort}) <{tooling_email}>
```

- `tool`: The AI coding tool used (e.g. `Claude Code`, `Cursor`, `Copilot`, `Codex`)
- `model.name`: The name of the model used to make the change (e.g. `Claude Opus`, `Cursor Composer`, `OpenAI GPT`)
- `model.version`: The version of the model used to make the change (e.g. `4.6`, `1.5`, `5.4`)
- `model.reasoning_effort`: The reasoning effort of the model used to make the change (e.g. `low`, `medium`, `high`)
- `tooling_email`:
  - Claude Code: `noreply@anthropic.com`
  - Cursor: `cursoragent@cursor.com`
  - Copilot: `copilot@github.com`
  - Codex: `codex@openai.com`

Use the actual model and effort reported by the current session. Do not infer
an exact version from an alias. If unavailable, label that value `unknown`.
Do not add a second automatic Claude trailer alongside this custom trailer.
