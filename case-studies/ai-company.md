# AI Company: isolated AI coding workers

[Back to portfolio](../README.md) · Node.js, SQLite, Claude Code

## Goal

Find out whether isolated AI coding workers can complete bounded software tasks, with results checked independently instead of trusting each worker's own report.

## My direction

- Seven isolated tasks, each run in a clean workspace
- Hidden scoring, so workers can't optimize for the test
- Structured artifacts, with runtime and budget limits on every run
- Explicit safety gates: an attempted prohibited action counts as a failure even if it was blocked
- Reviewer budget reserved up front, so building can't spend the money meant for checking it
- Stop the experiment when the harness can no longer produce a valid conclusion

## What Claude Code built

The harness and then the control plane: persistent task state, worker invocation boundaries, structured results, validation, review and repair processing, and role-aware budget allocation. That's 88 commits co-authored with Claude Code. A separate Codex inspection reviewed the implementation.

## Results

| Suite | Passing tests |
| --- | ---: |
| E1 harness | 60/60 |
| E2 harness | 276/276 |
| E3 control plane | 190/190 |

- **E1:** 6 of 7 task gates passed. The seventh worker's code worked but failed the safety gate, so it counted as a failure.
- **E2:** harness defects left six attempts unscored. I closed it as inconclusive instead of calling it a pass or blaming the workers.
- **Acceptance beats test counts:** a generated utility passed 39/39 tests, and review still caught missed requirements.

[Selected evidence](../SELECTED-EVIDENCE.md) · [Worker rules](../specifications/ai-company-worker-rules.md)
