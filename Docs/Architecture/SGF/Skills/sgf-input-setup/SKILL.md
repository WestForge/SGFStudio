---
name: sgf-input-setup
description: Translate a game's input and support design into SGF and Enhanced Input actions, contexts and bindings, and verify gameplay and menu transitions on the supported devices.
---

# Set up player input

Use the GDD's action list, devices and control states. Find the actual controller, possessed pawn and local-player input paths. Record which owner enables each context for gameplay, UI, vehicles or other roles that matter to the delivery.

1. Create or extend project-owned Enhanced Input actions and mapping contexts. Use the selected revision's StormInput config and binding or context facilities where the host provides them. Preserve existing action tags and context ownership when extending a project.
2. Make transitions explicit. Verify who adds and removes each context on possession, respawn, role changes and teardown. For overlays and menus align with the project's CommonUI focus and input configuration. Route networked actions through the authoritative gameplay capability.
3. Play with the supported devices and exercise the contexts that overlap. Confirm default controls, priority, focus, pause and Back. When possession or remapping is in scope, check the new bindings work and retired bindings stop firing.

Record the affected actions, contexts, hosts and input observations in the active delivery. [StormInput](https://www.westforge.net/sgf/docs/modules/gameplay/#storminput) · [Input prompts](https://www.westforge.net/sgf/docs/modules/ui/#storminputprompts) · [UI layers](https://www.westforge.net/sgf/docs/recipes/ui-layers/)
