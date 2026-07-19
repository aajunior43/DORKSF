## 2025-02-12 - Restoring focus visibility with brutalist design
**Learning:** Brutalist custom classes like .brutal-button that use outline:none remove native focus indicators, creating severe accessibility barriers for keyboard users.
**Action:** Always append Tailwind's focus-visible utilities (e.g. focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none) when using .brutal-* components to restore accessible keyboard navigation.
