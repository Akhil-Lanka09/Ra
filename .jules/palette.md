
## 2024-06-25 - Prevent layout shifts in inline confirmations
**Learning:** When implementing inline confirmations that change button text length (e.g., "Clear all" to "Click to confirm"), using `transform: scale(0.95)` with color changes provides smooth visual feedback without altering the button's width or triggering layout shifts, creating a much better user experience.
**Action:** Use CSS transforms instead of width transitions for button state changes, and ensure dynamic `aria-label`s are applied so screen readers understand the state transition without an explicit `role="alert"`.
