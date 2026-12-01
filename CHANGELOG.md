# Changelog

## 0.2.1 — 2026-12-01

### Fixed
- Long URLs and tab titles in Archived Tabs and Protected Tabs no longer stretch the page — they now truncate with a fade at the edge instead.
- Tabs no longer close in the wrong Chrome window when you're working across multiple windows. Only the window you're actively using counts down, and switching back to a window gives it a fresh countdown instead of resuming a stale one.

## 0.2.0 — 2026-10-08

### Fixed
- Duplicate Tabs erase button now actually closes duplicates. The newest tab in each duplicate group is kept; pinned, protected, or audio-playing tabs are never closed, and the Home screen tells you when that happens.
- The options page no longer clips its layout at small window widths — below 640px wide, the window scrolls horizontally instead of squeezing tiles and inputs into each other.

### Changed
- The active-page indicator under "Home" / "Tab Management" now slides between the two instead of popping into place.
