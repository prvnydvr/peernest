## 2024-05-29 - [Avatar Accessibility]
**Learning:** [For non-semantic elements functioning as images (e.g., a `<div>` displaying user initials in an Avatar fallback), assigning `role="img"` alongside an `aria-label` guarantees screen readers interpret and announce them properly as images. Additionally, `title` attributes on these elements provide native hover tooltips.]
**Action:** [When implementing Avatar fallbacks using non-img elements, ensure `role="img"`, `aria-label`, and `title` attributes are included to improve both screen reader accessibility and standard hover interactions.]
