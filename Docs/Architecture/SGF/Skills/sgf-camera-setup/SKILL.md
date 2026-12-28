---
name: sgf-camera-setup
description: Configure an SGF camera for a Humanoid or custom pawn and verify default views, collision, first-person presentation, and the required transition or possession paths.
---

# Set up a camera

Start from the game's required framing, aim and input, camera modes and view transitions. Identify the active map's game mode, the possessed pawn, and its player controller and camera manager. Work from the host path used by the selected revision.

- For the native Humanoid, check the compatible controller and the pawn's Storm Camera mode profile. Configure mode tags, anchor and view offsets, FOV, collision and blend settings. When using first person, check the Actor Definition's camera capability and its separate StormFirstPerson profile for arms and held-item presentation.
- For a custom pawn using StormCamera, configure a Storm Camera component, assign its `UStormCameraProfile`, and route the requested modes through the controller's compatible camera manager. Verify the mode and input context with the actual pawn. `UStormCameraProfile` is referenced directly. First-person primary assets may need the relevant scans.
- Use the game's normal controls on a representative map. Verify the default view, framing in motion, collision near an obstruction and return from every required mode or view target. When the feature involves possession or respawn, verify the new pawn resolves its intended view and the old camera stops influencing it.

Record the map, pawn, controller, mode and profile assets, and observed transitions. [StormCamera](https://www.westforge.net/sgf/docs/modules/characters/#stormcamera) · [Give a player control](https://www.westforge.net/sgf/docs/start-here/create-a-character/#3-give-a-player-control)
