
## 2024-05-18 - Animated Inline Confirmation for Destructive Actions
**Learning:** Using native browser `window.confirm()` dialogs creates jarring, blocking experiences. Implementing smooth, animated inline confirmations for destructive actions (like clearing a cart) improves perceived performance and usability, keeping the user in flow. To prevent layout shifts during state changes (e.g. text changing from 'Clear all' to 'Confirm?'), ensure explicit `min-width` and `text-align: center` are set.
**Action:** Default to inline, animated state transitions for destructive actions rather than native confirm dialogs, and ensure surrounding container stability with explicit sizing limits.
