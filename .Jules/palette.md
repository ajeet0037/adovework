
## 2025-05-22 - [Accessible PDF Editor Toolbar]
**Learning:** Icon-only buttons in complex toolbars (like the PDF Editor) lack context for screen readers and keyboard users. Using `aria-label` for naming, `aria-pressed` for toggle states, and `role="status"` for dynamic indicators provides a much better experience. Consistent focus indicators (`focus-visible`) are essential for navigation clarity.
**Action:** Always audit toolbars for missing ARIA labels and focus states. Use `aria-hidden="true"` on decorative or redundant text labels when a comprehensive `aria-label` is present on the parent button.
