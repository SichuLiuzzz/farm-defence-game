---
name: game-playtest
description: Run or plan browser smoke tests and visual QA for Farm Defense. Use when asked to verify playability, inspect UI behavior, capture screenshots, or find gameplay-facing regressions; do not claim a playtest without actually running the game.
---

# Farm Defense Playtest

Test the game from the player's point of view. Use browser automation already configured in the repository when available; otherwise use an available browser for a structured manual pass. Do not install a new test framework just to perform an unrequested check.

## Core pass

1. Start the app with `npm run dev` and confirm that the first screen loads without blocking errors.
2. Exercise the MVP loop when those mechanics are present: plant and grow a crop, harvest it, prepare a defense, start a night, observe enemy and defense behavior, and reach a win or loss state when practical. Check the active issue's acceptance criteria rather than assuming every planned mechanic already exists.
3. Check that state and feedback stay in sync: resources update, phase and wave are clear, controls enable or disable appropriately, and end-state actions work.
4. Check the Canvas playfield and DOM UI together at desktop and narrow viewport sizes. Inspect grid alignment, pointer interaction, clipping, overlap, readability, and visible feedback. Capture screenshots when supported.
5. Record concrete findings with severity, reproduction steps, expected and observed behavior, and the likely owning subsystem. Separate verified observations from assumptions and untested cases.

If the full loop cannot be reached reliably or browser tools are unavailable, report the exact limitation and the portions that were checked. Do not label a build as a playtest or infer visual correctness from source inspection alone.
