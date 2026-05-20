
## 2024-05-20 - Cart Confirmation UX
**Learning:** Destructive actions like "Clear all" in a shopping cart benefit from a two-step confirmation pattern. A timed, inline confirmation using state (`isClearing`) avoids intrusive blocking dialogs while preventing accidental clicks. Icon-only quantity/remove buttons must always have explicit `aria-label` attributes for screen reader support.
**Action:** Always consider an inline, timeout-based confirmation state for non-critical but annoying-to-undo destructive actions instead of native `window.confirm`. Ensure `aria-label` is populated on any button that relies solely on visual symbols (like `+`, `-`, `✕`).
