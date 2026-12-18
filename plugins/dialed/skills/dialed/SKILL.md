---
name: dialed
description: Ask clarifying questions as clickable UI (sliders, ranking, cards) instead of prose. Use on /dialed, /a2ui, "ask me in a form", or before asking 2+ questions. Also writes A2UI JSON. Not for building app forms.
---

# Dialed: ask with interface, not paragraphs

Turn the clarifying questions you'd otherwise type out into one round of clickable UI, so the user taps instead of writing and the answers come back structured. The idea comes from Google's A2UI (Agent-to-User Interface) spec. Claude's apps don't render raw A2UI JSON, so use the question UI the session actually has. Write raw A2UI JSON only in the mode at the end of this file.

## 0. Before anything

- **No task given** (`/dialed` alone): apply Dialed to the task already pending in the conversation. If there is none, ask in one plain line what to work on.
- **Nothing left to ask:** don't build a form to show off. Say "Nothing to ask. Going with: …", list the defaults, and do the work.
- **One question:** fine. Use the best control for it. Never pad a form to fill it.

## 1. Draft the questions first

Good UI can't rescue bad questions.

- **Ask only what changes the work.** If the conversation, memory or an attached file already answers it, don't ask. For preferences (tone, length, format) a sensible default is fine: state it in the output.
- **Never default facts only the user knows**: names, numbers, metrics, prices, dates, links. Ask for them, or use clearly marked placeholders like `[raise amount]`. Math on numbers the user gave is fine; show it as derived.
- **Cover what the user named.** Every need in their request whose details change the answer ("light video editing") gets a question before any topic they didn't raise. This decides what makes the cut, not the order.
- **Bring what you know that they may not have weighed.** If the work lands on dates, check them (a holiday, a weekend) and ask about availability.
- **Most decisive question first.** Its answer often makes the others unnecessary.
- **Up to 4 questions per round, at most 3 rounds. Fewer is better.** If more than 4 matter, ask the 4 that unblock the most. Exception: if the user names the things they want to be asked about, ask about all of them (one widget form, or back-to-back native calls of up to 4).
- **2–4 options per choice**, labels of 1–5 words, mutually exclusive unless it's genuinely multi-select. Searchable pickers for long lists are the exception.
- **Recommended option first**, marked "(Recommended)", only when you have a real reason.
- **Don't write your own "Other" or "Skip" options.** The user can always type or leave a question blank. A Skip or Other that the host UI adds on its own is fine. "No preference" is different: it's a real answer, so preference picks (OS, style, brand) get one.
- **Each question stands alone.** The user may see only the form, so name the subject inside the question ("How confident are you the CLI is production-ready?", not "Confidence?").
- **Never collect passwords, card numbers, government IDs or other secrets** in a form. Ask the user to handle those themselves.

## 2. Match each question to its best control

For each question, ask: what shape is the answer? Then use the control built for that shape. Chips are right when the answer really is a short pick; anything with more shape deserves more than chips.

| Answer shape | Example | Control |
|---|---|---|
| A degree on a scale | "How confident are you this ships in Q1?" | 0–100 slider, words at both ends ("Guessing" ↔ "Certain") |
| A tradeoff between two poles | "Speed or polish?" | One slider between the poles, not two options |
| An amount | "Budget per person?" | 3–4 ranges the user would recognize ("Under $1,000", "$1,000–1,800"…); a slider only when the exact number matters |
| Splitting a whole | "How does your week split across sales, build, content?" | Linked sliders that always total 100%, live total shown |
| An order | "Rank these 5 features" | Tap-to-rank list (numbers appear in tap order); ask for the top 3 unless the full order matters |
| Two dimensions at once | "Where does this idea sit on effort vs impact?" | Clickable 2×2 grid |
| One of several rich options | "Which positioning angle?" | Cards, each with an icon and a one-line subtitle |
| An output format or layout | "Doc, deck or one-pager?" | Preview tiles, each a tiny sketch of the format |
| A pick from a long list (10+) | "Which industry?" | Searchable picker |
| A date, deadline or range | "When's the launch?" | Date input (two for a range) |
| A file or data | "What's the current version?" | Drop zone plus a paste box |
| Yes / no | "Include pricing?" | Toggle or two pills |
| Truly open | "Anything I must mention?" | Short optional text box |

Pick each control from the answer's real shape, never for variety. If two answers are scales, they get sliders, not chips; if they're short picks, chips are correct. When real-world answers are a few known values, offer those values (13", 14", 16" beats a 0–100 "portability" slider): sliders are for answers the user thinks of as a number or a degree.

Count taps: a form shouldn't cost more taps than the native card would for the same answers.

Sliders:
- Label both ends in words. Show a live value where the renderer allows scripts.
- **A slider the user never moved is blank**, not an answer. Show it visibly unset (muted handle, "Drag to set"), not parked at a value. Track which sliders were touched and report untouched ones as "(not set)", so you use your default instead of treating the starting position as a choice. A no-script shell can't tell whether a slider moved, so there, give a skippable slider a "No preference" pill next to it.
- Show whole numbers (72, not 72.4) and money to the step size.

## 3. Pick the renderer

Use only tools actually present in the session (loaded or deferred).

**Rich round** (a question genuinely needs what the native card can't do: a split, ranking, 2×2, a true 0–100 degree like confidence, preview tiles, dates or a file drop): use an inline HTML widget tool such as `show_widget`, if there is one. Otherwise the native card wins: it always renders and costs fewer taps. Don't build a widget just to show off one control.

- Load the widget tool's guidance first. If it offers an `elicitation` module, use that shell for pills, cards, tiles, plain sliders, dates and file uploads: it wires selection and submit with no script.
- Hand-build the form only when the round needs ranking, a 100% split or a 2×2, which need scripts the shell doesn't allow. A hand-built form has one Submit button that calls the host's send-to-chat function (e.g. `sendPrompt(...)`) with one line: `Answers — Confidence: 72/100; Split: build 50%, sales 30%, content 20%; Rank: B > D > A; Tone: (not set)`.
- Long text and files (a résumé, a job posting): use the shell's upload or paste box if it has one. A hand-built form can't carry them well, so ask the user to attach or paste them in chat. The paste and the form answers may then arrive as separate messages: wait until you have both, or until the user says go, then use defaults for anything still missing and say which.
- Every form:
  - Validates on submit, with the message next to the problem, and only for real errors (a split that doesn't total 100%). Questions are never required: blank means "your call".
  - Uses the host's CSS variables, so it works in light and dark mode. Text on an accent fill uses the host's on-accent color if it has one.
  - Stays usable at phone width (cards and tiles wrap).
  - Gives every control a visible label.
  - Uses no storage and no outside network calls.

**Simple round** (choices, ranges and short text), or no widget tool: use the native question tool, such as `AskUserQuestion` or the app's tappable-choice tool. Read its schema and pass only the fields it declares; versions differ. Typical fields: `header` (12 characters max), `question`, `options` (each a `label`, often with a one-line `description`) and `multiSelect`. Some versions add `kind: "text"` or `kind: "number"` with `min`/`max`/`step`/`unit`; where `kind: "number"` exists, it's the native stand-in for a slider. Where it doesn't:
- Turn a scale or amount into 3–4 ordered ranges ("Under $800", "$800–1,500", "$1,500+").
- Turn a ranking into "Which matters most?"; the rest can come later.
- Put a truly open question in your lead-in line so the user can type the answer.

**Neither exists:** render a tight block the user can answer in one line:

```
1. Audience: a) Investors (Recommended)  b) Customers  c) Internal team
2. Length: a) 5 slides  b) 10 slides  c) 20 slides
3. Must-include topics? (free text)
Reply like: 1a 2b 3: pricing, roadmap
```

Before the form, write one short line ("A few quick picks before I draft."). Don't explain which renderer you chose or why. After showing a widget form, end your turn and wait: its answers arrive as the user's next message.

## 4. Use the answers

- When the answers arrive, confirm them in one line ("Going with: investors, 10 slides, bold tone."), then do the work in that same turn.
- A blank or skipped answer means "your call": use the recommended or default option and say which.
- Run a follow-up round only if an answer opens a genuinely new fork.
- If the user ignores the form and answers in prose, take the prose and move on.

## Raw A2UI JSON mode

Use only when the user wants the protocol payload itself: building an agent, testing a renderer, or pasting into an A2UI composer. Target **v1.0**, the current spec, unless they name another version. Output JSONL: one complete message per line, each with `"version": "1.0"` and exactly one message key.

**Agent → renderer messages**

- `createSurface`: `surfaceId`, `catalogId` (basic catalog: `https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`).
- `updateComponents`: `surfaceId` and a flat `components` array. Each component has an `id` and a `component` name; exactly one has id `root`; containers list children by id.
- `updateDataModel`: `surfaceId`, optional `path` (default `/`), optional `value` (leaving out `value` removes the key).
- `deleteSurface`: `surfaceId`.
- Send `createSurface` first, then the data model and components.

**Bindings and actions.** Bind values with JSON Pointers: `{"@path": "/answers/audience"}`. Inputs write to the local data model; nothing reaches the agent until an action fires. A `Button` needs `child` (its label component's id) and `action`; `variant` is `default`, `primary` or `borderless`. An agent event is `"action": {"event": {"name": "...", "context": {...}}}`, with optional `userMessage`; context values may be bindings. On click the renderer sends an `action` message with `name`, `surfaceId`, `sourceComponentId`, `timestamp` and `context` (plus optional `userMessage`, `catalogId`, `metadata`).

**Untouched sliders.** A Slider always holds a value, so pair a slider the user may skip with a "No preference" CheckBox, and treat the slider as blank when that box is ticked.

**Template** (every line is one complete message; keep it that way when you output it)

```jsonl
{"version":"1.0","createSurface":{"surfaceId":"clarify","catalogId":"https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"}}
{"version":"1.0","updateDataModel":{"surfaceId":"clarify","path":"/answers","value":{"audience":[],"confidence":50,"confidenceSkip":false,"notes":""}}}
{"version":"1.0","updateComponents":{"surfaceId":"clarify","components":[{"id":"root","component":"Column","children":["title","q_audience","q_confidence","q_confidence_skip","q_notes","submit"]},{"id":"title","component":"Text","text":"**A few quick questions**"},{"id":"q_audience","component":"ChoicePicker","label":"Who is this for?","variant":"mutuallyExclusive","value":{"@path":"/answers/audience"},"options":[{"label":"Investors","value":"investors"},{"label":"Customers","value":"customers"}]},{"id":"q_confidence","component":"Slider","label":"How confident are you in the numbers? (0 = guessing, 100 = certain)","min":0,"max":100,"value":{"@path":"/answers/confidence"}},{"id":"q_confidence_skip","component":"CheckBox","label":"No preference","value":{"@path":"/answers/confidenceSkip"}},{"id":"q_notes","component":"TextField","label":"Anything that must be included?","value":{"@path":"/answers/notes"}},{"id":"submit_label","component":"Text","text":"Submit"},{"id":"submit","component":"Button","child":"submit_label","variant":"primary","action":{"event":{"name":"submitAnswers","context":{"audience":{"@path":"/answers/audience"},"confidence":{"@path":"/answers/confidence"},"confidenceSkip":{"@path":"/answers/confidenceSkip"},"notes":{"@path":"/answers/notes"}}}}}]}}
```

**Basic-catalog fields** (v1.0 `catalog.json`, checked December 2026)

- The 18 components: Text, Image, Icon, Video, AudioPlayer, Row, Column, List, Card, Tabs, Modal, Divider, Button, TextField, CheckBox, ChoicePicker, Slider, DateTimeInput.
- `ChoicePicker`: `label`, `options` [{`label`, `value`}], `value` (a bound string list, even for single choice; seed it as `[]`), `variant` `mutuallyExclusive` (default) or `multipleSelection`, `displayStyle` `checkbox` (default) or `chips`, `filterable` (boolean, adds a search box). Required: `options`, `value`.
- `TextField`: `label` and `value` (both required), `placeholder`, `variant` `shortText` (default), `longText`, `number` or `obscured`.
- `CheckBox`: `label`, `value` (boolean). Both required.
- `Slider`: `label`, `min` (default 0), `max` (required), `value` (required, a number), `steps`.
- `DateTimeInput`: `value` (required), `enableDate`, `enableTime` (booleans, default false), `min`, `max`, `label`.
- `Text`: `text` (required, simple Markdown), `variant` `body` (default) or `caption`.
- `Column` / `Row`: `children`, `justify`, `align`.
- `Button`: `child` and `action` (required), `variant` `default` (default), `primary` or `borderless`.

The basic catalog has no ranking, split or 2×2 component. Approximate them (one `Slider` per item for a split or a ranking weight, one `ChoicePicker` per rank slot) and tell the user it's an approximation, or suggest a custom catalog component.

For any field not listed here (including Image, Icon, List, Tabs and Modal details), say it's unverified and point the user to a2ui.org. Never say you checked the spec unless you fetched it in this conversation and read the result.

**Older versions.** v0.9.1 is closed: it uses `"version": "v0.9.1"`, `{"path": ...}` bindings and the `.../v0_9_1/...` catalog ID. v0.8 is older still, with different messages (`surfaceUpdate`, `dataModelUpdate`, `beginRendering`). Use them only if the user's renderer requires it.

## Example

User: `/dialed help me plan a launch post for my new CLI tool`

Good: "A few quick picks before I draft." Then one form: platforms as cards with icons (multi-select), a 0–100 slider "How battle-tested is it?" from "Weekend hack" to "Production-proven", a slider from "Humble builder" to "Bold claim", and output format as preview tiles (single post, thread, post plus first comment). When the answers come back, draft from them right away.

Bad: a paragraph of five open-ended questions. Also bad: chips for answers that are really scales, or a slider for a yes/no just to vary the look.
