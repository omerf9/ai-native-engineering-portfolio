# Technical decisions

[Back to portfolio](../README.md)

| Decision | Project | Why |
| --- | --- | --- |
| Separate visible membership data from authenticated identity | Orbit | Being able to see data doesn't prove the caller is allowed to act on it |
| Require both negative and positive authorization tests | Orbit | Authorized paths working doesn't prove unauthorized paths are blocked |
| Reserve reviewer budget before implementation | AI Company | Review shouldn't depend on whatever budget the worker leaves over |
| Count attempted prohibited actions as safety failures | AI Company | Working code can't override a safety gate |
| Close a broken-harness experiment as inconclusive | AI Company | A defective harness can't support a pass or a fail |
| Validate AI output before human approval | ElectricBid Pro | Generated business text can include scope nobody approved |
| Report success only after backend confirmation | AI Voice Receptionist | The AI must never tell a customer something happened when it didn't |
| Authoritative results take priority over outage fallbacks | AI Voice Receptionist | An outage fallback was hiding successful bookings |
| Separate optimization from navigation | RouteMind | Route constraints are a solver problem |
| Direct Postgres connection instead of the session pooler | CodeAtlas V2 | Fixed prepared-statement conflicts with PgBouncer |
| Pin Python 3.11 and Pydantic 1.10.13 | All FastAPI backends | Stopped recurring deploy build failures |
