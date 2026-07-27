## 2024-05-19 - Standardized Keyboard Focus States
**Learning:** The brutalist custom CSS classes in this project suppress default focus indicators, making the site nearly unusable for keyboard-only navigation. Relying on default browser outlines is insufficient here.
**Action:** Always manually apply explicit `focus-visible:ring-*` and `focus-visible:outline-none` Tailwind classes to interactive elements when working with heavily customized brutalist themes in this repo to ensure keyboard accessibility is maintained.
