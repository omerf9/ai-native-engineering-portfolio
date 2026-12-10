# RouteMind: requirements

[Back to specifications](README.md)

Retrospective summary of the submitted courier specification. Requirements are not claims that every feature was completed.

| Requirement | Detail |
| --- | --- |
| Receiving windows | Respect business receiving and closing hours |
| Service time | Allow for different stop types and service delays |
| Rural grouping | Group rural stops and reduce backtracking |
| Priority | Account for time-sensitive deliveries |
| Address confidence | Flag uncertain locations for human review |
| Corrections | Preserve manual correction and preference feedback |

Use OSRM/OpenStreetMap and a separate mathematical optimizer based on OR-Tools. Keep route planning distinct from turn-by-turn navigation. Require phased validation and approval before publishing changes.

[Case study and known gaps](../case-studies/routemind.md)
