---
name: prd-impact
description: Check a new call against an existing PRD and list exactly what it changes, section by section, with the old text, the new text and the moment in the call. Use when someone says "what does today's call change", "update the PRD after this meeting", or "does this contradict the spec".
---

# What a new call changes in the PRD

A PRD rots one call at a time. This skill finds the drift before it becomes a bug.

## Steps

1. **Read the current PRD** (file, Notion page or paste) and the new call (Granola connector or paste; search the transcript for specifics, as in `prd-from-call`).
2. **Look for four kinds of change.**
   - *Changed decision:* the call reverses or narrows something the PRD states.
   - *New requirement:* something decided that the PRD doesn't cover.
   - *Answered question:* an Open question now has an answer.
   - *Conflict:* the call contradicts the PRD and nobody resolved it. Don't pick a side; flag it.
3. **Fill `templates/impact.md`.** One row per change: section, before (quoted exactly from the PRD), after, why, source `[call, date, ~mm:ss]`.
4. **If nothing changes,** say so in one line: "No changes: the call confirms sections X and Y."
5. **Apply only on a yes.** Show the impact note first. After the user agrees, edit the PRD (or the Notion page) and add a line to its changelog: date, call, what changed.

## Never

- Rewrite sections the call didn't touch.
- Treat a floated idea as a changed decision.
- Resolve a conflict yourself.

## Self-check

- [ ] Each "before" is an exact quote from the current PRD.
- [ ] Each row has a source in the new call.
- [ ] Conflicts are listed separately and left open.
