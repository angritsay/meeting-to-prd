# Handoff: Tidepool swim window

Goal: swimmers in Mara's club decide in one look whether to swim today.
Written: 11 Mar 2026, by the Claude session that wrote the PRD and brief

## State
- Done: PRD updated after the review call; design brief for the beach screen, picker and alert.
- In progress: Theo is building the beach screen.
- Not started: the alert, the offline cache.

## Where things are
| Path or link | What it is |
| --- | --- |
| prd.md | The PRD, as of the review call on 10 Mar |
| impact.md | What the review call changed, line by line |
| design-brief.md | What to build now, states, tokens, checks |
| tokens.json | Colours, type, spacing and radius |

## How to run or rebuild
```
# Rebuild the PRD from both calls in Claude Code:
#   "Make a PRD from the Tidepool kickoff call on 3 March", then
#   "What does the 10 March review call change?" and "apply".
```

## Decisions
| Date | Who | Decision |
| --- | --- | --- |
| 10 Mar 2026 | Mara | Alert 1 hour before a good window |
| 10 Mar 2026 | Mara, Theo, Ines | Offline: last forecast with its time and "May be out of date" |
| 3 Mar 2026 | Mara | No accounts and no paywall at launch |

## Open questions
- Paywall at launch: Mara floated 2 euros a month on 10 Mar. Mara decides.
- Tide rule for sheltered Cascais. Ines asks the club.

## Don't touch
- The Out of scope section of the PRD, until Mara decides on the paywall.

## Secrets
Never written here. Tidepool has none yet: Open-Meteo and Copernicus need no key.

## Next three steps
1. Theo: beach screen with the skeleton and error states.
2. Ines: ask the club about Cascais.
3. Mara: decide on the paywall before TestFlight on 20 Mar.
