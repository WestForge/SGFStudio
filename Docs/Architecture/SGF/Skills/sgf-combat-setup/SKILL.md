---
name: sgf-combat-setup
description: Set up melee or firearm combat in SGF with shared damage, and verify a hit, a defended hit and a refused action.
---

# Set up combat

Read the GDD's combat rules. Name the first attack, its cost, its counter and what a successful hit changes. Start with one weapon and one opponent.

1. Set up the fighter, profile, weapon and moves in **Tools > Storm Combat Workbench**. Supply the attack and reaction animations, because SGF does not include them. Preview the timing before testing in play. After saving, run the [combat check](../../Commandlets.md) and fix what it reports.
2. Connect damage. Choose the profile that turns an accepted hit into a change in health, posture or a body region. Use the same rules for melee and firearms where the design calls for it.
3. Play the exchange. Land a hit, have one defended, then try an attack that should be refused, such as one without enough stamina. Check that each hit is counted once.
4. Exercise the results the design promises, such as a stagger, knockdown, injury or recovery. Give an NPC the same moves and compare the outcome.

Record the map, assets, inputs and observed result for each case. [Combat and damage modules](https://www.westforge.net/sgf/docs/modules/gameplay/#stormcombat) · [Stats and damage recipe](https://www.westforge.net/sgf/docs/recipes/stats-and-damage/) · [Weapons](https://www.westforge.net/sgf/docs/modules/items/#stormweapons)
