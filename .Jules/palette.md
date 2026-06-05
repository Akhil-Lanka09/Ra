## 2026-06-05 - Inline Animated Confirmations Layout Shifts
**Learning:** When implementing inline animated confirmations that dynamically change text content (e.g., from 'Clear all' to 'Sure? Clear all'), the changing text width causes jarring layout shifts if the container dynamically resizes.
**Action:** Explicitly set a `min-width` and `text-align: center` on the base button class, and use transitions on the `transform` property (such as `transform: scale()`) combined with color changes to visually indicate interactivity without altering the element's actual dimensions.
