# Palette's Journal - UX & Accessibility Learnings

## 2025-05-15 - Skip to Content Links
**Learning:** "Skip to content" links are a fundamental accessibility requirement for keyboard users, allowing them to bypass repetitive navigation elements. They must be the first focusable element in the DOM and only become visible when focused.
**Action:** Always include a skip link in the root layout that anchors to the primary `<main>` element. Ensure the target has `tabIndex={-1}` and an ID matching the link's `href`.
