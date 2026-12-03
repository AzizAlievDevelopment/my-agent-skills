---
name: git-branch
description: Rules for naming and creating git branches. Use whenever creating or renaming a git branch.
---

# Git Branch

## Steps
1. Check `git status`. If there are uncommitted changes unrelated to the new task, ask what to do with them.
2. Update the base branch (usually `main`): `git switch main`, then `git pull`.
3. Create the branch: `git switch -c <name>`.

## Name format

```
<type>/<short-description>
<type>/<task-number>-<short-description>
```

Use the task number only if the task has one.

## Rules
- English, lowercase, kebab-case.
- Description: 2–5 words.
- No spaces, Cyrillic or special characters other than `/` and `-`.
- Never mention AI, LLMs or tools in the name (no `claude/…`, `ai-…` prefixes).
- One branch = one task.
- Never commit directly to `main`.

## Types
- `feature` — new functionality
- `fix` — bug fix
- `refactor` — restructuring without behavior change
- `docs` — documentation
- `test` — tests
- `chore` — build, dependencies, configs

## Examples
- `feature/export-report-csv`
- `feature/123-export-report-csv`
- `fix/empty-orders-crash`
- `chore/update-dependencies`
