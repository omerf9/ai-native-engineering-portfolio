# Voice receptionist: product rules and proposed acceptance test

[Back to specifications](README.md)

These are summarized product requirements and planned tests, not proof of live voice capability.

## Product rules

- Ground answers in verified business data; do not invent prices, availability or policies.
- Report booking success only after authoritative backend confirmation.
- Do not authorize booking changes on voice alone; use the supported signed-in confirmation workflow.
- Do not claim a transfer connected without evidence.
- Keep business data separated and disclose that the caller is speaking to AI.

## Proposed mic test

Use a fictional business and evaluate Saudi Arabic greeting/disclosure, interruption handling, follow-up context, factual accuracy and a permitted next step when the caller requests a booking.

The 44-case synthetic catalogue includes additional dialect, noise, consent and failure scenarios. It is a test catalogue, not a fully passed suite. Live microphone/telephone validation remains outstanding.
