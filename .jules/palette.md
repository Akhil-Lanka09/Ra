## 2024-06-25 - Prevent Layout Shifts in Inline Confirmations
**Learning:** When implementing inline confirmation states (e.g., changing button text from "Clear all" to "Sure?"), the button width can change abruptly, causing jarring layout shifts for surrounding elements.
**Action:** Always set a explicit `min-width` and `text-align: center` on the base button class to accommodate the widest text state, ensuring a smooth, shift-free transition when toggling confirmation states.
