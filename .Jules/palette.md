## 2024-06-03 - Cart Accessibility and Destruction Action Flow
**Learning:** Destructive actions like clearing the cart lack friction and screen reader context. The icon-only quantity buttons ('+', '-', '✕') also lack ARIA labels, presenting a significant barrier to non-visual users.
**Action:** When creating destructive actions, implement smooth inline confirmation via localized state (`useState`, `setTimeout`) combined with CSS scaling rather than width-altering transitions to prevent layout shifts. Always ensure icon-only buttons include explicit `aria-label`s.
