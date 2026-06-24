
## 2024-05-20 - [Accessibility Enhancements for Header and Root Layout]
**Learning:** Standard navigation patterns like mega-menus often rely purely on hover, which breaks for keyboard and touch users. Adding ARIA attributes (aria-expanded, aria-haspopup, aria-controls) and a click-based toggle makes the UI robust and inclusive. Additionally, a "Skip to content" link is a critical entry point for accessibility that is often overlooked in SPA-like layouts.
**Action:** Always verify that interactive elements triggered by hover also have a click fallback and proper ARIA state management.
