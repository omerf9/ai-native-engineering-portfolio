# RouteMind

[Back to portfolio](../README.md) · TypeScript, Next.js, Supabase, FastAPI, OR-Tools, OSRM · Built with Codex · Prototype

## Problem

The shortest route isn't the one a courier can actually finish. I turned real courier constraints into requirements: receiving windows, service times, rural grouping, backtracking, address confidence and manual corrections.

## Design

- Mathematical optimization with Google OR-Tools, not an LLM
- Navigation handed off to a maps app
- Free routing data from OSRM and OpenStreetMap

## What was built

A Python/FastAPI optimizer service and a web PWA, with fractional matrix inputs converted correctly at the solver boundary and separate time and priority dimensions.

## Verification

54 tests passing (35 frontend, 17 Python, 2 rendered-HTML), plus lint, type and build checks. When I found broken upload and confirmation flows, I stopped rebuilding and required an audit first.

## Next steps

Authorization, persistence, end-to-end flows and database tests.

[Requirements](../specifications/routemind-requirements.md)
