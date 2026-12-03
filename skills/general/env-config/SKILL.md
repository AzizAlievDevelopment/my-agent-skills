---
name: env-config
description: Rules for environment variables, .env files and secrets. Use when adding or changing configuration, environment variables or secrets.
---

# Environment Configuration

## Steps
1. Find where the project reads its configuration and follow that approach.
2. When adding or changing a variable, update the code, `.env.example` and the README together.
3. Check that `.env` is ignored: `git check-ignore .env`.

## Rules

### Files
- Never commit `.env`. Keep it in `.gitignore`.
- Commit `.env.example` with every variable and safe values; leave secrets empty.
- Comment non-obvious variables in `.env.example`.
- Each environment has its own values outside the repository; no per-environment secrets or branches in code.

### Variables
- `UPPER_SNAKE_CASE`, with a prefix when it helps: `DB_HOST`, `REDIS_URL`.
- Fail at startup with a clear message when a required variable is missing.
- Give defaults only to safe, non-secret values.

### Secrets
- Never hardcode, log or include secrets in error messages.
- In production use a secret manager or CI secrets rather than committed files.
- Do not read or print the real `.env` unless the task requires it.
- If you find a secret in the repository or git history, tell the user: it must be rotated. Deleting the file is not enough.

## Example

`.env.example`:

```
APP_PORT=3000
DB_HOST=localhost
DB_PASSWORD=
# Optional: debug | info | warn | error
LOG_LEVEL=info
```

`.gitignore`:

```
.env
.env.*
!.env.example
```
