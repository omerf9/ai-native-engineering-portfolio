# Orbit

[← Back](../README.md) · **Flagship** · TypeScript, Next.js, Expo, Supabase

## The problem

Orbit is a digital loyalty-card platform: businesses issue cards and customers collect stamps on their phones. Before adding features, I wanted its authorization model to be solid.

## My direction

- Audit the baseline before changing anything
- Keep architecture, implementation, testing and security review as separate roles
- Approve one remediation at a time
- Require negative cases (unauthorized users blocked), positive cases (authorized users still succeed) and a written report of remaining risk
- My instruction to the agents: *"Do not approve based solely on the new tests."*

## What the agents built

The audit found an authorization issue. Claude Code implemented the approved fix along with targeted regression tests.

## Verification

Separate tester and security-reviewer agents examined the change:

- **53 unit tests passing**
- **11 new regression cases**
- Lint and type checks passing

## Next steps

Run the database-level assertions against a live Supabase instance, and fix the web and mobile build environment.
