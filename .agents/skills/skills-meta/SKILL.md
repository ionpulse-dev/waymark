---
name: skills-meta
description: Use when creating, editing, reviewing, or debugging skills in this repo: SKILL.md format, description conventions, trigger verb patterns, disambiguation rules, .agents/skills/ directory structure, the .claude/skills compatibility symlink, and unified AGENTS.md instructions.
---

# Skill System Conventions

This skill is the authoritative reference for the skill system itself. Load it whenever creating, editing, or troubleshooting skills in this repo.

## SKILL.md Format

Each skill lives in its own folder under `.agents/skills/`:

```
.agents/skills/<name>/SKILL.md
```

Frontmatter (required):

```yaml
---
name: <skill-name>
description: <one-line trigger description>
---
```

- `name` must match the folder name.
- `description` must be a non-empty single-line trigger description. Wrap it in double quotes if it contains `:` or `#`.
- Body: free-form markdown (conventions, commands, decision rules).

## Description Writing Conventions

1. **Lead with the triggering moment** — e.g., `Use when creating, updating, ...`.
2. **Add "Trigger especially for..."** with concrete phrases or failure modes.
3. **Disambiguate overlapping skills** — e.g., `Does NOT cover X — use the <other-skill> skill for that.`

## Directory Structure

```
.agents/skills/          canonical source — auto-discovered by Antigravity, Codex, Gemini CLI, Cursor, Copilot, Cline, Windsurf, OpenCode
.claude/skills           compatibility symlink -> ../.agents/skills — auto-discovered by Claude Code
```

## Root Instructions (`AGENTS.md`)

`AGENTS.md` is the single root instruction file for all coding agents. Do **not** recreate `CLAUDE.md` or `GEMINI.md`.
