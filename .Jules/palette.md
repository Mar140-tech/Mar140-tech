# Palette's Journal

## 2026-06-18 - [Accessible Tab Refactor]
**Learning:** Refactoring non-semantic 'div' tabs to 'button' elements requires resetting browser-default properties like 'border' and 'color' to preserve the UI's visual integrity. Implementing the WAI-ARIA Tabs pattern with automatic activation (focus-based switching) significantly enhances the experience for keyboard and screen reader users.
**Action:** Use a complete CSS reset (border: none, color: inherit, etc.) when converting divs to buttons and strictly follow the roving tabindex pattern for keyboard-accessible components.

## 2026-06-19 - [Signal Strength Visualization]
**Learning:** Providing qualitative labels (e.g., 'Excellent') alongside technical dBm values improves interface intuitiveness for all users without sacrificing technical precision. Using 'role="img"' with a descriptive 'aria-label' on a container, while marking decorative bars and redundant text with 'aria-hidden="true"', creates a robust and clean experience for screen reader users.
**Action:** Always pair technical metrics with human-readable categories and use the WAI-ARIA 'img' role pattern for multi-part visual indicators.
