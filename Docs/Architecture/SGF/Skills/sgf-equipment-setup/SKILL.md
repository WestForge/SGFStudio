---
name: sgf-equipment-setup
description: Configure compatible SGF slots, loadouts, equip and unequip behavior, and optional held or worn presentation for an item already backed by inventory.
---

# Set up equipment and presentation

Start with an item that resolves and an inventory owner that exposes the required equipment integration. Identify the actual slot tags, compatible item archetypes, and rules for replacement and unequip. Configure the project-owned slot configuration, item-to-equipment catalog and equipment profile. Add a loadout entry when the game equips an item at startup.

- Use the owning inventory and equipment operations. For a starter loadout, provide the owned item through the grant separately and verify which instance the loadout selects.
- Attach presentation to settled equipment state. For native held-item presentation, verify the host exposes and initializes the held-items capability, its attachment target and the presentation catalog. An appearance mapping is a separate concern for worn parts. Choose the path that matches the desired visible result.
- Verify that equip and unequip retain the native instance ID and place it in the intended destination. Try a relevant incompatible slot, occupied destination or stale request. Compare native snapshots and check presentation follows the accepted result. Exercise cleanup on retry or reinitialization when required by the game.

Record the slot, archetype, profile and visual asset paths and the observed success and refusal results. [StormEquipment](https://www.westforge.net/sgf/docs/modules/items/#stormequipment) · [Held-item animation](https://www.westforge.net/sgf/docs/modules/characters/#stormitemsanimationadapter)
