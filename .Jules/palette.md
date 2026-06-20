# 🎨 Palette's Journal

## 2025-05-15 - Accessible Toggles and Focus Management
**Learning:** When creating toggleable UI elements (like expanding search bars or URL inputs), simply toggling visibility isn't enough for a great UX. For accessibility, `aria-controls` requires the target ID to be present in the DOM even when hidden (use CSS `hidden` instead of conditional rendering). For usability, focus must be moved to the newly revealed input and returned to the trigger when closed.
**Action:** Always use `useId` for stable ARIA associations. Use a `wasExpanded` ref with `useEffect` to manage focus restoration to the trigger button. Prefer Tailwind's `hidden` class over React conditional rendering for `aria-controls` targets.
