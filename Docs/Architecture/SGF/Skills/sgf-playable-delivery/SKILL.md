---
name: sgf-playable-delivery
description: Compose SGF gameplay into a runnable Master map, verify the end-to-end player loop, and qualify a cooked Unreal build when the delivery requires it.
---

# Deliver a playable map

Start with the named delivery's rule IDs, Master revision, intended controls, map and acceptance criteria. If staging contributed work, use the game's promotion record to resolve the required assets, plugin revisions and settings. See the [project workflow](../../../ProjectWorkflow.md#promotion-to-master).

1. Configure the map's actual game mode, spawn and possession path, input contexts and required assets. Connect game-owned rules to the native interaction, inventory, UI or other operations in use. Where a rule depends on item ownership or another runtime fact, read it in the operation that decides the outcome.
2. Play the complete scenario with ordinary inputs. Observe the central decision, successful outcome, relevant refusals and retry or cleanup. Record the map, controls, expected and actual results. Run scoped asset validation or the project's targeted Unreal Automation checks when they cover the feature. Use the [command-line checks](../../Commandlets.md) for SGF-specific validation and retain its output beside the play evidence.
3. If the delivery calls for a package, cook and stage the intended target and configuration. Launch the exact native executable, confirm its map and data load, and repeat the slice's essential checks outside the editor. Inspect permitted staged content for release deliveries.

Record the logs, artifact path and observed results in the named delivery. When the results need their own document, create a linked `Validation.md` in that delivery folder. Record which tests were runtime, automated or human play. [Test and package](https://www.westforge.net/sgf/docs/start-here/test-and-package/)
