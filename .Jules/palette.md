## 2024-05-18 - Standardized Focus States for Brutalist UI
**Learning:** The `.brutal-*` custom CSS classes use `outline: none`, completely removing default focus indicators and severely hindering keyboard navigation accessibility.
**Action:** Apply Tailwind's `focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none` classes to interactive elements like inputs and buttons to ensure a visible, accessible focus state that aligns with the brutalist aesthetic.
