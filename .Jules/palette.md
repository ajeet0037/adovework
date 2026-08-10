# Palette's UX and Accessibility Journal

This journal documents critical UX and accessibility learnings, patterns, and constraints discovered across the AdobeWork platform.

## 2025-05-18 - Accordion Keyboard and Screen Reader Accessibility
**Learning:** Standard dropdowns and FAQs (accordions) are often visually pleasing but completely opaque to screen readers. For proper accessibility, interactive triggers must always be explicitly linked with their content panels using unique stable IDs. Also, decorative arrow/chevron SVGs within buttons should be hidden via `aria-hidden="true"` to prevent redundant/unhelpful announcements, and collapsed content should be hidden using `aria-hidden={!isOpen}` to prevent screen readers from reading text that is visually hidden under zero-height CSS animations.
**Action:** Use React's `useId` hook to generate stable component IDs and always establish `aria-controls`, `role="region"`, `aria-labelledby`, and `aria-hidden` relationships for collapsible regions.
