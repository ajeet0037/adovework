## 2025-05-14 - Focus Management in Disclosure Components
**Learning:** When implementing disclosure patterns (like the "paste URL" toggle), simply showing the input isn't enough for accessibility. Users expect the input to be focused immediately on expansion, and focus to be restored to the trigger button when collapsed. This prevents "focus loss" where a screen reader or keyboard user is left at the bottom of the page or in a null state.
**Action:** Always use a combination of `autoFocus` for expansion and a `useEffect` with a `wasExpanded` ref to restore focus on collapse.
