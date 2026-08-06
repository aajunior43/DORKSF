## 2025-02-09 - Brutalist CSS Focus States
**Learning:** The .brutal-* CSS classes in this project use outline: none, stripping away default browser focus indicators, which severely harms keyboard accessibility.
**Action:** Standardize accessible focus states for interactive elements using Tailwind classes: focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none.
