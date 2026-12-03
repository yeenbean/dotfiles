---
name: commit
description: Create a git commit in conventional commit style. Use when asked to commit changes.
---

## Workflow

1. Check what changed: `git status` and `git diff`.
2. Stage only files that belong to this change; don't sweep in unrelated edits.
3. Commit with a conventional-commit first line: `<type>: <short imperative summary>`.
   Common types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `perf`.
4. No body, no footers — just the first line.

Example: `refactor: extract shared Base layout from index page`
