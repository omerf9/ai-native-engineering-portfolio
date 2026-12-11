# Testing

[Back to portfolio](../README.md)

I don't trust AI-generated code until it's been checked.

## How I validate agent output

- **Separate reviewer:** the agent that writes the code doesn't approve it
- **Negative cases required:** unauthorized access blocked, bad input rejected, failures handled
- **Read the assertions:** check what a test actually asserts, not just that it's green
- **Requirements over counts:** a utility passed 39/39 tests and review still caught missed requirements
- **Every caught bug gets a regression test**

## Results

| Project | Result |
| --- | --- |
| AI Voice Receptionist | 206 offline tests passing (Phase 5B) |
| AI Company | 60/60 (E1), 276/276 (E2), 190/190 (E3) |
| Orbit | 53 unit tests including 11 new regression cases; type checks 7/7; lint 2/2 |
| ElectricBid Pro | 33 tests contributed to a 97/97 team suite |
| RouteMind | 54 passing (35 frontend, 17 Python, 2 rendered-HTML) |
