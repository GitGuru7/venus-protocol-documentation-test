# Contributing to Venus Protocol Documentation

Thanks for helping improve the Venus docs. This guide covers how to propose a change.

## What belongs here

**In scope:**
- Fixing factual errors or typos
- Clarifying existing explanations
- Adding missing guides or examples
- Fixing broken links

**Out of scope:**
- Governance decisions or on-chain parameter changes — those go through a VIP
- Protocol implementation changes — those belong in `venus-protocol`

## Workflow

1. Fork the repository and clone it locally.
2. Create a feature branch: `git checkout -b docs/my-change`.
3. Edit the relevant Markdown files.
4. If you're adding a new top-level page, register it in `SUMMARY.md` so GitBook picks it up.
5. Open a pull request against `main` with a short description of what you changed and why.

## Editing guidelines

- The repo uses GitBook-flavored Markdown.
- Images go in `.gitbook/assets/`; reference them with a relative path.
- Keep prose concise and prefer plain English.
- One logical change per PR makes review faster.

## Review process

PRs are reviewed by the CODEOWNERS (`@coreyar` and `@kkirka`). Typical turnaround is a few business days; one approval is required to merge.

If you're unsure whether a change is appropriate, open an issue or ask in the [Venus Discord](https://discord.gg/venus) before writing.
