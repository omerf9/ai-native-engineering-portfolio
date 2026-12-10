# RouteMind: requirements

[← Specifications](README.md)

## Product boundary

RouteMind optimizes a courier's daily route. It's **not** a navigation app: no turn-by-turn, live tracking, payments or fleet management. Navigation hands off to Google Maps through standard map URLs.

## Optimize for the route a courier can actually finish

| Requirement | Detail |
| --- | --- |
| Receiving windows | Respect business receiving and closing hours |
| Service time | Apartments and large drops take longer than a house |
| Rural grouping | Cluster rural stops to avoid long empty drives |
| Backtracking | Penalize routes that double back |
| Priority stops | Time-sensitive deliveries go first |
| Address confidence | Low-confidence geocodes get flagged for review |
| Learning | Manual route corrections adjust simple preference weights. The routing engine is never an LLM. |

## Technical constraints

- Free and open-source map services only (OSRM, OpenStreetMap). No paid Google Maps or Mapbox APIs in the core app.
- Optimization runs in a separate Python service using Google OR-Tools.
- Build in 5 phases. After each phase: lint, typecheck, test, fix, summarize, and list limitations.
- No commits to GitHub unless I explicitly approve them.
