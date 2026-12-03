---
name: docker
description: Rules for writing and reviewing Dockerfiles and .dockerignore. Use when creating or changing a Dockerfile or building container images.
---

# Docker

## Steps
1. Check for an existing `Dockerfile` and `.dockerignore`, and follow the project's conventions.
2. Write or change them following the rules below.
3. Verify: `docker build -t <name> .`, then `docker run --rm <name>`. If you could not run it, say so.

## Rules

### Base image
- Pin a specific tag (`node:22-alpine`), never `latest`.
- Prefer official and minimal images (`alpine`, `slim`, distroless).

### Layers and size
- Use multi-stage builds: only runtime artifacts go into the final stage.
- Order for caching: dependency manifests → install → source code.
- Combine related commands in one `RUN` and clean package manager caches in the same `RUN`.
- Use `COPY`, not `ADD` (unless extracting an archive).
- Use `WORKDIR`, not `RUN cd`.

### Security
- Run as a non-root user (`USER`).
- No secrets in the image, `ENV` or `ARG`. For build secrets use `RUN --mount=type=secret`; pass runtime secrets when the container starts.

### Runtime
- `CMD` / `ENTRYPOINT` in exec form: `["app", "--flag"]`.
- Document ports with `EXPOSE`.
- Add `HEALTHCHECK` for long-running services.

### .dockerignore
Always add one: `.git`, dependency and build folders, `.env`, logs.

## Example

The stack is only an illustration; apply the same structure to any language.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

```
.git
node_modules
dist
.env
.env.*
*.log
```
