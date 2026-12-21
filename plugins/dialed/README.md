# Dialed

**Stop typing. Get dialed in.**

![Dialed demo](https://raw.githubusercontent.com/theslayerrway/dialed/main/assets/demo.gif)

<sub>Animated demo. The real form follows your Claude app's light or dark theme.</sub>

Dialed gets Claude to ask its clarifying questions as things you click, not paragraphs you have to answer. Each question gets the control that fits it: a slider for "how sure are you," a bar you drag to split your time, a tap-to-rank list for priorities, cards for bigger choices, and the app's own question card for quick picks. You tap through one round and Claude gets to work. It's inspired by Google's A2UI spec, and if you build agents, it can write A2UI v1.0 JSON too.

## Use

Type `/dialed` before a task, or say "ask me in a form."

## What it runs and sends

Dialed is instructions plus one form template. It installs nothing, runs no commands, can't touch your files, stores nothing, and sends your data nowhere. The form is a small page Claude shows inside your chat, and your answers go back into that same chat. If you ask for raw A2UI JSON, Claude may check the public spec at a2ui.org.

## Where the full form shows

In the Claude apps, wherever Claude can draw inline. In a terminal, Dialed uses Claude Code's own question card instead.

## License

MIT
