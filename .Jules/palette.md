## 2024-07-26 - Keyboard Navigation in Brutalist Design
**Learning:** Custom brutalist CSS classes (like `.brutal-input` and `.brutal-button`) in this project use `outline: none`, completely removing default browser focus indicators, which severely impacts keyboard accessibility.
**Action:** When working with these custom brutalist classes, always explicitly apply Tailwind focus utilities (`focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`) to interactive elements to ensure visual feedback during keyboard navigation.
