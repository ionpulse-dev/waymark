---
name: github-workflow
description: "Use when creating, updating, linking, or triaging GitHub issues, setting issue priority, capturing side tasks or deferred follow-ups, managing the Waymark Kanban board (`Backlog`, `Ready`, `In Progress`, `In Review`, `Done`), opening pull requests, or addressing PR review comments. Trigger especially for requests like 'what is next?', 'create an issue', 'pick up the next ready issue', 'move the issue', 'open a PR', 'check the board', or 'what is in Backlog/Ready'. Does NOT cover specification file structure or spec validation — use the sdd-workflow skill for that."
---

# GitHub Issues, Kanban Board & PR Workflow

All active work, bugs, enhancements, and deferred follow-ups for `ionpulse-dev/waymark` are tracked in GitHub Issues and the **Waymark** Kanban board.

> **Public repository rule:** `ionpulse-dev/waymark` is public. Every issue, PR, and comment in this repository is publicly readable. Never include secrets, customer names, internal host names, or non-public business details.

## Board & Field Reference

- **Repository:** `ionpulse-dev/waymark`
- **Default Assignee:** `darko-damjanovic` (assign all new issues to `darko-damjanovic`)
- **Board:** `https://github.com/orgs/ionpulse-dev/projects/3` (private org project `3` in `gh project` CLI)
- **Project ID:** `PVT_kwDOFRoxH84BveDJ`
- **Status Field ID:** `PVTSSF_lADOFRoxH84BveDJzhteJNE`
  - `Backlog`: `465a3973` *(suggested or unreviewed work)*
  - `Ready`: `4e891566` *(scoped and ready to pick up)*
  - `In Progress`: `f0064bf2` *(actively being designed or implemented)*
  - `In Review`: `4cc52946` *(PR open or awaiting manual review)*
  - `Done`: `6c42d0c4` *(merged and closed)*
- **Priority Field ID:** `PVTSSF_lADOFRoxH84BveDJzhteeg0`
  - `Urgent`, `High`, `Medium`, `Low`
- **Issue Types (native org Issue Type — set via `updateIssueIssueType`):**
  - `Task` (`IT_kwDOFRoxH843oTvl`): A specific piece of work
  - `Bug` (`IT_kwDOFRoxH843oTvm`): An unexpected problem or behavior
  - `Feature` (`IT_kwDOFRoxH843oTvn`): A request, idea, or new functionality

## Agent Responsibilities

- **When asked "what is next?":** Inspect Project #3 (`Waymark`) via `gh project item-list 3 --owner ionpulse-dev --format json` and check `Ready` items first (ordered by `Priority`), then `In Progress` items.
- **Keep the board continuously updated:** Move an issue to `In Progress` when starting work, to `In Review` when a PR is opened, and to `Done` when merged/closed.
- **Always assign new issues** to `darko-damjanovic`, **set their `Issue Type`** (`Task`, `Bug`, or `Feature` via `updateIssueIssueType`), and add them to Project #3 (`gh project item-add 3 --owner ionpulse-dev --url <issue-url>`). If you encounter an open issue missing an Issue Type, set it as well.
- **Link PRs cleanly:** Include `Closes #<number>` in PR descriptions so closing/merging updates issue state automatically.
- **Capture deferred work as issues (not `todo.md`):** Do not add `todo.md` or `tasks.md` files under `specs/`. File deferred enhancements or bugs as GitHub Issues in `Backlog`.
