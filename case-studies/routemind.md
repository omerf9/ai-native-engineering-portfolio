# RouteMind

[← Back](../README.md) · TypeScript, Next.js, Supabase, FastAPI, Google OR-Tools, OSRM · Built with Codex

## The problem

The shortest route isn't the one a courier can actually finish. Businesses have receiving hours, apartments take longer, and rural stops need grouping.

## My direction

I turned real courier needs into solver requirements:

- Business receiving and closing windows
- Service-time estimates per stop (apartments take longer)
- Review of low-confidence addresses
- Rural clustering and backtracking penalties
- Manual corrections that adjust future routes

Route optimization is deliberately separate from navigation. RouteMind plans the route, then hands off to Google Maps.

## What was built

- Mobile-first PWA: Next.js, TypeScript, Supabase with row-level security
- Optimization service in Python using Google OR-Tools
- Road distances from OSRM and OpenStreetMap, so no paid map APIs
- Fractional matrix inputs converted correctly at the solver boundary

## Verification

**54 automated tests passing** (35 frontend, 17 Python, 2 rendered-HTML) and a clean TypeScript build. When I found broken user flows, I stopped further rebuilding and required an audit first.

## Next steps

Database tests, persistence and end-to-end flows.
