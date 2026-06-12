## 2026-06-12 - [Improved Accessibility in PDF Editor]
**Learning:** When adding an `aria-label` to an interactive element that contains a visible text label, set `aria-hidden="true"` on the text label to prevent screen readers from announcing the information twice. This is particularly important for icon-with-text buttons to maintain a clean announcement.
**Action:** Always apply `aria-hidden="true"` to redundant text labels inside buttons that already have a descriptive `aria-label`.
