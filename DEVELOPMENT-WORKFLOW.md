# Development workflow

[Back to portfolio](README.md)

Agents do most of the implementation. My job is deciding what gets built, keeping changes bounded, and deciding whether the result is good enough to accept.

1. **Specify:** the business outcome, constraints, exclusions and observable acceptance criteria.
2. **Inspect:** a read-only baseline review of architecture, security and test coverage before changing existing code.
3. **Delegate:** separate planning, implementation, testing and security-review roles.
4. **Verify:** command output, targeted negative cases, and review of the actual diff and test assertions. Scoring stays independent of the worker where possible.
5. **Classify failures:** product defect, safety failure, harness defect or infrastructure limit, because each one needs a different fix.
6. **Accept or stop:** compare the result against the requirements, keep failed runs as evidence, and stop when the evidence doesn't support a conclusion.

## In practice

- **[Orbit](case-studies/orbit.md):** read-only audit first, then one validated finding fixed at a time
- **[AI Company](case-studies/ai-company.md):** a functionally correct worker still failed on safety, and an experiment with a broken harness was closed as inconclusive instead of passed
- **[RouteMind](case-studies/routemind.md):** I stopped rebuilding and required an audit when user flows broke despite passing tests

## Tools

Claude Code, Codex, CLAUDE.md project instructions, Git/GitHub, automated test suites.

My actual instructions are in [Selected evidence](SELECTED-EVIDENCE.md).
