## 2026-07-28 - Standardize Focus States
**Learning:** The custom brutalist CSS in this project strips default focus indicators (`outline: none`), making keyboard navigation inaccessible. Relying on default outlines is insufficient here.
**Action:** Always manually apply `focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none` to interactive elements using Tailwind utility classes to ensure accessible keyboard navigation while maintaining the brutalist aesthetic.
