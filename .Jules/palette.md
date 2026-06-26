## 2025-05-14 - Improve accessibility and focus management in UrlUploadInput
**Learning:** For UI components that reveal inputs (like URL paste inputs), it's critical to manage focus for keyboard users. Auto-focusing the revealed input and restoring focus to the trigger button on close ensures a seamless experience for screen reader and keyboard-only users.
**Action:** Always implement `ref` and `useEffect` with a 'wasExpanded' tracking ref to manage focus transitions when toggling visibility of input elements. Add `aria-expanded` and `aria-controls` to the trigger elements.
