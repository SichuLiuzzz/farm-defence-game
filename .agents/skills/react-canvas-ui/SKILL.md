---
name: react-canvas-ui
description: Change the React interface or Canvas interaction layer in Farm Defense. Use for HUD, toolbar, map input, grid rendering, layout, responsive behavior, or accessibility work; use game-ui-frontend for visual direction and presentation review.
---

# React and Canvas UI

Keep the project's current division of responsibilities: React and DOM elements handle controls, status, messages, and overlays; Canvas draws the interactive farm playfield.

## Workflow

1. Inspect the existing component, styles, and game state before changing the UI. Read relevant gameplay docs when a control or status display represents a game rule.
2. Keep the UI change scoped. Do not move gameplay rules into drawing code or add a new rendering framework without a user request.
3. For pointer-to-grid input, account for the Canvas element's displayed size relative to its internal width and height. Keep hit testing and drawing aligned at non-default viewport sizes.
4. Make selected tools, disabled actions, phase changes, errors, and end states visible and understandable. Keep important controls usable with keyboard input where practical; do not rely on color alone for state.
5. Check desktop and narrow viewport layouts when available. Run `npm run build` for code changes when possible, and report any visual behavior that could not be checked in a browser.

Prefer semantic DOM controls for buttons and text. Keep Canvas rendering focused on the playfield and coordinate overlays with React state deliberately.
