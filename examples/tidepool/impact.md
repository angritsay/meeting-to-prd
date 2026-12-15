# What the review call (10 Mar 2026) changes in the Tidepool swim window PRD

Summary: three changes (alert timing, water temperature, offline state) and one open conflict about a paywall at launch.

## Changes

| Section | Kind | Before (exact quote) | After | Why | Source |
| --- | --- | --- | --- | --- | --- |
| Functional 4 | changed decision | "Alert 2 hours before a good window starts." | "Alert 1 hour before a good window starts." | Club members forget a two-hour alert | [call 2, 10 Mar, ~04:30] |
| Functional 6 | answered question | Open question: "Where does water temperature come from?" | "Show water temperature from the Copernicus marine forecast, labelled as a forecast." | Theo found a free source | [call 2, 10 Mar, ~08:00] |
| Functional 5 | answered question | Open question: "What does the app show when the forecast can't load?" | "Show the last forecast with its time and the words 'May be out of date'." | Agreed by all three | [call 2, 10 Mar, ~11:15] |
| Technical notes | new requirement | none | "The last good forecast is cached on the device." | Needed for the offline state | [call 2, 10 Mar, ~11:15] |
| Open questions | new question | none | "Is 'within 2 hours of high tide' right for Cascais?" | Its beach is sheltered | [call 2, 10 Mar, ~19:30] |

## Conflicts left open

- The call floats "2 euros a month from day one" vs the PRD's "Accounts and a paywall" in Out of scope. Who decides: Mara. Nothing changes until she does.

## Apply?

Reply "apply" and I'll update the PRD and add a changelog line.
