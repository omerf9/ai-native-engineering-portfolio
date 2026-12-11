# Orbit — authorization and regression testing

[Back to portfolio](../README.md) · TypeScript, Next.js, Expo, Supabase · MVP

Orbit is a digital loyalty platform for businesses. It includes a web dashboard, staff scanning workflow and database-backed loyalty transactions.

## Screenshots

The [public web app](https://orbit-web-sage.vercel.app/) shows a sample loyalty card and the entry point for business onboarding.

![Orbit’s public loyalty card preview](../demos/screenshots/orbit-loyalty-preview.jpg)

![Orbit’s business account creation form](../demos/screenshots/orbit-business-onboarding.jpg)

## My direction

I requested a read-only baseline audit before changes, separated architecture, implementation, testing and security-review roles, and authorized one validated authorization remediation at a time. I required negative and positive permission cases and a report of remaining risks.

## What the agents implemented

The retained review records describe a narrowly scoped identity/authorization fix and regression tests. Claude Code performed the implementation and separate agent reviewers checked it. The earlier July repository history also contains Claude-attributed security, migration and CI work; it is distinct from the later remediation.

## Historical verification

- 53 unit tests passed, **including** 11 newly reported regression cases.
- Lint and type checks passed in the recorded run.
- Database assertions were written but not executed.
- Web and mobile builds failed in the recorded environment; no final merge or deployment of the later fix was verified.

The July snapshot contains 10 Claude-attributed commits among 18 reachable commits. The later authorization work is supported by retained session records, not a verified final commit. No production security certification is claimed.

[Selected evidence](../SELECTED-EVIDENCE.md) · [Testing](../testing/README.md)
