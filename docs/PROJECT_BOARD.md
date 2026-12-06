# GitHub Projects board setup

Create: Organization or repo -> Projects -> New project -> Board.

## Columns (Status field)
1. Backlog
2. Ready (clear, assigned, can start now)
3. In progress
4. In review (PR open)
5. Done

## Extra fields
- Area: Frontend / Backend / QA-Docs
- Priority: P0 (demo-blocking) / P1 / P2

## Labels
task, bug, P0, P1, P2, frontend, backend, qa, docs

## Automations (Project -> Workflows)
- Item added -> set status to Backlog
- PR opened -> In review
- Issue or PR closed -> Done

## Branch protection (Settings -> Branches -> main)
- Require a pull request before merging
- Require 1 approval
- Require status checks (CI) to pass
- Require review from Code Owners
- Block force pushes

## Working rules
- One owner per issue; no issue without an owner leaves Backlog
- Branch names: feat/<short-name>, fix/<short-name>, docs/<short-name>
- Every PR links an issue ("Closes #12")
- Max 2 items In progress per person
