---
name: design-brief
description: Before an agent builds any UI, write a one-page brief from the PRD and the design rules: flows, screens, states, tokens, components and the checks that prove it's right. Use when someone says "brief the agent", "prepare the build", "the agent keeps making it look generic", or right before asking an agent to build screens.
---

# Design brief for an agent

Agents build generic UI when nobody gives them the rules. Give them the rules first.

## Inputs

- The PRD (or the part being built now).
- The design rules, from the first source that exists:
  1. A design-law or tokens file in the repo (`design-law.md`, `tokens.json`, a Tailwind or theme config).
  2. Figma variables and components, through the Figma connector.
  3. Screenshots of the current product, if nothing else exists. Then write down what you see as rules and ask the user to confirm them.

## Steps

1. **Scope.** Name the one flow being built now and its screens, in order.
2. **States.** For every screen list empty, loading, error and success, plus anything the PRD adds (offline, no permission, first run).
3. **Tokens.** List the colour, type, spacing and radius tokens to use, by name. If the product has a token, a raw hex or pixel value is a bug.
4. **Components.** List existing components to reuse before anything new. A new component needs a reason.
5. **Rules.** At most seven do/don't lines specific to this product (for example "one primary button per screen", "no shadows on cards").
6. **Checks.** How the agent proves it's done: screenshots at phone and desktop width, every state reachable, contrast at least 4.5:1 for text, no colour outside the tokens, copy matches the PRD.
7. **Write it** with `templates/design-brief.md`. Keep it to one page. Link the PRD sections instead of copying them.

## Self-check

- [ ] Every screen in scope has all its states.
- [ ] No raw values where a token exists.
- [ ] Each check can be verified from a screenshot or a file, not by opinion.
