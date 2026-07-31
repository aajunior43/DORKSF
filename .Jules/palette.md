## 2024-03-01 - Focus State Accessibility with custom styles
**Learning:** Custom UI classes in this codebase (like `.brutal-input` and `.brutal-button`) utilize `outline: none` for styling, which completely removes the default browser focus indicators, breaking keyboard navigation accessibility.
**Action:** Always verify keyboard focus states when working with `.brutal-*` elements and apply explicit Tailwind focus classes like `focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none` to ensure interactive elements remain fully accessible to keyboard users.
