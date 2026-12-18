# Dialed

**Stop typing. Get dialed in.**

![Dialed demo](assets/demo.gif)

<sub>Illustration. Real forms use your Claude app's own styling.</sub>

Dialed makes Claude ask its clarifying questions as clickable UI instead of a wall of text. It picks the control from the shape of each answer: sliders for scales, linked sliders for splitting a whole, tap-to-rank lists for priorities, cards and preview tiles for rich choices, and the app's own question card for simple picks. One round of taps replaces a long back-and-forth. Inspired by Google's A2UI spec, and it can also write A2UI v1.0 JSON for people building agents.

## Use

Type `/dialed` before a task, or say "ask me in a form."

## What it runs and sends

Dialed is a single skill made of instructions. It runs no code of its own, stores nothing, and sends no data anywhere. The forms it asks Claude to draw make no network calls. When you ask for raw A2UI JSON, Claude may look up the public spec at a2ui.org.

## License

MIT
