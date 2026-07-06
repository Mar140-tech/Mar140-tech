# Palette's Journal

## 2026-06-18 - [Accessible Tab Refactor]
**Learning:** Refactoring non-semantic 'div' tabs to 'button' elements requires resetting browser-default properties like 'border' and 'color' to preserve the UI's visual integrity. Implementing the WAI-ARIA Tabs pattern with automatic activation (focus-based switching) significantly enhances the experience for keyboard and screen reader users.
**Action:** Use a complete CSS reset (border: none, color: inherit, etc.) when converting divs to buttons and strictly follow the roving tabindex pattern for keyboard-accessible components.

## 2024-05-22 - [Signal Strength Visuals]
**Learning:** When implementing technical indicators like WiFi signal strength, combining a qualitative label (e.g., "Good") with a visual 4-bar indicator and an ARIA label ensures the data is both glanceable for power users and accessible for screen readers. Using existing CSS classes for micro-components prevents bundle bloat.
**Action:** Always provide quantitative data (dBm) in the ARIA label even if the UI only shows qualitative labels/bars.
