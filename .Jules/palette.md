## 2026-05-21 - Adding accessibility labels to Avatars and Buttons
**Learning:** For avatars, if there's a fallback `div` containing initials when an image isn't available, providing an `aria-label` (and potentially `role="img"`) on the `div` ensures screen readers can identify the user. For form buttons, ensuring `type="submit"` is explicitly set improves accessibility and standardizes form behavior.
**Action:** When creating Avatar components with image fallbacks, always remember to add `alt` text to the image and an `aria-label` to the fallback container.
