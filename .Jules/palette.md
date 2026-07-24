## 2024-07-24 - Brutalist UI Keyboard Accessibility
**Learning:** The custom `.brutal-*` CSS classes use `outline: none`, completely removing visual focus indicators for keyboard navigation. This creates a critical accessibility blocker for power users and users reliant on keyboards.
**Action:** Always append standardized Tailwind focus classes (`focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`) to interactive elements using these brutalist styles to restore accessible focus states while maintaining the design aesthetic.
