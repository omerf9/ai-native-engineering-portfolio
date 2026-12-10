# Development workflow

[← Back](README.md)

AI agents write most of my code. My job is deciding what gets built, how it should behave, and whether it's good enough to ship. This is the process I've settled on across my projects.

## 1. Specify

Before an agent writes anything, I define:

- **The business outcome**: what the user or business actually needs
- **Constraints**: stack, budget, what must not change
- **Exclusions**: what's out of scope, written down so the agent doesn't drift
- **Acceptance criteria**: observable pass/fail conditions

Examples: [specifications/](specifications/)

## 2. Inspect

The agent audits the existing code, tests and risks first. On Orbit, I required a baseline audit before any changes were approved.

## 3. Delegate

Planning, implementation, testing and security review are separate roles. The agent that writes the code doesn't approve it.

## 4. Verify

- A separate agent reviews the diff and runs the checks
- Negative cases are required: unauthorized users get blocked, bad input gets rejected, failures are handled
- I read the actual test predicates, not summaries of them
- Hidden scoring keeps workers from optimizing for the test

## 5. Decide

When something fails, I find out which layer failed: the worker's code, the test harness, or the infrastructure. Then I repair it or stop. On AI Company, I closed an experiment as *inconclusive* when the harness couldn't score it, instead of calling it a pass.

## 6. Accept

I compare what was delivered against the specification. Passing tests are necessary but not enough. A generated utility passed all 39 of its tests and still missed acceptance criteria, and catching that is the point of this step.

## Phase gates

On larger projects, work runs in phases. Each phase needs an independent acceptance review before the next one is authorized. On the AI Voice Receptionist, reviews moved from *conditional* to *accepted* only after specific blockers were fixed and re-verified.

## Tooling

Claude Code, Codex, CLAUDE.md project instructions, Git branch and PR workflows, automated test suites, Postman, Cypress, Docker.
