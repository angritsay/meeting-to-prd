---
name: prd-from-call
description: Turn one or more recorded calls into a PRD from the user's template, with the call behind every requirement and a list of open questions. Use when someone says "write the PRD from this call", "spec this meeting", "turn the call into requirements", or pastes a transcript and asks for a spec.
---

# PRD from a call

The PRD is only as good as what was actually said. Your job is to separate what was decided from what was floated, and to show where each line came from.

## Steps

1. **Find the call.**
   - With the Granola connector: find it by title, date or participant, read its notes for the shape of the conversation, then search the transcript for the specifics (numbers, owners, dates, reasons). Notes are summaries and drop details; the transcript is the record.
   - Without a connector: ask for the transcript or notes to be pasted. Ask once.
2. **Get the template.** Use the user's template if they point to one (a file, a Notion page, a pasted block). Otherwise use `templates/prd.md` from this repo. Keep its headings and their order.
3. **Sort what was said into three piles.**
   - *Decided:* someone agreed, committed or said "we will". These become requirements.
   - *Floated:* "maybe", "could", "what if". These go to Open questions, never to requirements.
   - *Context:* background, the problem, who the users are. This fills Overview, Problem and Users.
4. **Fill the template.** End each requirement, metric and milestone with its source in brackets: `[call name, date, ~mm:ss]`.
5. **Numbers.** Use only numbers said in the call or given by the user. A target nobody named is `TBD`, not a guess.
6. **Owners.** Name an owner only if that person took the task in the call. Otherwise leave the owner empty.
7. **Open questions.** List everything that blocks building and wasn't answered: missing numbers, unowned tasks, floated ideas, contradictions between calls.
8. **Deliver.** Return the PRD as markdown. If the Notion connector is available and the user asked for Notion, show the PRD first, then create or update the page.

## Never

- Quote someone in quotation marks unless the words are verbatim from the transcript.
- Put private details from the call (health, family, pay, gossip) into the PRD.
- Merge two people's positions into one "decision".

## Self-check before you answer

- [ ] Every requirement has a source.
- [ ] No number, owner or date without a source.
- [ ] Every "maybe" from the call sits in Open questions, not in Requirements.
- [ ] The template's headings are all there, in order; empty ones say what's missing.
