# Technical decisions

[← Back](../README.md)

Decisions I made across projects, and why.

| Decision | Project | Why |
| --- | --- | --- |
| Voice channel can't create or change bookings | AI Voice Receptionist | Phone callers can't be reliably verified. Only signed-in chat with an explicit button commits a booking. |
| Report success only after the backend confirms | AI Voice Receptionist | The AI must never tell a customer something happened when it didn't |
| Authoritative results take priority over outage fallbacks | AI Voice Receptionist | A provider outage was hiding successful bookings behind a generic error |
| Reserve reviewer budget before implementation | AI Company | Implementation can't consume the budget meant for verifying it |
| Close E2 as inconclusive, not pass or fail | AI Company | The harness was broken, not the workers. Honest attribution. |
| Validate LLM output against an approved library with ID citations | ElectricBid Pro | Proposals go to real customers, so invented scope isn't acceptable |
| Remove an import-time file read from the generator | ElectricBid Pro | It would crash the module when loaded inside an API route |
| Optimization separate from navigation | RouteMind | Do one thing well and hand off to Google Maps |
| OSRM and OpenStreetMap instead of paid map APIs | RouteMind | Keeps the core app free to run |
| OR-Tools in its own Python service | RouteMind | Best solver for the job, isolated from the web app |
| Direct Postgres connection (port 5432) instead of the session pooler (6543) | CodeAtlas V2 | Fixed prepared-statement conflicts with PgBouncer |
| Pin Python 3.11 and Pydantic 1.10.13 | All FastAPI backends | Stopped recurring build failures on Render |
| `projects.json` as single source of truth | Portfolio | The site and the AI assistant can never disagree |
| Silence detection before sending audio | Lecture Companion | Cuts speech-to-text API costs when nobody's talking |
| Text-only dry run before paid video rendering | Storytelling automation | Catch problems before spending money |
