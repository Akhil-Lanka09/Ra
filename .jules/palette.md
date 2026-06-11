
## 2024-05-18 - Animated Inline Confirmation for Destructive Actions
**Learning:** Using a native `window.confirm` for destructive actions like clearing a cart can feel jarring and break the immersion of a smooth React app. An inline, timed confirmation state (swapping text to "Click to confirm" and applying a slight CSS transform scale/color change) feels much more modern, fluid, and less disruptive to the user flow.
**Action:** When adding confirmation states to buttons, prefer using local React state (`useState`) and a timeout (`useRef`) to toggle an inline CSS module class, rather than relying on blocking browser dialogs. Always ensure accessibility by updating the `aria-label` to reflect the new state.
