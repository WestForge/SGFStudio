---
name: sgf-character-setup
description: Author an SGF player character or NPC host with an Actor Definition, appearance, compatible animation, and a verified spawn or possession path.
---

# Set up a character

Resolve the delivery's player or NPC role, the host the project already uses, the skeletal mesh and animation source, and the project-owned asset destination. Use the native Humanoid when its host matches the design. For a custom pawn, verify the interfaces and components required by the selected capabilities.

Set up characters as one system. SGF's `ABP_StormLocomotionHost` can drive every character on a compatible skeleton, and `BP_StormNativeHumanoid` already uses it.

- Make one project-owned base character from `BP_StormNativeHumanoid`. Set its shared locomotion catalogue, and make each character a child that changes the mesh.
- Give a character its own catalogue only when it needs different clips.
- Add weapons and carried items as overlay layers.
- Do not make an Animation Blueprint per character. If the game needs a changed graph, make one shared child of the host and set it on the base character.

1. Open **SGF > Actor Definition Browser**. There, or in **Character Designer**, create or extend the project-owned Actor Definition. Configure its host class and needed capability profiles. Confirm the appearance form, part identity and slot tags, profile references, and a compatible pose source or retargeting setup.
2. Check the Actor Definition and relevant appearance assets resolve through the selected project's scans and tag index. Assign the definition to the spawn or default pawn path that the test map actually uses. Set the controller and input for a player, or the readiness and control path for an NPC.
3. In a named map, spawn the intended definition, confirm readiness, and observe the expected meshes and animation. For a player, verify normal possession and movement. For an NPC, verify its controller and first intended behavior. If assets fail to resolve, check project scans and capability results before altering the host.

With only the SGF plugin, start from a project-owned child of `/SGF/StormAnimation/BP_StormNativeHumanoid` and supply the skeletal mesh and animation clips. See [what SGF includes](../../ProjectSetup.md#what-sgf-includes) for a placeholder. With the Base Project or Sample Project, start from its prepared character. Record the map, Definition ID, pawn and controller classes, appearance paths, and the spawn or possession result. [Create a playable character](https://www.westforge.net/sgf/docs/start-here/create-a-character/) · [Characters, camera and animation](https://www.westforge.net/sgf/docs/modules/characters/)
