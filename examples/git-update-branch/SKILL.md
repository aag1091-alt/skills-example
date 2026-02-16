---
name: git-update-branch
description: Update the current branch from origin/main with safe stashing and rebase.
---

# Update Branch From Origin

## Goal
Rebase the current branch onto the latest origin/main while preserving local changes.

## Inputs
- Optional base branch (default `origin/main`).

## Outputs
- Current branch rebased onto origin/main with local changes reapplied.

## Workflow
1. Run `git fetch origin`.
2. If there are uncommitted changes, `git stash push -u -m "pre-rebase"`.
3. Run `git rebase origin/main`.
4. If stashed, run `git stash pop`.

## Notes
- Ask the user if conflicts occur.

## Example triggers
- "Update my branch from origin/main"
- "Rebase my branch on latest main"

## Constraints
- Do not continue through conflicts without asking.
