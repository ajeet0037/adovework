## 2025-03-05 - [Visual Focus Indicator Clipping in Element Screenshots]
**Learning:** Programmatic element-level screenshots (`element.screenshot()`) in Playwright clip out elements drawn outside the bounding box, such as CSS focus rings (`focus-visible:ring-2 focus-visible:ring-offset-2`). To correctly verify visual focus indicators in tests, use page-level or viewport screenshots (`page.screenshot()`) instead.
**Action:** Always verify keyboard focus styles on interactive elements by using page screenshots and simulating the keyboard 'Tab' navigation flow to active states.
