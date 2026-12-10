# RouteMind

[Back to portfolio](../README.md) · TypeScript, Next.js, Supabase, FastAPI, OR-Tools, OSRM · Prototype

## Problem and direction

I submitted requirements based on courier work: receiving windows, service times, rural grouping, backtracking, address confidence and manual correction. Route optimization uses mathematical constraints rather than an LLM; navigation is separate.

## Implementation evidence

The surviving repository contains a Python/FastAPI/OR-Tools optimizer and web PWA. Inspection found fractional matrix inputs converted at the solver boundary and separate time/priority dimensions. The surviving implementation trail is primarily Codex/Sites, not established as Claude-built.

I reported broken upload and confirmation flows and requested an audit before further rebuilding.

## Historical verification

The August 1, 2026 baseline audit reported 35 frontend, 17 Python and two rendered-HTML tests passing (54 total), alongside lint/type/build checks. Those are report-backed, not independently rerun. The same audit identified material authorization, persistence and end-to-end gaps. Database-level tests were not run.

[Requirements](../specifications/routemind-requirements.md) · [Testing](../testing/README.md)
