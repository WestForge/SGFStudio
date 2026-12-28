---
name: sgf-ui-setup
description: Author an SGF HUD, menu or modal using StormUI and CommonUI, then verify the player's data, input, focus, Back and lifecycle behavior.
---

# Set up an SGF screen

Identify what the player needs to see or do, the local player who owns the screen, and when it opens and closes. Inspect the project's root layout, registered layers and widget registry in the selected revision.

1. Create or reuse the project widget, give it a screen tag and register it against a layer that the actual root layout supplies. Read gameplay state and results through the existing game data source. Use CommonUI's active widget configuration for focus, input mode and Back.
2. Open the screen through the real game flow. Verify the expected focus, navigation and displayed state. Exercise Back, a supported modal stack and reopen as applicable. Confirm gameplay control returns when the screen closes.
3. Test with the required devices and local-player layouts. Use standalone play when the Editor consumes a binding such as Escape. Exercise cancellation, map travel or player removal when they affect screen lifetime.

Record the widget and registry paths, input steps and observations. [UI layers recipe](https://www.westforge.net/sgf/docs/recipes/ui-layers/) · [StormUI](https://www.westforge.net/sgf/docs/modules/ui/#stormui)
