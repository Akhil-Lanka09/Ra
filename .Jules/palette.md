## 2024-06-07 - Implement inline confirmation for Cart "Clear all"
**Learning:** Destructive actions like clearing the entire cart can cause friction if users accidentally click them. Traditional `window.confirm` dialogs are abrupt and block the UI thread, feeling outdated.
**Action:** Replace native confirmation dialogs with inline, state-driven UI changes (e.g., text swapping to "Tap to confirm" and color state change). Ensure layout shifts are prevented by setting a `min-width` and `text-align: center` on the parent button.
