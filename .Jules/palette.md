# Palette's Journal

## 2026-06-18 - [Accessible Tab Refactor]
**Learning:** Refactoring non-semantic 'div' tabs to 'button' elements requires resetting browser-default properties like 'border' and 'color' to preserve the UI's visual integrity. Implementing the WAI-ARIA Tabs pattern with automatic activation (focus-based switching) significantly enhances the experience for keyboard and screen reader users.
**Action:** Use a complete CSS reset (border: none, color: inherit, etc.) when converting divs to buttons and strictly follow the roving tabindex pattern for keyboard-accessible components.

## 2026-07-03 - [Consolidated Notification UX]
**Learning:** Moving status icon logic (✅, ❌, ℹ️) into a centralized `showNotification` helper ensures visual consistency across the app and simplifies calling code. Combining icons with `aria-live="polite"` and safe DOM manipulation (using `textContent` for messages) prevents both XSS and redundant screen reader announcements.
**Action:** Always use a central notification dispatcher with pre-defined status mappings and strictly separate decorative icons from technical message content.
