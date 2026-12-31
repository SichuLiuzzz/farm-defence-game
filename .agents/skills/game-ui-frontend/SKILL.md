---
name: game-ui-frontend
description: Design or review the visual presentation of Farm Defense HUD, menus, overlays, and player feedback. Use for game interface direction and polish; do not use for gameplay simulation changes.
---

# Game UI Frontend

Make the interface feel like a farm-defense game and help players understand the current play state. This project uses a Canvas playfield with React/DOM interface elements; preserve that architecture.

## Workflow

1. Identify the player task and the game information needed at that moment: phase, resources, home health, wave, selected tool, and action feedback as relevant.
2. Establish a compact visual direction that fits the existing game art and styles before editing. Reuse existing CSS variables, components, and visual patterns when they fit.
3. Prioritize the playfield and the actions needed to play. Keep labels readable, distinguish active and unavailable controls, and avoid persistent panels that cover useful map space.
4. Put text-heavy controls and information in semantic DOM. Use Canvas for the game world and tightly coupled playfield visuals, not ordinary buttons or long text.
5. Account for desktop and mobile widths, clear feedback after actions, and reduced-motion preferences when adding nonessential animation.
6. Inspect the result in a browser when available. Report visual judgments separately from checks verified by code or build output.

Avoid generic dashboard styling, decoration that competes with play, and visual changes that imply mechanics the game does not implement.
