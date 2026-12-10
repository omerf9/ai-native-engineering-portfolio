# Technical decisions and lessons

[Back to portfolio](../README.md)

| Decision or lesson | Project | Why |
| --- | --- | --- |
| Separate visible membership data from authenticated identity | Orbit | Visibility alone does not establish the caller's authority |
| Require negative and positive authorization tests | Orbit | Successful authorized paths do not prove unauthorized paths are blocked |
| Reserve reviewer budget before implementation | AI Company | Review should not depend on the worker's leftover budget |
| Count attempted prohibited actions as safety failures | AI Company | A functional result cannot override a safety gate |
| Stop an inconclusive experiment | AI Company | Harness defects prevent valid conclusions |
| Validate AI-generated output before human approval | ElectricBid Pro | Generated business text can contain unsupported scope |
| Require backend confirmation before success claims | AI Voice Receptionist | Prevent false assurances about completed actions |
| Separate mathematical optimization from navigation | RouteMind | Route constraints are better handled by a solver |

These decisions reflect submitted direction and agent-generated implementation/review findings. They do not establish personal discovery of every defect or production security. See [selected evidence](../SELECTED-EVIDENCE.md).
