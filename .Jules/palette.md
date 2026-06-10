## 2024-05-24 - Interactive Confirmations for Destructive Actions
**Learning:** Using native browser dialogs (like window.confirm) for destructive actions (e.g., clearing a cart) creates a blocking, jarring user experience that breaks immersion and feels outdated.
**Action:** Replace blocking dialogs with animated, inline confirmation states (e.g., transforming a "Clear all" button to "Click to confirm") using React state and CSS module classes. Ensure these states are accessible by dynamically updating aria-labels and using `aria-live="polite"`.
