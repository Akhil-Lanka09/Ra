## 2024-06-17 - Added Inline Confirmation to Cart Clear Button
**Learning:** Replaced the default behavior with an accessible inline confirmation. The button changes style slightly and sets an internal state instead of relying on jarring native prompts or external overlays.
**Action:** When creating animated confirmation states, explicitly set `min-width` and `text-align: center` to prevent jarring layout shifts during the state change.
