# Dialed

**Stop typing. Get dialed in.**

Dialed is a Claude skill that makes Claude ask its clarifying questions as clickable UI (sliders, tap-to-rank lists, cards, preview tiles, date pickers) instead of a wall of text. One round of taps replaces a six-message back-and-forth.

It's inspired by Google's [A2UI](https://a2ui.org) (Agent-to-User Interface) spec. Claude's apps don't render raw A2UI JSON, so Dialed brings the idea to whatever question UI Claude actually has, and it can also write real A2UI v1.0 JSON when you're building an agent or renderer.

## Before and after

**Without Dialed**

> Before I start, a few questions: Who's the audience? How long should it be? What tone are you going for? How confident are you in the numbers? Is there anything I must include?

**With Dialed**

> A few quick picks before I draft.

…followed by one form: audience as cards, a 0–100 confidence slider from "Guessing" to "Certain", length as preview tiles, and an optional notes box. Tap, submit, done.

## What it does

- **Picks the control from the shape of the answer.** Scales get 0–100 sliders, tradeoffs get one slider between two poles, splits get linked sliders that always total 100%, orders get tap-to-rank, formats get preview tiles, and short picks stay chips.
- **Asks less.** Up to 4 questions per round, most decisive first. It skips anything already answered, and if nothing is left to ask, it just does the work.
- **Never guesses your facts.** Names, numbers, prices and metrics are asked for or left as marked placeholders.
- **Treats an untouched slider as "no answer"**, not as the default 50.
- **Falls back cleanly.** It uses an inline form where Claude can draw one, the native question card where it can't, and a one-line answer block when neither exists.
- **Raw A2UI JSON mode.** It writes A2UI v1.0 JSONL against the basic catalog, from a verified template.

## Install

**Claude Code**

```
/plugin marketplace add theslayerrway/dialed
/plugin install dialed@dialed
```

**Claude apps (claude.ai, desktop, mobile)**

Download `plugins/dialed/skills/dialed/SKILL.md` and add it as a skill where you manage skills in Claude, if your plan or organization allows custom skills.

## Use it

```
/dialed help me plan a launch post for my new CLI tool
```

Or just say "ask me in a form". Dialed can also kick in on its own when Claude is about to ask you two or more clarifying questions.

## How it was tested

Before release, Dialed was run against test prompts with and without the skill, then checked by independent reviewers:

- **Raw JSON:** without the skill, Claude wrote a legacy A2UI format. With it, the output was valid against the current spec.
- **Form size:** an open-ended planning request went from about 15 questions to 4.
- **Pass rate:** 94% of checks passed with the skill, against 64% without it.
- **Final round:** the last version passed 21 of 21 checks across 4 scenarios.

This is a small test set, so treat the numbers as a sanity check, not a benchmark.

## License

MIT
