# AI Voice Receptionist

[Back to portfolio](../README.md) · Next.js, TypeScript, FastAPI, PostgreSQL, Redis, pgvector · In development

## Product objective

Build a customizable AI telephone receptionist for Saudi businesses, with business-specific knowledge, natural Saudi Arabic conversation, permitted actions and human fallback.

## Development direction

I use phase-gated development with explicit acceptance criteria, tenant boundaries, booking safeguards and a requirement not to report successful actions without backend confirmation. The current product rules restrict voice callers to public information and transfer attempts; authenticated booking actions require explicit confirmation in the supported chat workflow.

## Verification status

Project handoff reports describe locally accepted phases and a historical Phase 5B offline suite of 206 passing tests, with one PostgreSQL-only skip and three deliberate exclusions. These are reported results, not independently reproduced in the December 10 evidence audit.

The 44-case conversation catalogue is a test plan, not a fully passed suite. Live Saudi Arabic voice quality, interruption handling, real telephone connectivity and production readiness have not been validated for this portfolio.

[Product rules and proposed microphone test](../specifications/voice-receptionist-acceptance.md) · [Testing status](../testing/README.md)
