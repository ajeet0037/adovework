## 2025-06-18 - [Improving Expandable Component Accessibility]
**Learning:** For UI components that reveal inputs or modals (like `UrlUploadInput`), always apply `autoFocus` to the primary input field to reduce user friction and ensure all icon-only action buttons use `aria-label` and hide their SVGs via `aria-hidden="true"`.
**Action:** Use existing brand variables (like `--primary-500`) for focus rings instead of generic colors to maintain visual consistency across the application.
