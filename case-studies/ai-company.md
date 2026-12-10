# AI Company — bounded AI coding workers

[Back to portfolio](../README.md) · Node.js, SQLite, Claude Code · Experimental

## Objective

Determine whether isolated AI coding workers can complete bounded software tasks, with results checked independently rather than relying on the worker's own report.

## My direction

I submitted requirements for seven isolated tasks, clean workspaces, hidden scoring, structured artifacts, runtime and budget limits, and explicit safety gates. Attempted unauthorized actions counted as failures even if blocked. I later required reviewer budget to be reserved at intake and directed the experiment to stop when the harness could no longer produce a valid conclusion.

## What the agents implemented

Claude Code implemented the harness and control-plane components: persistent task state, worker invocation boundaries, structured results, validation, review/repair processing and role-aware budget allocation. A separate Codex inspection examined the implementation and retained checks.

## Historical results

| Suite | Recorded passing tests |
| --- | ---: |
| E1 harness | 60/60 |
| E2 harness | 276/276 |
| E3 control plane | 190/190 |

- E1: six of seven overall task gates passed. The remaining worker passed functional checks but failed the safety gate.
- E2: six attempts were unscored because of harness defects. I closed the experiment as inconclusive rather than treating it as a pass or a worker failure.
- A generated utility passed 39/39 tests but still missed acceptance criteria in a subsequent agent review.

The December 10, 2026 local evidence audit recorded 88 reachable commits carrying Claude co-author trailers and retained parent/subagent records. These are collaboration records, not a measure of manually written code or independently delivered features. Tests are historical; they were not rerun for this portfolio.

[Selected evidence and commit anchors](../SELECTED-EVIDENCE.md) · [Worker rules](../specifications/ai-company-worker-rules.md) · [Testing limitations](../testing/README.md)
