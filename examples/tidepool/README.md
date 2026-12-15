# Tidepool: a full run

Tidepool is a made-up iPhone app for open-water swimmers. It tells you when your beach is safe and pleasant to swim: tide, wind, waves and water temperature in one "swim window". The people and calls here are invented.

| Step | File | Made with |
| --- | --- | --- |
| 1. Kickoff call | [call-1-kickoff.md](call-1-kickoff.md) | A recorded call (here: notes with timestamps) |
| 2. PRD | [prd.md](prd.md) | `prd-from-call` on call 1, then `prd-impact` applied after call 2 |
| 3. Review call | [call-2-review.md](call-2-review.md) | A second recorded call a week later |
| 4. Impact note | [impact.md](impact.md) | `prd-impact` on call 2 against the PRD |
| 5. Design brief | [design-brief.md](design-brief.md) | `design-brief` on the PRD plus [tokens.json](tokens.json) |
| 6. Handoff | [HANDOFF.md](HANDOFF.md) | `handoff` at the end of the session |

`prd.md` and `design-brief.md` are shown as they stand after the review call: the impact note was applied, then the brief was rebuilt. The PRD changelog shows both calls, and `impact.md` quotes the lines that changed.

## The prompts used

1. "Make a PRD from the Tidepool kickoff call on 3 March."
2. "We had the review call on 10 March. What does it change in the PRD?" Then: "apply".
3. "Write the design brief for the swim window screen and the alert. Use tokens.json."
4. "Write the handoff."
