# meeting-to-prd

**A PRD rarely dies at the kickoff. It dies at the second call.**

The next call changes a price, a screen or a deadline, nobody updates the doc, and your agent builds last week's plan. These four Claude skills keep the PRD alive. A recorded call becomes a PRD. Every later call shows exactly what it changes in it. The agent gets your design rules before it touches a screen. A handoff note lets a fresh session pick up where the last one stopped.

For product designers, PMs and founders who run their product through calls and build with Claude Code or claude.ai.

```
call ──▶ prd-from-call ──▶ PRD ──▶ design-brief ──▶ agent builds
                            ▲                         │
next call ──▶ prd-impact ───┘                         ▼
                                              handoff ──▶ next session
```

See it work first: [`examples/tidepool`](examples/tidepool) walks a made-up swim app through two calls, a PRD, an impact check, a brief and a handoff.

## Start in two minutes

1. **Claude Code:** copy `skills/*` into `~/.claude/skills/` (or into your project's `.claude/skills/`).
   **claude.ai:** zip each folder in `skills/` and upload it as a skill in your claude.ai settings.
2. Optional: connect the Granola connector (calls) and the Notion connector (where the PRD lives). Without them, paste the transcript and get markdown back.
3. Ask: *"Write the PRD from yesterday's call with the surf school."*

## Where things are

| Path | What |
| --- | --- |
| `skills/prd-from-call` | A call becomes a PRD from your template; every requirement cites the call it came from |
| `skills/prd-impact` | A later call is checked against the PRD: what changes, section by section, before and after |
| `skills/design-brief` | One page the agent reads before it builds UI: flows, states, tokens, components, checks |
| `skills/handoff` | A `HANDOFF.md` that lets a fresh session pick up where this one stopped |
| `templates/` | The PRD, impact, design brief and handoff templates the skills fill |
| `artifacts/screen-review-board` | A Claude artifact: screens in flow order with a note box each, for one-pass reviews |
| `examples/tidepool` | A full run on a made-up product: two calls, the PRD, the impact note, the brief, the handoff |

## Use your own template

Put your PRD template in your project (or a Notion page) and say "use my template at …". The skills keep its headings and fill them. `templates/prd.md` is the default.

## What it never does

- Invents a number, an owner or a date that nobody said.
- Turns an idea ("maybe we could…") into a requirement. Ideas go to Open questions.
- Edits your PRD or Notion page without showing you the change first.
- Copies private details from a call (health, family, pay) into a document.

## Credits

Made by [Nastia Gritsay](https://github.com/angritsay), a product designer who builds with AI agents. In April 2026 I ran this on my own small server that joined Granola, Claude and Notion. Then connectors made the server unnecessary, so the method now lives in skills you can copy in a minute.

If it saves you a rewrite, a ⭐ helps other designers find it. More kits like this: [my GitHub](https://github.com/angritsay).

Code under MIT, written method under CC BY 4.0. See `LICENSE` and `LICENSE-docs.md`.
