## 2026-07-22 - Brutalist Custom Styling Breaks Focus States
**Learning:** Custom UI styling like `outline: none` used in the Brutalist design system completely removes default focus indicators, making the application inaccessible for keyboard users.
**Action:** Always manually reinstate accessible focus states using a standard combination of Tailwind utilities (`focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`) on all interactive elements (`.brutal-input`, `.brutal-button`) to ensure WCAG compliance while maintaining the aesthetic.
