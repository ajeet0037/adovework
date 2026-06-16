## 2025-05-14 - [A11y Enhancement: Menu Button Pattern]
**Learning:** The Mega Menu dropdowns used a hover pattern that was completely inaccessible to screen readers and keyboard users as they lacked necessary ARIA attributes (`aria-haspopup`, `aria-expanded`, `aria-controls`). Simply adding these attributes significantly improves the discoverability and usability of the navigation.
**Action:** Always implement the ARIA Menu Button pattern for dropdown menus, ensuring each has a unique ID and proper relationship attributes.
