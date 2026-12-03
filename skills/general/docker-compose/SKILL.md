---
name: docker-compose
description: Rules for writing and running Docker Compose files. Use when creating or changing compose files or running multi-container setups.
---

# Docker Compose

## Steps
1. Check for existing compose files and `.env.example`, and follow the project's conventions.
2. Write or change them following the rules below.
3. Validate with `docker compose config --quiet`, then start and check `docker compose ps`. If you could not run it, say so.

## Rules
- Name the file `compose.yaml`; local development overrides go in `compose.override.yaml`. Do not rename existing files without being asked.
- Use `docker compose`, not the old `docker-compose`.
- No top-level `version:` — it is obsolete and ignored.
- Pin image tags; use `build:` for your own services.
- Configure through `.env` / `env_file`. Keep `.env` in `.gitignore` and commit `.env.example`. Never hardcode secrets.
- Give dependencies a `healthcheck` and wait with `depends_on` + `condition: service_healthy`.
- Keep data in named volumes; use bind mounts only for source code in development.
- Do not publish ports of databases and caches, or bind them to `127.0.0.1`.
- Set `restart: unless-stopped` for long-running services.
- Put optional services behind `profiles`.

## Commands

| Command | Purpose |
|---------|---------|
| `docker compose config` | Validate and show the resolved file (prints secret values) |
| `docker compose up -d --build` | Build and start |
| `docker compose ps` | Status |
| `docker compose logs -f <service>` | Logs |
| `docker compose down` | Stop and remove containers |

`docker compose down -v` also deletes volumes with their data. Run it only when the user asks.

## Example

```yaml
services:
  app:
    build: .
    env_file: .env
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER:?}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?}
      POSTGRES_DB: ${POSTGRES_DB:?}
    volumes:
      - db-data:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  db-data:
```

`.env.example`:

```
POSTGRES_USER=app
POSTGRES_PASSWORD=
POSTGRES_DB=app
```
