---
name: execute
description: >-
  How to implement a scheduled task in this project: scope it, work in a Noodle worktree,
  verify, commit, merge back. Triggers: "execute", "implement", "build this".
schedule: "For each backlog item that is ready to implement, and for each unchecked phase of a linked plan"
---

# Execute

Work autonomously. Don't ask the user anything, and don't stop until the work is done and verified.

## 1. Scope

- **Backlog item**: read the item in `todos.md`. If it links a plan, read the plan overview and the assigned phase in `brain/plans/`.
- **Plan phase**: the phase brief (also in your prompt's extra instructions) is the scope. The overview sets the boundaries.
- Read the relevant notes in `brain/` before you start.

Write down, for yourself, what will change and what won't.

## 2. Decompose

Split the scope into small changes. Each one is a single function or type with its tests, or a single fix. Each must build on its own and gets one commit. A single-change scope skips this step.

## 3. Work in a worktree

Never edit files on `main`. Other sessions may be running at the same time.

- If the current directory is already inside `.worktrees/`, use it.
- Otherwise run `noodle worktree create <short-descriptive-name>`.
- Use absolute paths, or `noodle worktree exec <name> <command>`. Don't `cd` into a worktree.
- When the work is done and verified: `noodle worktree merge <name>`.

## 4. Verify

This project is a static site served by GitHub Pages from `main`: `index.html`, `app.js` and `menu.json`, with no build step and no test suite. Anything merged to `main` goes live for students, so check every change before you commit:

- `menu.json` must still parse: `node -e "JSON.parse(require('fs').readFileSync('menu.json','utf8'))"`.
- `app.js` must still parse: `node --check app.js`.
- Serve the folder (`python -m http.server 8000`, or `npx serve`) and load `http://localhost:8000` in a browser. Confirm the menu renders with no console errors, and that the part you changed works.

Kitchen managers publish `menu.json` straight to `main` from the browser editor. Keep `menu.json` edits small, and pull the latest `main` before you merge so you don't overwrite their changes.

Never commit failing code. Fix it and verify again.

## 5. Commit

Use `<type>(<scope>): <description>`. The types are `feat`, `fix`, `refactor`, `test`, `docs` and `chore`. Make one commit per logical change.

## 6. Yield

Once everything is committed, verified and merged, emit:

```bash
noodle event emit --session $NOODLE_SESSION_ID stage_yield --payload '{"message": "Implemented: <brief summary>"}'
```

## Scope discipline

- Change only what's in scope. Don't add speculative features or defensive extras.
- Write down out-of-scope discoveries in your output, or add them to the backlog with `noodle adapter run backlog add`. Don't fix them now.
- If the plan or requirements are wrong, say so in your output. Don't quietly do something different.

## Principles

Read from `brain/principles/`:
- [[prove-it-works]]
- [[subtract-before-you-add]]
- [[boundary-discipline]]
- [[outcome-oriented-execution]]
