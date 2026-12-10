# Development workflow

[Back to portfolio](README.md)

I use AI coding agents for implementation while directing technical requirements, reviewing results and evaluating engineering trade-offs. The following is a retrospective description of my recorded workflow, not an original project instruction file.

1. **Specify:** submit the business outcome, constraints, exclusions and observable acceptance criteria.
2. **Inspect:** request a baseline architecture, security and coverage review before changing existing code.
3. **Delegate:** separate planning, implementation, testing and security-review roles where practical. Agent role separation is not an OS-level security boundary.
4. **Verify:** require command output, targeted negative cases and review of the actual diff and test assertions. Where possible, keep scoring independent of the worker.
5. **Classify failures:** distinguish product defects, safety failures, harness defects and infrastructure limitations.
6. **Accept or stop:** compare results against the requirements, preserve unsuccessful runs and stop when evidence is insufficient.

Examples: [Orbit](case-studies/orbit.md) used a narrowly scoped authorization remediation; [AI Company](case-studies/ai-company.md) retained a safety failure and closed an inconclusive experiment; [RouteMind](case-studies/routemind.md) exposed gaps despite reported passing tests.

I use Claude Code, Codex, Git/GitHub, automated tests and project-level instructions. Separate agent review helps reduce self-review dependence but is not independent human security certification. Agents performed much of the implementation and technical investigation; I do not claim unaided authorship of every specification or manual authorship of all code.

See [selected evidence](SELECTED-EVIDENCE.md) for actual retained instructions and historical records.
