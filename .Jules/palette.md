## 2025-05-25 - Semantic Form Pattern
**Learning:** Informal field structures using `div` and `onclick` handlers on buttons miss out on standard browser features like "Enter to submit" and native validation. Using a semantic `<form>` with proper `label[for]` and `input[id]` associations significantly improves accessibility for screen readers and usability for keyboard users.
**Action:** Always wrap interactive field groups in a `<form>` element, use `id`/`for` for labels, and prefer `onsubmit` over `onclick` for form submission to ensure a standard and accessible user experience.
