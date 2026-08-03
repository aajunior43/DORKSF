## 2025-03-05 - Focus States in Brutalist Design System
**Learning:** The project's `.brutal-*` custom utility classes use `outline: none`, completely removing default focus indicators and severely harming keyboard accessibility.
**Action:** Standardize accessible focus states for interactive elements across the app by explicitly appending Tailwind classes: `focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`.
