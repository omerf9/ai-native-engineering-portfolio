# AI Company

[← Back](../README.md) · **Flagship** · Node.js, SQLite, Claude Code

## The problem

Can isolated AI coding workers complete bounded software tasks, with results checked independently instead of trusting each worker's report of its own work?

## My direction

- Every worker starts in a clean workspace and can't see earlier workers' transcripts
- Scoring is hidden from workers, so they can't optimize for the test
- Structured outputs, with runtime and budget limits on every run
- Reviewer budget is reserved before implementation starts, so building can never spend the money meant for checking it
- Failures are kept as evidence, not cleaned up

## What the agents built

Claude Code built the experiment harness and then the control plane:

- SQLite-backed job queue
- Isolated workers
- Structured result records
- Validation gates and automatic repair
- Review-budget allocation with regression tests, without raising the project's total cost cap

## Results

| Experiment | Harness tests |
| --- | --- |
| E1 | 60/60 |
| E2 | 276/276 |
| E3 | 190/190 |

- **E1:** 6 of 7 runs passed overall. One worker produced working code but failed the safety check, and I counted it as a failure. Working isn't the same as acceptable.
- **E2:** harness defects left six attempts unscored. I closed it as *inconclusive, harness-limited* instead of calling it a pass or blaming the workers.
- An independent Codex review found that a generated utility passing 39/39 tests still missed its acceptance criteria. That finding is why I accept against requirements, not test counts.

## What it shows

Building a system that tests AI agents, and making honest calls about the results.
