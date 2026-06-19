## 2024-06-19 - Inline Confirmation Layout Shifts
**Learning:** When implementing inline confirmation buttons (like changing "Clear all" to "Sure?"), the change in text length can cause jarring layout shifts. Adding a CSS module class with a `transform: scale(0.95)` and explicit `min-width` prevents container resizing while signaling interactivity cleanly.
**Action:** Always set `min-width` and `text-align: center` on dynamic text buttons. Use `transform` to transition the interactive state rather than width changes, preserving the user's spatial context.
