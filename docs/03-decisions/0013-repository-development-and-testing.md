# 0013: One repository, local development, tests and CI

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The project has two applications and one developer, who works on Windows with 12 GB RAM. Tests and checks must run with one command ([CLAUDE.md](../../CLAUDE.md#commands)).

## Options considered
**Repository**
1. **One public GitHub repository** for docs, backend and website. A change in the API and the website is one commit. The code itself is proof of skill. Cost: the docs, and any mistake with confidential work, are public.
2. **One private GitHub repository.** A mistake with confidential work stays private. Cost: nobody can see the code.
3. **Two repositories.** Cost: each feature needs two branches and two pull requests.

**Local development**
1. **PHP and Node.js directly on Windows, only PostgreSQL and Redis in Docker.** Fast and light. Cost: small differences from the Linux server.
2. **Everything in Docker.** Closest to the server. Cost: slow file access on Windows, and more memory.

## Decision
One public GitHub repository with `backend/` and `frontend/`. Local development with option 1.

| Part | Tests | Style and static checks |
|---|---|---|
| Backend | Pest 5 | Pint, Larastan (level 6) |
| Website | Vitest, Playwright with axe (accessibility) | Prettier with its Tailwind CSS plugin, ESLint, TypeScript |

GitHub Actions runs all tests and checks on Linux for every pull request, with PostgreSQL and Redis.

## Consequences
- Differences between Windows and Linux are found in GitHub Actions, not on the server.
- Composer and Docker Desktop must be installed on the developer's computer. Docker Desktop is free for personal use and small businesses.
- The end-to-end tests are part of the full test suite of every task, so they cover only the few main flows.
- Everyone can read the code, the docs and the whole git history. Something that was pushed once counts as published, also after it is deleted.
- No real client name of a Confidential Project is written in code, tests, docs or commit messages.
