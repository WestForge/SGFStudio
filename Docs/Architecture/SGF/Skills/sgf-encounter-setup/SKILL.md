---
name: sgf-encounter-setup
description: Compose an SGF encounter with spawned NPCs, senses, attack turns, squads and traversal, and verify it can be won, lost and reset.
---

# Set up an SGF encounter

Define what starts the fight, what the player must decide, how it ends and what happens on retry. The game owns the encounter's rules and result. SGF supplies the NPCs' senses, choices, movement and combat.

1. Start with one NPC. Give it one target to notice, one place to go and one action to take. Use **SGF > AI Asset Browser** to find existing action sets and configurations before making new ones.
2. Add combat. Give the NPC the same kind of moves and weapon setup the player uses, then tune its attack, guard and reposition habits.
3. Add a second and third NPC. Set how many may attack the player at once. Check that a fallen or interrupted NPC gives up its turn. Add a squad order such as hold, retreat or rally when the design needs one.
4. Add routes. Where a walking path cannot reach the player, author a traversal link such as a ladder, vault, ledge or gap and supply its animation. Block the link and check what the NPC does next.
5. Control numbers. Use spawn points and a population limit, and check that defeated NPCs free their place.

Play the encounter with normal controls. Win it, lose it, then reset and check nothing is left over. When an NPC does something odd, check its recorded reasons before changing the tuning. Record the map, assets, scenario and results.

[AI modules](https://www.westforge.net/sgf/docs/modules/ai/) · [Team combat recipe](https://www.westforge.net/sgf/docs/recipes/team-combat/) · [AI traversal recipe](https://www.westforge.net/sgf/docs/recipes/ai-traversal/) · [Spawning and population](https://www.westforge.net/sgf/docs/modules/world/#stormspawn)
