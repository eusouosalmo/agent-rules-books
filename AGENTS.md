# agent-rules-books

Agent rules distilled from software engineering books (Clean Architecture, DDD, A Philosophy of Software Design, DDIA...). Read the matching book folder before an architecture decision.

## Working here

- Code lands by PR, from a worktree. Data lands straight on `main`, only through the project CLI's push.
- Commits follow Conventional Commits, in English.
- Credentials live in `.env` (out of git), each one listed without a value in `.env.example`.

## Agent skills

### Issue tracker

GitHub Issues, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The default five: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.
