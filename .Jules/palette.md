## 2024-05-19 - Missing ARIA Labels on Icon-only buttons in Product Showcase
**Learning:** Found multiple instances in `product-showcase.tsx` where icon-only buttons lacked descriptive labels, significantly reducing accessibility for screen reader users. The specific instances were `ArrowUp` and `Plus` icon buttons that were visually clear but programmatically unlabeled.
**Action:** Always add `aria-label` and `title` attributes to `<button>` elements containing only icons to ensure both screen readers and hover states provide adequate context to users.
