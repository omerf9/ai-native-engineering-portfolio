# ElectricBid Pro: AI Proposal Drafting

[← Back](../README.md) · **Client work (WIL placement)** · Node.js, Supabase, LLM API · July – September 2026

## The problem

ElectricBid Pro is an electrical estimating suite for a trades company. Estimators write customer proposals by hand. My ticket was a spike: prove whether an LLM can draft proposals from bid data without inventing scope.

## What I built

- A proposal generator with versioned prompts (four iterations)
- A structured output validator that checks every draft against the approved library of assumptions and exclusions
- A CLI runner that saves every run as an artifact for comparison
- Written spike notes with findings and recommendations

## Validator checks

- Text copied from the approved library must cite its source ID
- Every cited item must actually appear in the output
- Unapproved assumption or exclusion text is rejected
- The internal review notes field can't be empty

I checked the validator against a known-bad run (it flagged exactly the three known violations) and a known-good response (no errors).

## Findings from live runs

- **Relevance filtering held up:** 0 false citations against a deliberately tricky library of 8 items
- **Gap disclosure leaked:** the model kept putting gaps into customer-facing text instead of the review field. This was consistent across bids, so it needs a code-level fix, not just better prompts.
- **Prompt fixes didn't transfer:** a fix that worked on one bid didn't fully carry over to new bids
- Six live runs cost about **$0.001 in total**

## Engineering fixes

- Removed an import-time file read that would have crashed the module inside an API route
- Made the runner save the output before reporting errors, so failed runs are never lost

## Outcome

The pull request was reviewed and **merged by the employer**, and my spike notes became the basis for the follow-on work. Across the placement I contributed **6 pull requests and 33 automated tests** to a team suite with **97/97 passing**.
