## 2024-05-24 - Interactive Confirmations for Destructive Actions
**Learning:** Destructive actions like clearing the cart should have a smooth, interactive inline confirmation state rather than relying on native blocking dialogs (`window.confirm`) to improve UX flow and accessibility without jarring layout shifts.
**Action:** Use local React state and CSS transitions (toggling color/text) to implement inline confirmations for secondary destructive actions.
