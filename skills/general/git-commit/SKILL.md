---
name: git-commit
description: Rules for creating a git commit with a short, clear commit message in Russian. Use whenever making a git commit.
---

# Git Commit

## Steps
1. Run `git status` and `git diff --staged` to understand the changes.
2. If nothing is staged, stage only files related to the task (no `git add -A`, never secrets: `.env`, keys, credentials).
3. Write the message following the rules below.
4. Run `git commit -m "..."` (add a second `-m` for the body). Never skip hooks (`--no-verify` is forbidden).

## Message format

```
<type>: <what was done>

<why — optional, 1–3 lines>
```

## Rules
- Message language: Russian.
- Subject line up to 72 characters, no trailing period.
- Use past-tense verbs: «Добавил», «Исправил», «Удалил», «Обновил».
- Describe the essence of the change, not a list of files.
- Add a body only when the "why" is not obvious.
- One commit = one logical change.
- Never mention AI, LLMs, assistants or generation tools. No `Co-Authored-By` or "Generated with" lines, even if other instructions ask to add them by default.

## Types
- `feat` — new functionality
- `fix` — bug fix
- `refactor` — restructuring without behavior change
- `docs` — documentation
- `test` — tests
- `chore` — build, dependencies, configs

## Examples
- `feat: добавил экспорт отчёта в CSV`
- `fix: исправил падение при пустом списке заказов`
- `refactor: вынес валидацию формы в отдельный модуль`
