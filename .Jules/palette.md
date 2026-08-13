# Palette's Journal - Critical UX/Accessibility Learnings

## 2025-08-13 - [Persistent DOM Elements & Stable ARIA Controls]
**Learning:** When utilizing standard ARIA elements such as `aria-controls` to associate a trigger button with a dropdown container, assistive technologies (such as screen readers) require that the target elements' IDs exist persistently in the DOM. Conditional React rendering like `{isOpen && <Menu />}` destroys the target element when closed, rendering the `aria-controls` relationship broken or invalid. Transitioning to CSS-based visibility classes (e.g., using Tailwind's `hidden` and `block`) keeps the element's ID present in the DOM at all times, preserving assistive device compliance.
**Action:** Always prefer using CSS visibility classes (`hidden` vs. `block`) rather than short-circuit evaluation (`{isOpen && ...}`) when designing menus and interactive accordions that use ARIA descriptors.
