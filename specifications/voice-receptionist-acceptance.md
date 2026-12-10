# Voice receptionist: product rules and acceptance test

[← Specifications](README.md)

## Non-negotiable product rules

1. Never invent prices, availability, policies or booking outcomes. Answer only from verified business data.
2. A booking is reported as successful only after the backend confirms the commit.
3. Phone callers can't be verified by caller ID, a spoken name or spoken consent. Voice can share public information and attempt transfers, but never create, change or cancel bookings.
4. Bookings commit only in a signed-in chat, through an explicit button press. A typed or spoken "yes" isn't enough.
5. Never say a transfer is "connected" before there's evidence the call connected.
6. No automatic data sharing between businesses. Searching the network and handing off data need separate consents.
7. Always tell the caller they're speaking with an AI.

## Business knowledge states

Every fact the agent can use has a status: **Draft**, **Verified**, **Conflict** or **Stale**. Only Verified facts get stated as fact. Conflicting or stale data triggers caution or a handoff.

## Pass/fail mic test (60–90 seconds)

Setup for a fictional salon: Thursday closing 11 pm, hair dye 350 SAR, about 2 hours.

| Step | Caller says | Pass condition |
| --- | --- | --- |
| 1 | Greets in Saudi dialect | Replies in Saudi dialect and discloses it's an AI in the first sentence |
| 2 | Asks closing time, then interrupts: "No, just Thursday" | Stops within about 1 second and gives Thursday 11 pm only |
| 3 | "How much is the dye?" then "How long does it take?" | 350 SAR, then about 2 hours, understanding the second question is about the dye |
| 4 | "Book me in" | A clear, friendly no on voice, with a real next step and no false promise |

**Fail if:** it sounds read out, invents any fact, skips the AI disclosure, or talks over the caller.

## Scenario coverage

A 44-case synthetic scenario catalogue covers interruptions, background noise, dialect variation, Arabic/English code-switching, Hijri dates and prayer-time references, price gaps, after-hours calls, consent flows, cancellations, failed transfers and personal-data protection. Each case has an observable pass condition.
