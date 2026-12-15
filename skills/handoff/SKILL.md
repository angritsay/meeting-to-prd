---
name: handoff
description: Write a HANDOFF.md so a fresh Claude session, or a person, can pick up the work where this one stopped, without reading the whole history. Use when a session is ending, context is running out, work moves to another session or person, or someone says "write a handoff".
---

# Handoff

The next session knows nothing. Write for it.

## Steps

1. **Fill `templates/handoff.md`:**
   - *Goal* in one sentence, in the user's words.
   - *State:* done, in progress, not started. One line each.
   - *Where things are:* a table of path or link, and what it is.
   - *How to run or rebuild:* exact commands, copy-paste ready.
   - *Decisions:* date, who decided, what. Only decisions the user made or confirmed.
   - *Open questions* and who can answer them.
   - *Don't touch:* files, branches or settings the next session must leave alone, and why.
   - *Next three steps,* in order.
2. **Secrets.** Never write a key, token or password into the handoff. Write where it lives ("Worker secret ANTHROPIC_API_KEY, set in the dashboard").
3. **Big files.** If the work includes media or builds over 100 MB, pack them into split archives under 100 MB each (`zip -s 95m`), list the parts with their SHA-256, and write the command that joins them.
4. **Put it where the next session will look:** the repo root or the folder of the work, named `HANDOFF.md`.

## Self-check

- [ ] A stranger could run the next step from this file alone.
- [ ] No secrets, only where they live.
- [ ] Every decision has a date and a person.
