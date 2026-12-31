---
name: gameplay-feature-implementation
description: Implement or change Farm Defense gameplay features from an issue or request. Use the gameplay docs as the design source of truth and keep the change scoped to the existing React, TypeScript, Vite, and Canvas project.
---

# Gameplay Feature Implementation

Use this skill for gameplay mechanics, progression, resources, plants, enemies, waves, and phase behavior.

## Workflow

1. Read the user request or GitHub issue, including its acceptance criteria. Identify the behavior that must change and any explicit non-goals.
2. Read the relevant files in `docs/gameplay/` and `docs/overview/game-overview.md` before changing behavior. Treat these documents as the design source of truth. If they conflict with each other or with the request, report the conflict and follow the user's latest explicit direction.
3. Inspect the current implementation and configuration. Preserve the existing React + TypeScript + Vite + Canvas stack; do not introduce Phaser or another runtime unless requested.
4. Make the smallest coherent implementation that satisfies the requested behavior. Keep tunable plant, enemy, wave, and reward values in the project's configuration where an appropriate configuration already exists.
5. Check affected acceptance criteria and run `npm run build` for code changes when the environment allows. Do not claim a browser playtest unless one was actually performed.
6. Summarize changed behavior, files, verification performed, and any remaining design question.

Keep user-facing game text consistent with the project's existing language choices. Do not silently turn undecided design notes into requirements.
