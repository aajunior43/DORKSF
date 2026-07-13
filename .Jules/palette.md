## 2024-10-27 - Brutalist Design System Focus States
**Learning:** This project's brutalist design system (specifically the `.brutal-input` and `.brutal-button` classes) uses `outline: none` which entirely removes the default browser focus indicators, breaking keyboard navigation accessibility.
**Action:** Always add explicit focus-visible states using Tailwind classes (`focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`) to all interactive elements when working with these custom brutalist classes to restore keyboard accessibility while maintaining the design language.
