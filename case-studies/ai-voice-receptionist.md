# AI Voice Receptionist

[← Back](../README.md) · **Flagship** · Next.js, TypeScript, FastAPI, PostgreSQL, Redis, pgvector, Alembic · *In development*

## The problem

Businesses in Saudi Arabia miss calls and lose bookings. I'm building an AI receptionist that answers real phone calls in natural Saudi Arabic and acts as a dedicated AI employee for each business.

## What it does

- Each business gets its own AI agent with its own knowledge, personality, workflows and permissions
- Voice-first: answers calls, handles interruptions, switches between Arabic and English
- Gives accurate answers from verified business data and never invents prices, hours or availability
- Performs only permitted actions and hands off to human staff when needed
- Always tells callers it's an AI

## My direction

I ran this as a phase-gated build. For each phase I wrote the product contract, the acceptance criteria and the security requirements, then had agents implement and separate agents review.

Rules I set for the agents:

- Never state a booking succeeded until the backend confirms it
- Phone callers can't be verified by voice or caller ID, so voice can share public info and transfer calls but never create or change bookings
- Bookings commit only through a signed-in chat with an explicit button press
- Never say a transfer is "connected" before there's evidence it connected
- No automatic data sharing between businesses

## Verification

Every phase went through independent acceptance and security reviews. The reviewers read the actual source and test predicates, not summaries.

Real bugs these reviews caught, which then got fixed and re-verified:

- A provider-outage fallback that could hide a successful booking behind a generic error
- A stale service ID that could produce the wrong price quote
- A customer named "Isha" being read as the prayer time *isha*
- False "date and weekday don't match" warnings when a customer mentioned two weekdays
- Booking-claim guard bypasses and tenant-boundary gaps
- Security issues around unauthenticated paid transcription, credentials in WebSocket URLs and request signing

**Result:** Phase 4 and Phase 5B were accepted after review, with **200+ automated tests** passing.

## Current status

Local acceptance complete. Next up: live Saudi voice-quality testing and phone-line integration.
