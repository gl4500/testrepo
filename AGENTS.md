# AGENTS.md: testrepo

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A scratch repository with small Python scripts (`firstpython.py`, `coronavirus_8.py`).

## Scope
- Work only inside this repository.
- Scratch scripts: keep changes small. Some scripts read data from hard-coded local paths; don't add more.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Python (pandas, numpy, matplotlib) | No version pin |
| Dependencies | none declared |  |
| Tests | none |  |
| Lint / SAST | Bandit (CI) |  |
| Hooks | none |  |
| CI | `.github/workflows/bandit.yml` on push/PR to `main` and weekly | Runs with exit_zero, so findings don't fail it |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
none beyond the scripts.
