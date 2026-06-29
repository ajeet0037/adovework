## 2025-05-15 - [Header Accessibility Pattern]
**Learning:** Avoid using `role="menu"` for site navigation headers unless full keyboard management (arrow keys) is implemented. Standard `nav` with links or simple button toggles is more compatible with user expectations.
**Action:** Use `aria-haspopup="true"` and `aria-expanded` on dropdown triggers without overriding the semantic role, ensuring they remain accessible as buttons/links.

## 2025-05-15 - [Visible Focus States]
**Learning:** Interactive elements like the Logo or mobile toggle often lack visible focus indicators in default Tailwind configurations if `outline-none` is applied without a ring alternative.
**Action:** Always pair `focus-visible:outline-none` with `focus-visible:ring-2 focus-visible:ring-primary-500` to maintain keyboard accessibility.
