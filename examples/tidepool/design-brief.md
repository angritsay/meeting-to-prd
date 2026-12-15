# Design brief: swim window

PRD: [prd.md](prd.md), Functional 1 to 6 and Design and UX
Design rules from: [tokens.json](tokens.json)

## Build now
1. Beach screen: beach picker on top, the best window card, the 12-hour strip, water temperature.
2. Beach picker: a sheet with three beaches, no search.
3. Alert: a notification 1 hour before a good window starts.

## States per screen
| Screen | Empty | Loading | Error | Success | Other |
| --- | --- | --- | --- | --- | --- |
| Beach screen | No beach picked: the picker opens on first launch | Skeleton strip, no spinner | Last forecast with its time and "May be out of date" | Best window card plus strip | No good window today: say "No good window in the next 12 hours" and show the strip |
| Beach picker | Not possible: three beaches are fixed | None | None | Picked beach has a check mark | None |
| Alert | None | None | None | "Good swim at Carcavelos from 16:00 to 18:00" | Alerts off: a one-line prompt under the card after the first good window |

## Tokens to use
- Colour: bg, surface, ink, ink-muted, swim-good, swim-ok, swim-no, accent
- Type: title, headline, body, caption
- Spacing: s, m, l
- Radius: m for cards, pill for the strip

## Reuse these components
- The system sheet, for the beach picker
- The system notification, for the alert

## Rules for this product
- Do: show the answer first ("Good swim 16:00 to 18:00"), the data under it.
- Do: label water temperature "Forecast" with its time.
- Don't: use colour alone for swim quality; every strip segment also carries a word or an icon.
- Don't: show a paywall, account prompt or map. They are out of scope.

## Done when
- [ ] Screenshots at 390 px and 1280 px for every screen and state
- [ ] Text contrast at least 4.5:1
- [ ] No colour, size or spacing outside the tokens
- [ ] Copy matches the PRD word for word
