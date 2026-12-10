# Portfolio site: CLAUDE.md rules

[← Specifications](README.md)

The project instructions I gave Claude Code for my portfolio site, [omeryousif.com](https://omeryousif.com).

## Content rules

- Never invent achievements, production usage, employment details or project capabilities
- Anything temporary must be clearly labeled as a placeholder
- Leave out group coursework projects that weren't mine alone

## Architecture rules

- `projects.json` is the single source of truth. The pages and the AI assistant both read from it, so one edit updates both.
- The "Ask O" assistant answers only from facts in `projects.json`, runs as a rate-limited serverless function, and has its own automated tests.

## Process rules

- Build and preview locally
- Nothing gets deployed without my approval
