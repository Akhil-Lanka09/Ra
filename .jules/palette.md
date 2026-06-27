
## 2024-05-18 - Animated Inline Confirmations
**Learning:** For destructive actions (like clearing the cart), using native `window.confirm` dialogues is jarring and halts the flow. However, standard inline state toggles can cause layout shifts if the text length changes. Combining `useState` with CSS transforms (e.g., `scale(0.97)`) and setting an explicit `min-width` prevents layout jank while providing a smooth, clear "Tap to confirm" interactive state.
**Action:** When implementing inline confirmations for buttons, always set `min-width`, `text-align: center`, and rely on CSS `transform`/color transitions instead of relying solely on text changes to indicate state. Also, always use a `useRef` timeout to auto-reset the confirmation state if the user aborts.
