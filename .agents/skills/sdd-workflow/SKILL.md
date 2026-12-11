---
name: sdd-workflow
description: "Use when creating, updating, reviewing, or verifying specifications under specs/ (requirements.md, plan.md, test.md, decisions.md). Trigger especially for requests like 'find the spec', 'create a new spec', 'update the spec', 'sync specs', or 'spec-check'. Does NOT cover GitHub issues, the Waymark Kanban board, or PR workflows — use the github-workflow skill for that."
---

# Spec-Driven Development Workflow

`specs/` is the permanent source of truth for what `waymark` currently does, how it is architected, how it is verified, and why key decisions were made.

**Core rule: Specs describe current product truth (present tense).** Work-in-progress tracking, bugs, and deferred follow-ups live in GitHub Issues (see `github-workflow`), not in `specs/`.

## Folder Structure (4 Permanent Files)

```
specs/
  PROJECT.md              ← Vision, personas, and core concepts
  templates/
    feature/              ← Templates for user-facing features
    foundation/           ← Templates for platform/core work
  features/<name>/
    requirements.md       ← External contract & acceptance criteria
    plan.md               ← Current architecture & code/module map
    test.md               ← Verification map
    decisions.md          ← Append-only architectural decision log
  foundation/<name>/
    requirements.md
    plan.md
    test.md
    decisions.md
```

- **No `specs/INDEX.md`, no `tasks.md`, no `todo.md`.** Discover specs by listing `specs/features/` and `specs/foundation/`.
- **Never delete spec folders** (git tracks history). If a spec is replaced, mark its `status: superseded` in `requirements.md` and note the replacement.
- **Draft specs** require at least `requirements.md` and `decisions.md`; implemented specs require all four permanent files (`requirements.md`, `plan.md`, `test.md`, `decisions.md`).

## Keeping Specs in Sync

- Every change to `waymark` starts with updating the affected spec(s).
- If code changes without a spec update, update the spec immediately.
- Keep `standard/` (the Waymark Memory Standard and conformance fixtures) and `specs/foundation/document-format/` in sync.
- Run `make spec-check` to validate spec folder completeness, `requires:` references, and relative Markdown links.
