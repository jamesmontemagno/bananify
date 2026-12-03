# Change Log

## Unreleased

- Theme native editor widgets, including the Agents window PR/checks/Autopilot popup and its tabs, instead of falling back to stock gray surfaces.

## 0.2.1

- Coordinate Agents window session, chat, input, and status colors across all themes.
- Fix active chat backgrounds so they use the editor surface instead of the selection color.

## 0.2.0

- Declare Agents window compatibility so supported VS Code builds include all four Bananify themes instead of filtering out the extension.
- Add an Agents window activation smoke test and document the explicit user opt-in needed by older builds.

## 0.1.3

- Rename the Marketplace display name to **Bananify for VS Code**.
- Replace separate pause and restore actions with one clear **Start or Stop Banana Party** action.
- Show the current **1 banana** through **5 bananas** level directly on the density control.

## 0.1.2

- Refresh all four themes with coordinated frame palettes for VS Code's classic and modern layouts.
- Add explicit Command Center, Secondary Side Bar, panel, tab, menu, notification, input, scrollbar, inactive-window, and keyboard-focus states.
- Enable semantic highlighting while preserving the themes' existing TextMate syntax palettes.

## 0.1.1

- Add selected-monkey encouragement on editor decoration hover and a banana icon on the Party tab.
- Add opt-in banana file badges for visible workspace files, cleared when paused or restored.
- Remove maintainer publishing instructions from the Marketplace/VSIX README.
- Fix the Marketplace README screenshot URL for the extension's repository subfolder.
- Shrink the Explorer troop, falling bananas, and controls without changing the full-size Party tab.
- Make click/tap bursts visible above the party card and add a keyboard-accessible More bananas button.
- Bound burst timers as well as artwork, clear bursts when stopped or hidden, and keep reduced-motion bursts at the tapped position.

## 0.1.0

- Add opt-in banana decorations with five density levels.
- Add four optional banana and monkey color themes.
- Add shared Banana Party views in Explorer and an editor tab featuring Mooch, Sebastian, and Henry.
- Add a compact three-monkey Explorer layout and bounded click-triggered banana bursts.
- Add varied, deterministic line and gutter art at maximum default density, restrained status motion, and optional save/task celebrations.
