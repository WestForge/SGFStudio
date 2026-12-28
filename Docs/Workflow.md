# Designing and delivering an SGF game

The game owner chooses the player-facing direction, scope and release commitments and decides whether a delivery meets its goal. The design lead helps explore choices, writes and maintains the GDD, and works with whoever will build and validate each delivery. One person or assistant can cover several of those responsibilities.

Use the [onboarding skill](Design/Skills/sgf-onboard-game/SKILL.md) to start with the game name and vision or an existing Markdown design, review the GDD, and reach project setup when the game is ready for it.

## From vision to a full design

| Pass | Work through | Capture in the GDD |
| --- | --- | --- |
| Vision | Audience, play context, player fantasy, what holds attention and why this game is worth making | A short promise, pillars that guide trade-offs and the constraints the owner already knows |
| Concepts | Compare credible ways to deliver the vision. Walk through the first few minutes, the main player decision, and the consequences in each approach. Use an existing build as evidence when available. | Chosen concept, core loop, reasons for the choice and questions that could change it |
| Full design | Follow play from launch and onboarding through the first outcome, repeat play and exit or resume. Cover rules, states, edge cases, controls and camera, modes, content, presentation, onboarding and accessibility. | The whole-game scope, support matrix, exclusions, budgets, rule IDs and how uncertain choices will be resolved |

For a solo or small project, keep the first draft short. Fill in the vision, core loop, the rules for the first slice, controls, scope and open decisions. Leave the rest until the first slice has been played.

Define the verbs before choosing bindings. Check which inputs the player needs during gameplay, menus, state changes and recovery. Agree on platforms, devices, player count, network modes, pause, saving and resume where relevant. Record content quantities and production limits so the scope can be estimated and cut intelligently.

Use the [game design skill](Design/Skills/sgf-design-game/SKILL.md) to create or update `Docs/Design/GDD.md` in the game workspace. Make a full pass across the game, then detail the mechanics and constraints that affect the first slice or are costly to reverse. Capture the best current assumptions and the decision or experiment that would change each one. Put deeper specs under `Docs/Design/Systems/` and content plans under `Docs/Design/Content/` as needed. Ask the owner about decisions that materially change the experience, support or scope. Proceed with routine work within those decisions.

## Choose the first meaningful slice

Define the smallest playable scenario that lets someone make the central decision, experience its consequence, reach an outcome and recover or retry. State what that run must prove about the design. Identify the minimum content, required controls, necessary feedback, and success and refusal paths. Prototype a specific uncertainty in staging when it can settle the design sooner.

Translate the rules into Unreal and SGF capabilities and project-owned responsibilities using the [capability map](Architecture/SGF/CapabilityMap.md). Resolve compatibility for core SGF and any dependency that affects the engine choice. Use the [project setup skill](Architecture/SGF/Skills/sgf-project-setup/SKILL.md) to create or adopt the game's named Unreal project, register it as Master, and verify core SGF. Bring in optional plugins and [setup skills](Architecture/SGF/Skills/README.md) as the slice needs them. Split the work into phases with observable outputs. A phase can combine character, camera, item and UI changes if the result is one behavior someone can run.

Agree what Master will deliver for review, such as a named Editor map or a Development package. Use the [delivery planning skill](Delivery/Skills/sgf-plan-delivery/SKILL.md) to create or update `Docs/Delivery/Roadmap.md` and the active delivery's `Delivery.md`. Record the scope, launch steps, GDD rules and validation there. Plan that work in detail and keep the later roadmap at the level the evidence supports.

## Deliver, validate and continue

1. Build a small end-to-end behavior. Use a staging project when an isolated authoring or test environment pays for itself. Check the exact asset and native SGF state relevant to the outcome before using the [promotion skill](Delivery/Skills/sgf-promote-delivery/SKILL.md) to integrate the work into Master.
2. Run the integrated behavior in Master with the game’s normal inputs. Record the project snapshot, engine and SGF revisions, target, map or artifact, the command or play steps, and the actual observation. Use **pass**, **fail**, **blocked** or **pending** for each check.
3. Match evidence to the claim. Unreal automation can prove a rule and its edge cases. A native cooked launch proves startup for that package. Player sessions answer whether the choice is clear and worth making.
4. Hand over the playable artifact, instructions, evidence and remaining issues. Record the owner’s acceptance, requested changes, or agreed cuts. Keep raw logs under the project's ignored `Saved/` or in the artifact store.
5. Choose the next player-visible feature from the roadmap. State how it changes the existing game, deliver it in Master and rerun the relevant baseline checks. Update the GDD and replan subsequent work when evidence changes the scope. Qualify the exact Master package when preparing a release.
