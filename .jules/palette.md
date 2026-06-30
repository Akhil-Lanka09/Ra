
## 2024-05-15 - Cart Clear Inline Confirmation
**Learning:** Destructive actions like clearing the cart can use an inline confirmation pattern (e.g., clicking again to confirm) to prevent accidental data loss without relying on blocking browser alerts. Ensuring `min-width` and text alignment are set prevents jarring layout shifts when the button text changes dynamically.
**Action:** Use this inline confirmation pattern with `useState` and CSS transitions for destructive actions, and always remember to update `aria-label` dynamically to explain the required action to screen readers.
