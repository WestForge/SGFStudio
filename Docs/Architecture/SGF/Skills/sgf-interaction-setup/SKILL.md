---
name: sgf-interaction-setup
description: Connect a player's use action to a native StormInteraction target and verify targeting, eligibility, refusal, side effects and player feedback.
---

# Set up a world interaction

Use the GDD rule to define the request, accepted result, refusal cases and feedback. Choose the actual interactor, target and target-selection path for the map. Reuse the project's normal input and StormInteraction dispatch.

1. Wire the selected revision's interactable contract to the target. Configure range and line of sight where the rule calls for them. Put ownership, lock or other game eligibility checks in the authoritative operation. Use the native result to drive the prompt or failure feedback.
2. Test using actual inputs at a valid target. Exercise an applicable out-of-range, locked, missing-item or stale-target request and check the resulting state. Where a request can repeat, cancel or race, confirm that the outcome and cleanup match the GDD.
3. If interaction changes a shared fact in multiplayer, exercise the same action and refusal through the intended client and host or server. Record the authoritative state and the observations on the remote client.

Name the map, target, request and results in the delivery. [StormInteraction](https://www.westforge.net/sgf/docs/modules/gameplay/#storminteraction) · [Multiplayer pickup recipe](https://www.westforge.net/sgf/docs/recipes/multiplayer-inventory/)
