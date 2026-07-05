# Palette's Journal

## 2026-06-18 - [Accessible Tab Refactor]
**Learning:** Refactoring non-semantic 'div' tabs to 'button' elements requires resetting browser-default properties like 'border' and 'color' to preserve the UI's visual integrity. Implementing the WAI-ARIA Tabs pattern with automatic activation (focus-based switching) significantly enhances the experience for keyboard and screen reader users.
**Action:** Use a complete CSS reset (border: none, color: inherit, etc.) when converting divs to buttons and strictly follow the roving tabindex pattern for keyboard-accessible components.

## 2026-07-05 - [Visual Signal Strength Indicators]
**Learning:** When adding qualitative labels (e.g., 'Excellent') to technical data like WiFi signal strength, keeping the original quantitative value (dBm) visible prevents technical regression for expert users. Using 'role="img"' with a descriptive 'aria-label' on a container provides a clean, single announcement for screen readers while 'aria-hidden="true"' on decorative bars avoids redundancy.
**Action:** Always pair visual indicators with both human-readable labels and raw data when appropriate, and use consolidated ARIA labels for complex visual components.
