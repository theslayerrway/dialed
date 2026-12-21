# Raw A2UI JSON mode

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
