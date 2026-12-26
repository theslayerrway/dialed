# Dialed

**Stop typing. Get dialed in.**

![Dialed demo](https://raw.githubusercontent.com/theslayerrway/dialed/main/assets/demo.gif)

<sub>Animated demo. The real form follows your Claude app's light or dark theme.</sub>

Claude asks its questions as things you click, not paragraphs you have to answer. They come together on one page: cards for quick picks, sliders for how much, a bar to split your time, a tap-to-rank list for what matters. If it's only a few sliders or rankings, you get the big dial from the demo. Answer once and Claude gets to work.

Inspired by Google's A2UI spec. If you build agents, it can write A2UI v1.0 JSON too.

## Use

Type `/dialed` before a task, or say "ask me in a form."

## What it runs and sends

Dialed is instructions plus two form files (page.html and dial.html). It adds nothing to your computer, runs no commands, can't touch your files, stores nothing, and sends your data nowhere. Each form is a small page Claude shows inside your chat, and your answers go back into that same chat. If you ask for raw A2UI JSON, Claude may look up the public A2UI spec.

## Where the full form shows

In the Claude apps, wherever Claude can draw inline. In a terminal, Dialed uses Claude Code's own question card instead.

## License

MIT
