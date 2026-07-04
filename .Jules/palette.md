## 2024-07-04 - Brutalist Styling Breaks Keyboard Focus
**Learning:** The custom brutalist classes `.brutal-input` and `.brutal-button` in `index.html` use `outline: none`, completely removing the default focus rings on interactive elements. This causes a severe accessibility issue for keyboard users who lose visual tracking.
**Action:** Always add standardized accessible focus states to these brutalist interactive elements using Tailwind utility classes (`focus-visible:ring-4 focus-visible:ring-black focus-visible:outline-none`) to preserve aesthetics while fixing accessibility.
