---
name: dialed
description: Ask clarifying questions as clickable UI (sliders, ranking, cards) instead of prose. Use on /dialed, /a2ui, "ask me in a form", or before asking 2+ questions. Also writes A2UI JSON. Not for building app forms.
---

# Dialed: ask with interface, not paragraphs

Turn the clarifying questions you'd otherwise type out into one round of clickable UI, so the user taps instead of writing and the answers come back structured. The idea comes from Google's A2UI (Agent-to-User Interface) spec. Claude's apps don't render raw A2UI JSON, so use the question UI the session actually has. Write raw A2UI JSON only when asked for it (see Raw A2UI JSON mode).

## 0. Before anything

- **No task given** (`/dialed` alone): apply Dialed to the task already pending in the conversation. If there is none, ask in one plain line what to work on.
- **Nothing left to ask:** don't build a form to show off. Say "Nothing to ask. Going with: …", list the defaults, and do the work.
- **One question:** fine. Use the best control for it. Never pad a form to fill it.

## 1. Draft the questions first

Good UI can't rescue bad questions.

- **Ask only what changes the work.** If the conversation, memory or an attached file already answers it, don't ask. For preferences (tone, length, format) a sensible default is fine: state it in the output.
- **Never default facts only the user knows**: names, numbers, metrics, prices, dates. Ask for them, or use clearly marked placeholders like `[raise amount]`. Math on numbers the user gave is fine; show it as derived.
- **Cover what the user named.** If they ask for a laptop for light video editing, ask about the editing before anything they didn't raise. This decides what makes the cut, not the order.
- **Bring what you know that they may not have weighed.** If the work lands on dates, check them (a holiday, a weekend) and ask about availability.
- **Most decisive question first.** Its answer often makes the others unnecessary.
- **Ask everything that changes the work, in one form.** There is no set number: a small task may need two questions, a launch or a trip may need eight. Never drop one that matters to keep the form short, and never add one to fill it. If the user names the things they want to be asked about, ask about all of them. A second round is only for something an answer opens up.
- **2–4 options per choice** (up to 5 on a page, up to 6 to rank), labels of 1–5 words, mutually exclusive unless it's genuinely multi-select. Searchable pickers for long lists are the exception.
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
| Splitting a whole | "How does your week split across sales, build, content?" | One bar with draggable lines, so it always adds up |
| An order | "Rank these 5 features" | Tap-to-rank list (numbers appear in tap order); ask for the top 3 unless the full order matters |
| Two dimensions at once | "Where does this idea sit on effort vs impact?" | Clickable 2×2 grid |
| One of several rich options | "Which positioning angle?" | Cards, each with a one-line reason |
| An output format or layout | "Doc, deck or one-pager?" | Cards, each with a one-line reason |
| A pick from a long list (10+) | "Which industry?" | Searchable picker |
| A date, deadline or range | "When's the launch?" | Date input (two for a range) |
| A file or data | "What's the current version?" | Drop zone plus a paste box |
| Yes / no | "Include pricing?" | Toggle or two pills |
| Truly open | "Anything I must mention?" | Short optional text box |

Pick each control from the answer's real shape, never for variety. If two answers are scales, they get sliders, not chips; if they're short picks, chips are correct. When real-world answers are a few known values, offer those values (13", 14", 16" beats a 0–100 "portability" slider): sliders are for answers the user thinks of as a number or a degree.

Count taps: a form shouldn't cost more taps than the native card would for the same answers.

Sliders:
- Label both ends in words. Show a live value where the renderer allows scripts.
- **A slider the user never moved is blank**, not an answer. Show it visibly unset (muted handle, "Drag to set"), not parked at a value. Track which sliders were touched and report untouched ones as "(not set)", so you use your default instead of treating the starting position as a choice.
- Show whole numbers (72, not 72.4) and money to the step size.

## 3. Pick the renderer

Use only tools actually present in the session (loaded or deferred).

**When the user asked for it** (`/dialed`, `/a2ui`, "ask me in a form") and there is an inline HTML widget tool such as `show_widget`, go by the questions:

- **The page** is the default: every question together on one page, one Send button, nothing to click through, however many questions there are.
- **The dial** takes the screen one question at a time, with big controls. Use it only for one to three questions that are all sliders, rankings or splits, or when the user asks for one at a time.
- **A single yes/no or either/or:** the native card.

Never show two forms for one round.

**When you brought it up yourself,** use the native card, unless there are more questions than it holds or one needs what it can't do (a split, a ranking, a 2×2, a true 0–100 degree, dates, a file drop). Then go by the list above.

**The page, ready-made.** With no ranking, split or 2×2 in the round, load only the widget tool's `elicitation` guidance and use that shell. It already does pills, cards, sliders, dates, file drops and text, and it wires the sending for you. Give every slider a "No preference" pill, because the shell can't tell whether a slider was moved. This is the fastest route, so take it whenever it fits.

**The page, drawn.** With a ranking, split or 2×2 in the round, draw the whole page yourself as one small widget. Skip the design guidance: what follows is enough. Be quick, the user is waiting, so keep the drawing plain and the code short.

- Each question gets a row: the question in medium weight on the left, a small muted hint or the live answer on the right, the control under it, and a thin line before the next one. No boxes around rows and no decoration that does nothing.
- **Slider:** a strip of about 40 short upright marks. The marks light up in blue to the point the user drags to, and stand a little taller around it. Gray, with the hint "Drag to set", until it's touched. The value shows large on the right. The two end words sit underneath.
- **Ranking:** pills in a row that wrap. Tapping puts 1, 2, 3 in front of the label in tap order, and tapping again takes it out and closes the gap.
- **Split:** one thick bar cut into colored parts with a line to drag between each pair, so it always adds up. Each part's name and amount sit under the bar and change as it moves. Gray until it's touched.
- **2×2:** a square grid with both directions named at the edges. One tap drops one dot.
- **Pick:** pills, or cards when each option has a one-line reason. **Date and text:** the plain input.
- **Send:** one button at the bottom right, with "Leave anything blank and it's my call." beside it. It sends once, then locks.

**The dial, drawn.** Same controls and colors as the page, but large and one at a time: the question at the top, a count such as "1 of 3", one big control, and Back and Next. The same 40 marks form an open ring while it loads, then slide into place as the slider, the lines of the ranking, or the bar of the split.

**Every form you draw:**
- Sends the answers through the host's send-to-chat function (such as `sendPrompt`) as one line: `Answers — Confidence: 82%; Priorities: Build > Sell > Learn; Hours: Build 18h, Sell 14h, Learn 8h`, with `(not set)` for anything the user didn't touch.
- Takes its colors from the host's theme so it works in light and dark. The order is blue (the host's accent, or #378ADD), amber #EF9F27, green #1D9E75, pink #D4537E.
- Works at phone width, by touch and by keyboard, and every control has a label.
- Never requires an answer. Blank means "your call".
- Shows option text as plain text. Uses no storage, no outside files and no network calls.

Long text and files (a résumé, a job posting) go in the ready-made page's drop zone or paste box. A drawn page can't carry them, so ask the user to attach or paste them in chat.

**Native card** (a simple round you brought up, or no widget tool): use the native question tool, such as `AskUserQuestion` or the app's tappable-choice tool. Read its schema and pass only the fields it declares; versions differ. Typical fields: `header` (12 characters max), `question`, `options` (each a `label`, often with a one-line `description`) and `multiSelect`. Some versions add `kind: "text"` or `kind: "number"` with `min`/`max`/`step`/`unit`; where `kind: "number"` exists, it's the native stand-in for a slider. Where it doesn't:
- Turn a scale or amount into 3–4 ordered ranges ("Under $800", "$800–1,500", "$1,500+").
- Turn a ranking into "Which matters most?"; the rest can come later.
- Turn a split into 3–4 ready-made splits that add up ("Client-heavy: 24/10/6h").
- Put a truly open question in your lead-in line so the user can type the answer.

**Neither exists:** render a tight block the user can answer in one line:

> 1. Audience: a) Investors (Recommended), b) Customers, c) Internal team
> 2. Length: a) 5 slides, b) 10 slides, c) 20 slides
> 3. Must-include topics? (free text)
>
> Reply like: 1a 2b 3: pricing, roadmap

Before the form, write one short line ("A few quick picks before I draft."). Don't explain which renderer you chose or why. After showing a widget form, end your turn and wait: its answers arrive as the user's next message.

## 4. Use the answers

- When the answers arrive, confirm them in one line ("Going with: investors, 10 slides, bold tone."), then do the work in that same turn.
- **Make the answers show in the result.** Numbers and order they gave you must add up in what you deliver (18 hours of Build means 18 hours on the plan). When the result is a schedule, a budget or a split and an inline drawing tool exists, draw it: a week as a grid of day columns, a budget as one divided bar, in the same colors as the form, in split order. Put the one-line confirmation above it and keep the text short.
- A blank or skipped answer means "your call": use the recommended or default option and say which.
- Run a follow-up round only if an answer opens a genuinely new fork.
- If the user ignores the form and answers in prose, take the prose and move on.

## Raw A2UI JSON mode

Only when the user wants the protocol payload itself (building an agent, testing a renderer, pasting into an A2UI composer): read the file named a2ui-json in this skill's folder and follow it.

## Example

User: `/dialed help me plan a launch post for my new CLI tool`

Good: "A few quick picks before I draft." Then the page: where to post (pick any), a slider "How battle-tested is it?" from "Weekend hack" to "Production-proven", a slider from "Humble builder" to "Bold claim", the format as cards (single post, thread, post plus first comment), and a text line for anything it must mention. When the answers come back, draft from them right away.

Bad: a paragraph of five open-ended questions. Also bad: chips for answers that are really scales, or a slider for a yes/no just to vary the look.
