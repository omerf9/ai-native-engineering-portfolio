# Orbit: authorization and regression testing

[Back to portfolio](../README.md) · TypeScript, Next.js, Expo, Supabase · [Live app](https://orbit-web-sage.vercel.app/)

Orbit is a digital loyalty platform for businesses, with a web dashboard, a staff scanning workflow and database-backed loyalty transactions.

![Orbit loyalty card preview](../demos/screenshots/orbit-loyalty-preview.jpg)

![Orbit business onboarding](../demos/screenshots/orbit-business-onboarding.jpg)

## My direction

- A read-only baseline audit before any change
- Architecture, implementation, testing and security review as separate roles
- One validated authorization finding fixed at a time
- Both negative cases (unauthorized users blocked) and positive cases (authorized users still succeed), plus a written report of remaining risk

## What Claude Code built

A scoped identity and authorization fix with regression tests, checked by separate tester and security-reviewer agents. Earlier July work also included security hardening, migrations and CI.

## Verification

- 53 unit tests passing, including 11 new regression cases
- Type checks (7/7) and lint (2/2) passing

## Next steps

Run the database-level assertions against live Supabase, and fix the web and mobile build environment.
