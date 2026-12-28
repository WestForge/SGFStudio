# SGF skills

Use these shared Markdown recipes to direct the work of an assistant or a person. The recipe identifies the project, authoring steps and validation. Use the [command-line tools](../Commandlets.md) for the checks that can run without the editor. Start with the [studio workflow](../../../Workflow.md) to see how the skills fit together.

## Game design and delivery

| Skill | Output |
| --- | --- |
| [Get a game started in SGFStudio](../../../Design/Skills/sgf-onboard-game/SKILL.md) | A guided start from the game's vision or existing Markdown, through design review, SGF fit and Unreal setup |
| [Design the game](../../../Design/Skills/sgf-design-game/SKILL.md) | A game-owned GDD covering vision, concept, constraints, input, support, scope and rules |
| [Plan a playable delivery](../../../Delivery/Skills/sgf-plan-delivery/SKILL.md) | A roadmap and phased plan for the first meaningful slice or next feature |
| [Promote work to Master](../../../Delivery/Skills/sgf-promote-delivery/SKILL.md) | A staged change integrated into Master with its dependencies and baseline checks |

## Build the playable loop

| Skill | Output |
| --- | --- |
| [Set up an SGF project](sgf-project-setup/SKILL.md) | A named Unreal project created or configured for the game, registered as Master or staging, with a dependency and Editor smoke check |
| [Set up a character](sgf-character-setup/SKILL.md) | A playable pawn or ready NPC with a project-owned definition and appearance |
| [Set up player input](sgf-input-setup/SKILL.md) | Game actions, bindings and contexts verified on supported devices and through game state changes |
| [Set up a camera](sgf-camera-setup/SKILL.md) | A wired camera profile with the game's required views |
| [Set up an item](sgf-item-setup/SKILL.md) | A resolvable item archetype and one verified grant or pickup |
| [Set up equipment and presentation](sgf-equipment-setup/SKILL.md) | An item with a validated equipment slot and, where required, a held or worn representation |
| [Set up a world interaction](sgf-interaction-setup/SKILL.md) | A target driven through StormInteraction with verified success and refusal |
| [Set up an SGF screen](sgf-ui-setup/SKILL.md) | A HUD, menu or modal that works with the game's CommonUI input, focus and Back |
| [Deliver a playable map](sgf-playable-delivery/SKILL.md) | An integrated Master map or package with launch and play evidence |

## Add what the game needs

| Skill | Output |
| --- | --- |
| [Set up combat](sgf-combat-setup/SKILL.md) | Melee or firearm combat with verified hits, defence and refusals |
| [Set up an encounter](sgf-encounter-setup/SKILL.md) | NPCs that notice, move, take turns and fight, with a win, a loss and a clean reset |
| [Set up multiplayer](sgf-multiplayer-setup/SKILL.md) | The same accepted and refused result seen by the server and every player |
| [Set up persistence or travel](sgf-save-and-travel/SKILL.md) | A verified save and restore or map transition with readiness and cleanup evidence |

For each recipe, use the active delivery, the chosen `.uproject` and the installed SGF version. Resolve paths to real assets before changing or promoting them. Record the result against the named project. [SGF documentation](https://www.westforge.net/sgf/docs/)
