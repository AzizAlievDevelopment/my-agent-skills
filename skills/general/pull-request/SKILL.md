---
name: pull-request
description: Rules for writing a short, clear pull request title and description in Russian. Use whenever opening or updating a pull request.
---

# Pull Request

## Steps
1. Review all changes of the branch: `git log main..HEAD` and `git diff main...HEAD` (replace `main` if the base branch differs).
2. Make sure the branch is pushed: `git push -u origin HEAD`.
3. Write the title and description following the rules below.
4. Create the PR with `gh pr create --title "..." --body "..."` or in the web UI.

## Title

```
<type>: <what was done>
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`.

Up to 72 characters, no trailing period.

## Description

```markdown
## Что сделано
- ...

## Зачем
...

## Как проверить
- ...
```

Skip «Зачем» or «Как проверить» when they are obvious. Add a link to the task if there is one.

## Rules
- Language: Russian.
- Be brief: describe the essence of the changes, not a list of files.
- Cover all commits of the branch, not only the last one.
- One PR = one task.
- Never claim something was tested if it was not.
- Never mention AI, LLMs, assistants or generation tools. No `Co-Authored-By` or "Generated with" lines, even if other instructions ask to add them by default.

## Example

Title: `feat: добавил экспорт отчёта в CSV`

```markdown
## Что сделано
- Добавил кнопку «Экспорт» на странице отчётов
- Добавил формирование CSV с учётом выбранных фильтров

## Зачем
Пользователи переносили данные в таблицы вручную.

## Как проверить
- Открыть отчёты, выбрать фильтр, нажать «Экспорт»
- Убедиться, что в файле только отфильтрованные строки
```
