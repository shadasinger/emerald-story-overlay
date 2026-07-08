# Emerald — story overlay

A single-file web tool: upload a photo and it overlays the **Emerald score** and **biological age** cards (matching the Figma design), then lets you share it to Instagram Stories (via the native share sheet) or save the image.

- **Live:** https://shadasinger.github.io/emerald-story-overlay/
- Self-contained `index.html` — the card artwork is embedded as data URIs so the canvas export never taints (works over `file://` and https alike).
- Typeface: Satoshi. Only the two numbers are editable; positions/design are fixed to the Figma spec.

Meant to be embedded as a component in the Emerald platform; the score/age values can later be fed from the database.
