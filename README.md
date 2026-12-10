# AI-Native Engineering Portfolio — Omer Yousif

I build software by directing AI coding agents. I write the specification, set the acceptance criteria, have separate agents implement and review, and only accept work that holds up against the requirements, not just the tests.

**Software Engineering Technology – AI**, Centennial College (graduating December 2027)
[omeryousif.com](https://omeryousif.com) · [github.com/omerf9](https://github.com/omerf9) · omeryousif.dev@gmail.com

---

## At a glance

- **10+ projects** built with AI coding agents (Claude Code, Codex) in 2026, **6 deployed** to production hosting
- **Real client work:** AI proposal-drafting feature for an electrical estimating product, reviewed and merged by the employer
- **Multi-agent review process:** implementation, testing and security review run as separate roles, with phase-gated acceptance
- **Testing discipline:** 200+ automated tests on my current flagship, plus regression suites across projects

## Case studies

| Project | What it is | Stack |
| --- | --- | --- |
| [AI Voice Receptionist](case-studies/ai-voice-receptionist.md) | Voice-first AI receptionist for Saudi businesses, built through phase-gated reviews | Next.js, TypeScript, FastAPI, PostgreSQL, Redis, pgvector |
| [AI Company](case-studies/ai-company.md) | Control plane that runs isolated AI coding workers with hidden scoring and protected review budgets | Node.js, SQLite, Claude Code |
| [ElectricBid Pro](case-studies/electricbid-pro.md) | AI proposal drafting for a trades estimating suite (WIL placement) | Node.js, Supabase, LLM API |
| [Orbit](case-studies/orbit.md) | Digital loyalty-card platform: audit-first security remediation | TypeScript, Next.js, Expo, Supabase |
| [RouteMind](case-studies/routemind.md) | Courier route optimizer built around real delivery constraints | TypeScript, FastAPI, OR-Tools, OSRM |
| [Shipped apps](case-studies/shipped-apps.md) | Lexio, AgentBase, HookLab Studio, Briefly, CodeAtlas, GymLog | React, FastAPI, Python, LLM APIs |

## How I work

1. **Specify** the outcome, constraints, exclusions and acceptance criteria
2. **Inspect** the existing code and behaviour before changing anything
3. **Delegate** planning and implementation to separate agents
4. **Verify** with an independent reviewer, including negative and failure cases
5. **Decide** whether a failure came from the code, the test harness or the infrastructure
6. **Accept** against the requirements, not the test count

Full write-up: [Development workflow](DEVELOPMENT-WORKFLOW.md)

## Inside this repo

| Folder | What's in it |
| --- | --- |
| [case-studies/](case-studies/) | One page per project: the problem, my direction, what the agents built, how it was verified |
| [specifications/](specifications/) | Real specs and acceptance criteria I wrote for agents |
| [testing/](testing/) | Test results and how I validate AI-generated code |
| [technical-decisions/](technical-decisions/) | Engineering decisions and why I made them |
| [demos/](demos/) | Live links, screenshots and walkthroughs |
