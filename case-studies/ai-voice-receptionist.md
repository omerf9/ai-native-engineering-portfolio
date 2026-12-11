# AI Voice Receptionist

[Back to portfolio](../README.md) · Next.js, TypeScript, FastAPI, PostgreSQL, Redis, pgvector · In development

## Goal

A customizable AI phone receptionist for Saudi businesses. Each business gets its own agent with its own knowledge, natural Saudi Arabic conversation, permitted actions and a human fallback.

## My direction

Phase-gated development: each phase has explicit acceptance criteria and must pass independent review before the next phase is authorized.

Rules I set:

- Never report a booking as successful until the backend confirms it
- Voice callers get public information and transfer attempts only. Booking changes need explicit confirmation in the signed-in chat.
- Strict tenant boundaries between businesses
- Always disclose that the caller is talking to an AI

## Verification

Independent reviews read the actual source and test assertions. Bugs they caught and I had fixed:

- A provider-outage fallback that could hide a successful booking
- A stale service ID that could produce the wrong price quote
- A customer named "Isha" being read as the prayer time *isha*
- Booking-claim guard bypasses and tenant-boundary gaps

**Phase 5B: 206 offline tests passing.**

## Next steps

Live Saudi Arabic voice testing, interruption handling on real calls, and phone-line integration. A 44-case scenario catalogue is ready for this.

[Product rules and mic test](../specifications/voice-receptionist-acceptance.md)
