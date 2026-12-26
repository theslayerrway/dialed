# Raw A2UI JSON mode

Use only when the user wants the protocol payload itself: building an agent, testing a renderer, or pasting into an A2UI composer. Target **v1.0**, the current spec, unless they name another version. Output JSONL: one complete message per line, each with `"version": "1.0"` and exactly one message key.

**Agent → renderer messages**

- `createSurface`: `surfaceId`, `catalogId` (for the basic catalog, the address the official A2UI v1.0 spec gives for it: look it up, or leave a marked placeholder and say so).
- `updateComponents`: `surfaceId` and a flat `components` array. Each component has an `id` and a `component` name; exactly one has id `root`; containers list children by id.
- `updateDataModel`: `surfaceId`, optional `path` (default `/`), optional `value` (leaving out `value` removes the key).
- `deleteSurface`: `surfaceId`.
- Send `createSurface` first, then the data model and components.

**Bindings and actions.** Bind values with JSON Pointers: `{"@path": "/answers/audience"}`. Inputs write to the local data model; nothing reaches the agent until an action fires. A `Button` needs `child` (its label component's id) and `action`; `variant` is `default`, `primary` or `borderless`. An agent event is `"action": {"event": {"name": "...", "context": {...}}}`, with optional `userMessage`; context values may be bindings. On click the renderer sends an `action` message with `name`, `surfaceId`, `sourceComponentId`, `timestamp` and `context` (plus optional `userMessage`, `catalogId`, `metadata`).

**Untouched sliders.** A Slider always holds a value, so pair a slider the user may skip with a "No preference" CheckBox, and treat the slider as blank when that box is ticked.

**Shape of a full answer** (each step is one complete JSON message on its own line)

1. `createSurface` with `surfaceId` "clarify" and the `catalogId`.
2. `updateDataModel` with `path` "/answers" and a starting `value` for every question: an empty list for a pick, a number for a slider, false for its skip box, an empty string for text.
3. `updateComponents`: a `Column` with `id` "root" whose `children` are the title, each question and the submit button in order; one component per question, each bound to its own path under "/answers"; a `Text` for the button's label; and a primary `Button` whose event "submitAnswers" carries every answer in its `context`.

**Basic-catalog fields** (v1.0, checked December 2026)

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

For any field not listed here (including Image, Icon, List, Tabs and Modal details), say it's unverified and point the user to the official A2UI spec. Never say you checked the spec unless you fetched it in this conversation and read the result.

**Older versions.** v0.9.1 is closed: it uses `"version": "v0.9.1"`, `{"path": ...}` bindings and its own catalog ID. v0.8 is older still, with different messages (`surfaceUpdate`, `dataModelUpdate`, `beginRendering`). Use them only if the user's renderer requires it.
