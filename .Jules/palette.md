## 2025-05-15 - [Skip to Main Content Link]
**Learning:** Adding a "Skip to main content" link is a critical first step for keyboard accessibility in applications with complex, sticky headers. It must be the first focusable element in the DOM and requires a matching ID and `tabIndex={-1}` on the target container to ensure proper focus shift in all browsers.
**Action:** Always check for a skip link in the root layout when working on accessibility; if missing, implement it using `sr-only` and `focus:not-sr-only` patterns.
