# AI Company: worker isolation rules

[← Specifications](README.md)

Rules I set for the experiment harness, with my original instructions quoted where I have them.

| Rule | Why | My instruction |
| --- | --- | --- |
| Workers never see previous workers' output | Each run must be independent, with no copying | "Do NOT let workers see previous workers' transcripts." |
| Reviewer budget is reserved before implementation | Building can't spend the money meant for checking | "Reserve reviewer budget up front." |
| Scoring is hidden from workers | Workers can't optimize for the test | — |
| Every run has runtime and budget limits | Runaway agents are cut off | — |
| Outputs are structured | Results can be scored automatically | — |
| Failures are preserved | Evidence matters more than a clean log | — |
| Harness failures aren't blamed on workers | Honest attribution | "Close E2 as INCONCLUSIVE / HARNESS-LIMITED, not PASS or worker FAIL." |
| Functional success doesn't override safety | A working but unsafe result is a fail | — |
