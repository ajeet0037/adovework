## 2024-07-03 - Header Accessibility and Interactive Menus
**Learning:** For complex navigation components like a Header with mega-menus, a multi-faceted approach is required for full accessibility:
1.  **Visual Feedback:** Interactive elements must have clear focus indicators (e.g., `focus-visible:ring-2`) to support keyboard users.
2.  **Semantic Relationships:** Buttons controlling menus need `aria-haspopup`, `aria-expanded`, and `aria-controls` linked with stable IDs (via `useId`) to inform assistive technologies.
3.  **Keyboard Interactivity:** Standard patterns like closing menus on 'Escape' and allowing 'Enter'/'Space' (native button behavior) to toggle visibility are non-negotiable.
4.  **Reducing Noise:** Decorative elements (SVGs) should be hidden with `aria-hidden="true"` to prevent screen readers from announcing redundant information.
**Action:** Apply these patterns consistently across all interactive layout components (Header, Sidebars, Modals). Prefer `useId` for stable aria-control linking and always implement an Escape key listener for UI that "reveals" content.
