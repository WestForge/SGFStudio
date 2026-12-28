---
name: sgf-save-and-travel
description: Verify an SGF save, restore or level travel flow with explicit durable state, destination readiness and cleanup after refusal or interruption.
---

# Set up persistence or travel

Read what the game promises to keep, restore or reset at a checkpoint or map change. Identify the authoritative actor or subsystem for each fact and the maps in the actual package. Apply the parts of this skill relevant to the delivery.

- **Save and restore.** Use the selected StormSave participant and identity contracts. Stamp authored identities through the Editor tools, then run `StormSaveValidate` on the actual saved map roots. Save known state, change the live state, restore from the intended entry point and compare the actual restored state. Exercise a missing or incompatible record and verify the planned recovery. Include level streaming where the game requires it. SGF 2.2 restores authored actors with stable identities. Actors spawned during play need game-owned handling. [Command-line checks](../../Commandlets.md)
- **Travel and loading.** Use the chosen StormLevels definitions or project travel path. Verify the destination asset, cook inclusion, authority and readiness at the destination. When used, connect StormLoadingScreen and the local UI to observed readiness and the result of the travel request. Test failure or cancellation and check that loading and input recover.

Record identity, destination, package, target, authority and actual result. [StormSave](https://www.westforge.net/sgf/docs/modules/world/#stormsave) · [StormLevels](https://www.westforge.net/sgf/docs/modules/world/#stormlevels) · [Loading screens](https://www.westforge.net/sgf/docs/modules/world/#stormloadingscreen)
