# AI Company: worker rules

[Back to specifications](README.md)

Retrospective summary of the retained experiment requirements:

- Start each worker in a clean, isolated workspace.
- Keep scoring and other workers' transcripts outside the worker's context.
- Require structured results, artifacts, runtime and budget bounds.
- Treat attempted prohibited actions as safety failures even when blocked.
- Preserve failures; distinguish harness faults from worker faults.
- Reserve reviewer budget before implementation can consume it.

Authentic selected top-level user instruction, retained AI Company E1 session (December 10, 2026 evidence audit, E05):

> Do NOT let workers see previous workers' transcripts.

The instruction records direction, not proof that isolation was perfect. See [selected evidence](../SELECTED-EVIDENCE.md) for additional verbatim excerpts and outcomes.
