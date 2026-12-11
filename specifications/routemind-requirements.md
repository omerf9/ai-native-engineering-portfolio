# RouteMind: requirements

[Back to specifications](README.md)

| Requirement | Detail |
| --- | --- |
| Receiving windows | Respect business receiving and closing hours |
| Service time | Allow for different stop types and delays |
| Rural grouping | Group rural stops and reduce backtracking |
| Priority | Time-sensitive deliveries go first |
| Address confidence | Flag uncertain locations for human review |
| Corrections | Learn from manual corrections and preferences |

**Technical:** OSRM and OpenStreetMap for routing data, a separate OR-Tools optimizer, route planning kept separate from navigation, and phased validation with approval before publishing changes.

[Case study](../case-studies/routemind.md)
