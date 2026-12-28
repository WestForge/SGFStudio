---
name: sgf-item-setup
description: Create an SGF item archetype and verify its primary asset ID, native grant or pickup, inventory instance identity, quantity, and refusal behavior.
---

# Set up an item

Resolve the item rules, stack limit, acquisition route, intended owner, and whether the item needs a world representation. Use the Item Designer creation flow under **SGF > Project Dashboard**. Author the archetype in the project's scanned item folder, then resolve the resulting `StormItemArchetype` primary asset ID.

- For a grant, point the game's grant path at the definition and inspect the resulting inventory entry. For a world pickup, use the native pickup and interaction composition supported by the selected SGF revision. Configure stock, eligible recipient and world presentation as required by the rule.
- The archetype ID describes the kind of item. The inventory result identifies the actual instance and quantity. Channel the request through the native inventory operation and read the resulting state for feedback.
- On a named map, verify the item resolves, attempt the normal grant or pickup, and check identity and quantity. Exercise an applicable refusal such as out-of-range pickup, exhausted stock or full inventory. Check source and destination state before and after. Verify any promised reset or restock behavior.

Record the archetype and pickup asset paths, map, input or operation, native result and observed state. [StormItems](https://www.westforge.net/sgf/docs/modules/items/#stormitems) · [StormInventory](https://www.westforge.net/sgf/docs/modules/items/#storminventory)
