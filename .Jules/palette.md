## 2024-05-25 - Accessible Avatars and Forms
**Learning:** Avatar components used as sole interactive content (like in profile links) must have descriptive `alt` text or `aria-label`s to be screen reader accessible. Additionally, form buttons require explicit `type="submit"` attributes to ensure consistent behavior across different browsers and assistive technologies.
**Action:** Always provide `alt={name}` for images and `aria-label={name}` for fallback initials in Avatar components, and add `type="submit"` to form submission buttons.
