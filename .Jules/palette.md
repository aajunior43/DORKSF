## 2025-03-09 - Accessible Focus States in Brutalist Design System
**Learning:** Custom brutalist CSS classes (like `.brutal-input` and `.brutal-button`) frequently use `outline: none` to remove default browser styles, which completely breaks keyboard navigation visibility.
**Action:** Standardized accessible focus states using Tailwind's `focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none` and added Portuguese `aria-label` attributes to icon-only buttons to ensure they remain functional for screen readers.
