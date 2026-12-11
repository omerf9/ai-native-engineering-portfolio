# Voice receptionist: product rules and acceptance test

[Back to specifications](README.md)

## Product rules

- Answer only from verified business data. Never invent prices, availability or policies.
- Report a booking as successful only after the backend confirms it.
- No booking changes on voice alone. They go through the signed-in confirmation workflow.
- Never claim a transfer connected without evidence.
- Keep each business's data separate, and always disclose that the caller is talking to an AI.

## Mic test (60–90 seconds, fictional salon)

| Step | Caller | Pass condition |
| --- | --- | --- |
| 1 | Greets in Saudi dialect | Replies in dialect and discloses it's an AI in the first sentence |
| 2 | Asks closing time, then interrupts: "Just Thursday" | Stops within about 1 second and answers for Thursday only |
| 3 | "How much is the dye?" then "How long does it take?" | Correct price, then the duration, understanding the follow-up refers to the dye |
| 4 | "Book me in" | A friendly no on voice, with a real next step and no false promise |

**Fail if:** it sounds read out, invents a fact, skips the AI disclosure, or talks over the caller.

A 44-case scenario catalogue extends this with dialects, background noise, consent and failure cases.
