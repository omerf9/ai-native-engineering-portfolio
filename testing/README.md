# Testing

[← Back](../README.md)

I don't trust AI-generated code until it's been checked. Here's how I validate it, and what the results were.

## How I validate agent output

- **Separate reviewer:** the agent that writes the code doesn't approve it
- **Negative cases required:** unauthorized access blocked, invalid input rejected, failures handled
- **Read the predicates:** I check what a test actually asserts, not just that it's green
- **Requirements over counts:** a suite can pass and still miss the spec. A generated utility passed 39/39 tests and still failed acceptance review.
- **Regression tests with every fix:** each bug a reviewer catches gets a test so it can't come back

## Results by project

| Project | Tests | Scope |
| --- | --- | --- |
| AI Voice Receptionist | 200+ passing | Backend, booking safeguards, tenant isolation, security, Arabic language handling |
| AI Company | 60/60, 276/276, 190/190 | Experiment harness E1, E2, E3 |
| ElectricBid Pro | 33 contributed, 97/97 team suite | Proposal drafting, API, output validation |
| RouteMind | 54 passing | 35 frontend, 17 Python, 2 rendered-HTML |
| Orbit | 53 unit + 11 new regression | Authorization remediation |
| Portfolio "Ask O" | 8 passing | Chat handler |

## Review in practice

On the AI Voice Receptionist, the Phase 5 acceptance review grew the suite from 150 to 157 passing tests across four rounds. Each round closed specific blockers the reviewer found, like booking-claim guard bypasses and tenant-boundary gaps, until the phase was accepted.
