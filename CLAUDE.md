# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Purpose

General-purpose workspace for cloud sessions. Tasks vary: scripting, research,
notes, small experiments. Keep the repo tidy so later sessions can build on it.

## Conventions

- Put reusable scripts in `scripts/`, with a short usage comment at the top and
  executable permissions (`chmod +x`).
- Put notes, plans and write-ups in `notes/` as Markdown, named
  `YYYY-MM-DD-topic.md`.
- Use scratch space (not the repo) for throwaway files.
- Never commit secrets, tokens or `.env` files.

## Git

- Work on the branch the session names; commit in small, descriptive steps.
- Push before ending a session — the container is ephemeral.
