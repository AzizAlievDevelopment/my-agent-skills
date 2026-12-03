# My Agent Skills

A collection of skills in the open [Agent Skills](https://agentskills.io) format: a folder with a `SKILL.md` file. They are not tied to one assistant and work with any agent that supports the format.

## Available skills

| Skill | Description |
|-------|-------------|
| [`git-commit`](git-commit/SKILL.md) | Short, clear commit messages in Russian, with no mention of AI tools |

## Add a skill to a project (recommended for teams)

Put the skill in `.agents/skills/` at the project root and commit it, so everyone gets it with the repository.

Run these from your project root.

**bash**

```bash
git clone https://github.com/AzizAlievDevelopment/my-agent-skills.git ~/my-agent-skills
mkdir -p .agents/skills
cp -r ~/my-agent-skills/git-commit .agents/skills/
```

**PowerShell**

```powershell
git clone https://github.com/AzizAlievDevelopment/my-agent-skills.git "$HOME\my-agent-skills"
New-Item -ItemType Directory -Force .agents\skills
Copy-Item -Recurse "$HOME\my-agent-skills\git-commit" .agents\skills\
```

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

Add a line to the instruction file your agent reads (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` or `.github/copilot-instructions.md`):

```markdown
Before creating a git commit, read and follow `.agents/skills/git-commit/SKILL.md`.
```

## Personal install (all your projects)

Copy the skill folder into your agent's global skills directory:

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
- `description` is what the agent uses to decide when to load the skill, so say when to use it.
- Keep instructions short and avoid features specific to one agent.
- Add the skill to the table above.
