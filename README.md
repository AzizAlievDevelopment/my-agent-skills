# My Agent Skills

A collection of skills in the open [Agent Skills](https://agentskills.io) format: a folder with a `SKILL.md` file. They are not tied to one assistant and work with any agent that supports the format.

## Structure

```
skills/
├── general/        # for any project
├── dotnet/         # .NET Clean Architecture projects
└── <technology>/   # other stacks, added when needed
```

Take `general` for every project and add the folders matching its stack.

## Available skills

| Category | Skill | Description |
|----------|-------|-------------|
| general | [`git-commit`](skills/general/git-commit/SKILL.md) | Short, clear commit messages in Russian, with no mention of AI tools |
| general | [`git-branch`](skills/general/git-branch/SKILL.md) | Branch naming and creation |
| general | [`pull-request`](skills/general/pull-request/SKILL.md) | Pull request title and description in Russian |
| general | [`docker`](skills/general/docker/SKILL.md) | Dockerfile and `.dockerignore` rules |
| general | [`docker-compose`](skills/general/docker-compose/SKILL.md) | Compose file rules and commands |
| general | [`readme`](skills/general/readme/SKILL.md) | Project README in Russian |
| general | [`env-config`](skills/general/env-config/SKILL.md) | Environment variables, `.env` files and secrets |
| dotnet | [`dotnet-architecture`](skills/dotnet/dotnet-architecture/SKILL.md) | Layers, DI, abstractions and the `Result` pattern |
| dotnet | [`dotnet-feature`](skills/dotnet/dotnet-feature/SKILL.md) | Adding a feature across all layers |
| dotnet | [`dotnet-efcore`](skills/dotnet/dotnet-efcore/SKILL.md) | EF Core, PostgreSQL, repositories, Unit of Work, migrations |
| dotnet | [`dotnet-api`](skills/dotnet/dotnet-api/SKILL.md) | Controllers, versioning, errors, Scalar, `.env` |

## Add skills to a project (recommended for teams)

Put skills in `.agents/skills/` at the project root and commit them, so everyone gets them with the repository.

Categories exist only in this repository. In a project each skill goes directly into `.agents/skills/<name>/`.

Run these from your project root. They copy all general skills.

**bash**

```bash
git clone https://github.com/AzizAlievDevelopment/my-agent-skills.git ~/my-agent-skills
mkdir -p .agents/skills
cp -r ~/my-agent-skills/skills/general/* .agents/skills/
```

**PowerShell**

```powershell
git clone https://github.com/AzizAlievDevelopment/my-agent-skills.git "$HOME\my-agent-skills"
New-Item -ItemType Directory -Force .agents\skills
Copy-Item -Recurse "$HOME\my-agent-skills\skills\general\*" .agents\skills\
```

For a .NET project also copy the .NET skills:

```bash
cp -r ~/my-agent-skills/skills/dotnet/* .agents/skills/
```

```powershell
Copy-Item -Recurse "$HOME\my-agent-skills\skills\dotnet\*" .agents\skills\
```

To take a single skill, copy its folder instead, for example `skills/general/git-commit`.

**Or with the [skills CLI](https://github.com/vercel-labs/skills)** (needs Node.js), which asks which agents to install for:

```bash
npx skills add https://github.com/AzizAlievDevelopment/my-agent-skills.git
```

### Claude Code

Claude Code reads `.claude/skills/`, so link it to the shared folder (only if `.claude/skills` does not exist yet).

**bash**

```bash
mkdir -p .claude
ln -s ../.agents/skills .claude/skills
```

**Windows** (needs Developer Mode or an elevated terminal)

```powershell
New-Item -ItemType Directory -Force .claude
cmd /c mklink /D .claude\skills ..\.agents\skills
```

Symlinks in git are unreliable on Windows unless `core.symlinks` is enabled. If your team has Windows users, copying is safer:

```powershell
New-Item -ItemType Directory -Force .claude\skills
Copy-Item -Recurse .agents\skills\* .claude\skills\
```

With copies, remember to update both folders.

## Agents without skills support

Add lines to the instruction file your agent reads (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` or `.github/copilot-instructions.md`):

```markdown
Before creating a git commit, read and follow `.agents/skills/git-commit/SKILL.md`.
Before creating a git branch, read and follow `.agents/skills/git-branch/SKILL.md`.
Before opening a pull request, read and follow `.agents/skills/pull-request/SKILL.md`.
Before changing a Dockerfile, read and follow `.agents/skills/docker/SKILL.md`.
Before changing a compose file, read and follow `.agents/skills/docker-compose/SKILL.md`.
Before writing or updating a README, read and follow `.agents/skills/readme/SKILL.md`.
Before changing environment variables or secrets, read and follow `.agents/skills/env-config/SKILL.md`.
In .NET projects, before changing code, read the relevant `.agents/skills/dotnet-*/SKILL.md`.
```

## Personal install (all your projects)

Copy the skill folders from `skills/general/` into your agent's global skills directory:

| Agent | Directory |
|-------|-----------|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |

On Windows, `~` is `%USERPROFILE%`.

Skill locations differ between tools and versions. If a skill does not show up, check your agent's documentation.

## Usage

Restart the agent session after installing. The agent picks a skill automatically when your request matches its `description`, for example:

> commit my changes

In Claude Code you can also call it directly with `/git-commit`.

## Adding a new skill

Create it in `skills/<category>/<name>/`:

```
my-skill/
├── SKILL.md       # required
├── scripts/       # optional
└── references/    # optional
```

`SKILL.md` starts with frontmatter:

```markdown
---
name: my-skill
description: What the skill does and when to use it.
---

# My Skill

Instructions for the agent.
```

- `name` must match the folder name: lowercase letters, digits and hyphens.
- Names must be unique across categories, because projects keep skills in one flat folder. For stack skills use a prefix, e.g. `dotnet-tests`.
- `description` is what the agent uses to decide when to load the skill, so say when to use it.
- Keep instructions short and avoid features specific to one agent.
- Add the skill to the table above.
