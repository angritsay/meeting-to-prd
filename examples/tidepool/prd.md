# Tidepool swim window PRD

Sources: kickoff call, 3 Mar 2026; review call, 10 Mar 2026
Last changed: 10 Mar 2026, after the review call

## Overview
Tidepool tells an open-water swimmer whether and when their beach is good to swim in the next 12 hours. It shows one swim window per beach and alerts before a good one starts. [call 1, 3 Mar, ~03:10]

## Problem
Swimmers check four apps (tides, wind, surf, water temperature) before a swim; many skip the check and get caught by a rip or a cold current. [call 1, 3 Mar, ~01:20]

## Goals and success metrics
- Swimmers decide in one look whether to swim today. [call 1, 3 Mar, ~03:10]

| Metric | Baseline | Target | Source |
| --- | --- | --- | --- |
| Club members opening the app twice a week | 0 | 100 of 300 | [call 1, 3 Mar, ~09:05] |
| Alerts that lead to an app open | none yet | TBD | not discussed |

## Users
The 300 members of Mara's sea-swimming club in Lisbon. [call 1, 3 Mar, ~09:05]

## User stories
- As a swimmer, I want to see the best swim window at my beach today so that I don't check four apps. [call 1, 3 Mar, ~03:10]
- As a swimmer, I want an alert before a good window starts so that I can get to the beach in time. [call 1, 3 Mar, ~17:20; changed in call 2, 10 Mar, ~04:30]

## Requirements

### Functional
1. Pick one beach from a list of three: Carcavelos, Caxias, Cascais. No search. [call 1, 3 Mar, ~20:10]
2. A 12-hour strip coloured by swim quality, with the best window on top. [call 1, 3 Mar, ~12:00]
3. A window is good when the tide is within 2 hours of high, wind is under 20 km/h and waves are under 1 m. [call 1, 3 Mar, ~05:40]
4. Alert 1 hour before a good window starts. [call 2, 10 Mar, ~04:30]
5. When the forecast can't load, show the last forecast with its time and the words "May be out of date". [call 2, 10 Mar, ~11:15]
6. Show water temperature from the Copernicus marine forecast, labelled as a forecast. [call 2, 10 Mar, ~08:00]

### Non-functional
1. Tide and wind data from Open-Meteo. [call 1, 3 Mar, ~07:30]
2. Works with no account. [call 1, 3 Mar, ~29:00]

## Out of scope
- Accounts and a paywall. [call 1, 3 Mar, ~29:00]
- A map of all beaches. [call 1, 3 Mar, ~14:45]

## Design and UX
One screen per beach: the best window on top, the 12-hour strip below. Brief: [design-brief.md](design-brief.md). [call 1, 3 Mar, ~12:00]

## Technical notes
- Three beaches are hard-coded for launch. [call 1, 3 Mar, ~20:10]
- The last good forecast is cached on the device. [call 2, 10 Mar, ~11:15]

## Milestones
| Milestone | Date | Owner | Source |
| --- | --- | --- | --- |
| Design brief | 6 Mar 2026 | Ines | [call 1, 3 Mar, ~24:30] |
| TestFlight build | 20 Mar 2026 | Theo | [call 1, 3 Mar, ~24:30] |

## Open questions
- [ ] What target for alert-to-open rate? Mara can answer.
- [ ] Is "within 2 hours of high tide" right for Cascais, where the beach is sheltered? Ines will ask the club.

## Risks
| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| Water temperature forecast is off by several degrees | Medium | Label it "forecast" and show its time |
| Club members don't turn alerts on | Medium | Ask for alerts after the first good window, not on first launch |

## Changelog
| Date | Call | What changed |
| --- | --- | --- |
| 10 Mar 2026 | Review call | Alert moved from 2 hours to 1 hour before; water temperature added from Copernicus; offline state decided |
| 3 Mar 2026 | Kickoff call | First version |
