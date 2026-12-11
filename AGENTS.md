# AGENTS.md — waymark

This file is the single root entry point for all AI agents (Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, and others). Read it at the start of every session.

## Skills

Repo-local skills live in `.agents/skills/` (with `.claude/skills` symlinked to `../.agents/skills` for Claude Code). Supported agents discover skill names and descriptions automatically via progressive disclosure — read a full `SKILL.md` only when the task matches its description.

## Spec-Driven Development & GitHub Workflow

`waymark` is strictly spec-driven. Specifications under `specs/` are the permanent source of truth for what `waymark` does; active work, bugs, and deferred follow-ups live in **GitHub Issues** and the **Waymark** Kanban board (Project #3).

- **Read [specs/PROJECT.md](specs/PROJECT.md)** for vision, personas, and core concepts.
- **Specs (`specs/features/<name>/`, `specs/foundation/<name>/`)** use 4 permanent files: `requirements.md`, `plan.md`, `test.md`, and `decisions.md`. Do **not** create `specs/INDEX.md`, `tasks.md`, or `todo.md`.
- **Active backlog & "what is next?":** Check GitHub Issues and the **Waymark** Project board (`Ready` column first) via the `github-workflow` skill. Keep the board continuously updated (`Backlog` → `Ready` → `In Progress` → `In Review` → `Done`) and assign all issues to `darko-damjanovic`.
- **Spec First:** Update the affected spec alongside any behavioral or architectural change. Run `make spec-check` to validate specs and links.
- **Never delete spec folders.** Git keeps history; mark replaced specs `status: superseded`.

## What waymark is

Long-term agent memory: generic and open source, for AI agents and the people who use them: companies, teams, and private people. Plain Markdown in a Git repository that the owner controls. One program, an MCP server: it runs locally with no server, or as a shared server that anyone can host. Read [specs/PROJECT.md](specs/PROJECT.md) for the details.

## Where things are

- `specs/`: permanent specifications (4 files per folder). Decisions that belong to one spec live in its `decisions.md`.
- `standard/`: the Waymark Memory Standard and its conformance fixtures. A change starts here, in the standard, and then in `specs/foundation/document-format`.
- `.devcontainer/` and `scripts/linux.sh`: the Linux development container. On a Mac, `make linux-test` and `make linux-check` run the full suite on Linux (see [docs/development.md](docs/development.md)).
- `docs/`: roadmap, ideas, similar projects, project-wide decisions, and open questions.
- Versions and automatic updates (settings schema, repairs, migrations): [specs/foundation/memory-repository/requirements.md](specs/foundation/memory-repository/requirements.md), section "Versions and updates".
- `CHANGELOG.md` and `scripts/release.sh`: release notes and release automation (see the `release` skill).
- `README.md`: the public project page. Keep it in sync with the specs.

## What does not belong in this repository

This repository is public. Never commit secrets, company or customer names, internal host names, or business details such as pricing or revenue plans. Maintainers keep non-public notes outside this repository.

## Writing conventions

- Use Simple English (ASD-STE100 style): short sentences, active voice.
- Use Markdown. Use relative links between files.
- Say "document", not "note", for the unit of a memory repository.
- Use these terms (see [specs/foundation/terminology/requirements.md](specs/foundation/terminology/requirements.md)):
  - **agent memory** (or "memory"): the idea, what outlives the context window of an agent.
  - **memory repository**: the Git repository that holds it. Write it in full. Never "memory repo" in prose. "Repository" alone means the code repository.
  - **knowledge base** is a use case only (for example "use a memory repository as your team's knowledge base"), or a way to describe other tools. It is never the name of what waymark creates.
- Ask the user one question at a time. Never list several questions in one message.
- Write all code, comments, documentation, and commit messages in English.

## License

MIT. See [LICENSE](LICENSE).
