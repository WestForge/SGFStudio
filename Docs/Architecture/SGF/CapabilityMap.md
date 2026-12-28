# SGF capability map

Use this map to find which part of SGF 2.2 can support a game mechanic, and what the game still owns. Confirm the details in the linked documentation and in the project's installed version.

| The game needs | Start with | The game still owns |
| --- | --- | --- |
| Players and NPCs with bodies, outfits and views | [Characters, camera and animation](https://www.westforge.net/sgf/docs/modules/characters/) | Meshes, animation clips and tuning |
| Climbing, vaulting, ladders and ledges | [Traversal](https://www.westforge.net/sgf/docs/modules/traversal/) | Level layout, routes and climbing animation |
| Controls, abilities and interaction | [Input, abilities, combat and damage](https://www.westforge.net/sgf/docs/modules/gameplay/) | Verbs, bindings and rules |
| Melee, firearms, stats and injuries | [Combat modules](https://www.westforge.net/sgf/docs/modules/gameplay/#stormcombat) | Moves, balance and combat animation |
| Items, inventory, equipment and weapons | [Items](https://www.westforge.net/sgf/docs/modules/items/) | Item list, art and economy |
| NPCs that notice, decide, move and fight | [StormAI](https://www.westforge.net/sgf/docs/modules/ai/) | Behaviour choices, roles and encounter rules |
| Stopping or slowing time for chosen targets | [Time effects](https://www.westforge.net/sgf/docs/modules/time/) | When and why time changes |
| Spawning, population, levels and saving | [World](https://www.westforge.net/sgf/docs/modules/world/) | Maps, objectives and what a save promises |
| Menus, prompts, settings and audio | [UI](https://www.westforge.net/sgf/docs/modules/ui/) | Screens, style, sound and wording |

## Limits to plan around in 2.2

- SGF 2.2 targets Unreal Engine 5.9 on Windows (Win64).
- Time effects do not reach physics objects.
- Actors spawned during play are not saved automatically. The game must record and recreate them.
- Animation clips and character meshes are not included. See [what SGF includes](ProjectSetup.md#what-sgf-includes).
- NPCs do not learn by themselves. If creatures should remember or adapt, the game stores what they learned and uses it to change their choices. Prototype this early.
- Some custom connections, including parts of saving and settings, need C++.

When SGF has no matching capability, record the mechanic as game-owned and check it with a small prototype. The [skill index](Skills/README.md) has the setup steps.
