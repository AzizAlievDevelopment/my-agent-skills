---
name: readme
description: Rules for writing and updating a project README in Russian. Use when creating a README or when a change affects setup, configuration or usage.
---

# README

## Steps
1. Read the existing README and the project: manifests, compose files, `.env.example`, scripts.
2. Write only what you verified in the project. Run the commands when possible; say which ones you did not run.
3. Follow the structure below, or the existing structure if the README already has one.

## Structure

Skip sections that do not apply.

```markdown
# Название
Одна-две строки: что это и зачем.

## Требования
## Быстрый старт
## Конфигурация
## Запуск тестов
## Структура проекта
```

- «Конфигурация»: point to `.env.example` and list variables in a table.
- «Структура проекта»: only if it is not obvious.

## Rules
- Language: Russian.
- Be brief: no marketing, no emoji.
- Commands go in code blocks and work when copied as is.
- State concrete tool versions.
- Do not retell what is obvious from the code.
- No secrets, real passwords or internal addresses.
- Update the README in the same change that alters setup or configuration.
- Never mention AI, LLMs or generation tools.

## Example

````markdown
# Orders API
Сервис приёма и хранения заказов.

## Требования
- Docker 27+ с Docker Compose

## Быстрый старт
```bash
cp .env.example .env   # заполните POSTGRES_PASSWORD
docker compose up -d --build
```
Сервис доступен на http://localhost:3000.

## Конфигурация
| Переменная | Назначение |
|------------|------------|
| `POSTGRES_PASSWORD` | Пароль базы данных |
````
