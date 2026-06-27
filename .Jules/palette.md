# Palette's Journal - AdobeWork

This journal documents critical UX and accessibility learnings for the AdobeWork project.

## 2025-05-15 - Improving `UrlUploadInput` Focus Management
**Learning:** For UI components that reveal inputs or modals (like `UrlUploadInput`), always apply `autoFocus` to the primary input field. For toggles, use a `ref` and `useEffect` with a 'wasExpanded' tracking ref to restore focus back to the toggle button when the component is collapsed.
**Action:** Implement focus restoration and auto-focus in `UrlUploadInput.tsx`.
