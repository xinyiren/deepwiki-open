## 2025-05-14 - [Accessibility in Icon-only Elements]
**Learning:** Several interactive elements in the application use icons without descriptive text or ARIA labels, making them inaccessible to screen reader users.
**Action:** Always provide `aria-label` for icon-only buttons and links, and use `aria-pressed` or `aria-selected` to communicate toggle states.
