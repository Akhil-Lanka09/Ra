## 2026-05-28 - Inline Confirmation Animations
**Learning:** When adding inline confirmation states to destructive buttons (like "Clear all"), avoid changing the button width or applying generic CSS transitions that cause abrupt layout shifts. Using `transform: scale()` and explicit color transitions provides a smooth, accessible interaction without causing neighboring elements to reflow.
**Action:** Use scale transforms and explicit color transitions instead of dimension changes when animating inline confirmation buttons.
