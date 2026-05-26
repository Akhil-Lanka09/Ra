## 2024-05-24 - Interactive Destructive Button Confirmations
**Learning:** For destructive actions (like clearing a cart), users can be surprised by native `window.confirm` dialogs or immediate un-doable actions. Adding a 2-step inline confirmation with visual transition provides a smoother, less jarring experience.
**Action:** Implement `confirmClear` local state (`useState`) with a `useRef`/`setTimeout` auto-reset mechanism, toggling text and CSS classes (e.g. reddish background and scale-down transform) on the first click, and executing the destructive action on the second click.

## 2024-05-24 - Dynamic ARIA Labels in Lists
**Learning:** Icon-only buttons within list items (like + / - / ✕ in a cart) lack context for screen readers. Simply adding `aria-label="Remove"` is ambiguous when there are multiple items.
**Action:** When mapping over items to generate UI elements, use string interpolation in the `aria-label` to include the specific item name (e.g., `aria-label={"Remove " + item.name + " from cart"}`) to ensure clarity.
