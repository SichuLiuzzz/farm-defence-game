---
name: simulation-debugging-verification
description: Diagnose or verify Farm Defense gameplay bugs involving the game loop, phases, crops, enemies, waves, towers, resources, or win and loss state. Use for behavior bugs and regressions, not visual redesigns.
---

# Simulation Debugging and Verification

## Workflow

1. Read the relevant gameplay design documents and identify the expected behavior before editing code.
2. Trace the smallest path from player action or timer tick to the incorrect state. Inspect state initialization, transitions, update ordering, and the code that renders the result.
3. Reproduce the issue from available evidence. If it cannot be reproduced, state that and distinguish likely causes from confirmed causes.
4. Fix the root cause with a focused change. Preserve invariants such as valid phase transitions, one-time rewards, nonnegative resources and health, and consistent entity removal when these apply to the requested behavior.
5. Verify with checks that already exist in the repository. The current package build command is `npm run build` (TypeScript build followed by Vite build). Do not assume a test runner or browser automation package exists; inspect project scripts and dependencies first.
6. Report the reproduction, cause, fix, and evidence. Label behavior as unverified when it was not run in the browser or game.

Do not invent test output, screenshots, playtest observations, or performance measurements. Avoid unrelated refactors while fixing a gameplay defect.
