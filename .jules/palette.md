## 2024-06-24 - Inline Destructive Confirmation in Cart
**Learning:** For destructive actions like clearing the shopping cart, using a smooth inline confirmation state by toggling local component state and CSS classes avoids jarring native browser alerts, keeping users engaged within the app's context. When altering button text mid-interaction, adding a `min-width` prevents unwanted container layout shifts.
**Action:** Use inline button state changes for quick confirmations, remembering to lock widths and update ARIA attributes appropriately to reflect the current state.
