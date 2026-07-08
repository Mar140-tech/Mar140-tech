# Palette's Journal

## 2026-06-18 - [Accessible Tab Refactor]
**Learning:** Refactoring non-semantic 'div' tabs to 'button' elements requires resetting browser-default properties like 'border' and 'color' to preserve the UI's visual integrity. Implementing the WAI-ARIA Tabs pattern with automatic activation (focus-based switching) significantly enhances the experience for keyboard and screen reader users.
**Action:** Use a complete CSS reset (border: none, color: inherit, etc.) when converting divs to buttons and strictly follow the roving tabindex pattern for keyboard-accessible components.

## 2026-07-08 - [Centralized Notification Icons & Signal Visualization]
**Learning:** Consolidating status icon logic within 'showNotification' ensures UI consistency and prevents visual duplication (e.g., double emojis) when called from different parts of the app. Using 'document.createTextNode' alongside 'createElement' for notifications provides a safe way to inject dynamic content while strictly preventing XSS.
**Action:** Always use safe DOM manipulation for dynamic notifications and centralize icon mapping to maintain a single source of truth for status feedback.
