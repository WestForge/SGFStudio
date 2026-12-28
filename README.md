![Storm Game Framework](Docs/Images/sgf-banner.jpg)

# SGFStudio

**You direct. AI accelerates. SGF connects.**

SGFStudio helps you take a game idea to something you can play, using Unreal Engine, [Storm Game Framework (SGF)](https://www.westforge.net/sgf/) and the AI assistant of your choice.

It's a set of plain Markdown guides that you and your assistant both follow. You decide what the game is and whether it's fun. Your assistant helps you plan, build and check it, one playable step at a time.

**[Get SGF on Fab](https://www.fab.com/listings/b3a08918-3fa1-45ae-99ed-652c9e1759ea)** · [Documentation](https://www.westforge.net/sgf/docs/) · [Discord](https://discord.gg/ZnEvmR6puV) · [YouTube](https://www.youtube.com/@WestForgeStudio)

## Try it in five minutes

You don't need Unreal or SGF for this part.

1. Download or clone this repository, and open the folder in an AI coding assistant that can read and write files, such as Claude Code or Codex. A web chat on its own won't work.
2. Say:

   > Help me set up my game in SGFStudio. It's called Last Lantern. You guard the only light in a dark village, and every creature you scare away comes back smarter.

3. Use your own idea instead whenever you like. Your assistant will ask about the choices that matter, then write a short design you can read and change.

If your assistant doesn't pick up the instructions by itself, ask it to read [AGENTS.md](AGENTS.md) first.

## How it works

| Step | You decide | Your assistant helps with |
| --- | --- | --- |
| **1. Shape the idea** | What the player does and why it's worth playing | Asking good questions and writing the [game design](Docs/Design/GDDTemplate.md) |
| **2. Pick the first playable slice** | The one choice the game must get right | Matching it to [what SGF can do](Docs/Architecture/SGF/CapabilityMap.md) and [planning the work](Docs/Delivery/Skills/sgf-plan-delivery/SKILL.md) |
| **3. Build it** | How it should look and feel | Following the [setup guides](Docs/Architecture/SGF/Skills/README.md) for characters, combat, NPCs, items and more |
| **4. Play it** | Whether it's fun, and what changes next | Checking it works and recording what was really tested |

Use one copy of this folder for each game. The [user guide](Docs/UserGuide.md) walks you through each step, with what to say and what you get back. The [studio workflow](Docs/Workflow.md) has the full detail.

## What you need to build

- Unreal Engine 5.9 on Windows
- SGF 2.2, sold separately. [Get SGF on Fab](https://www.fab.com/listings/b3a08918-3fa1-45ae-99ed-652c9e1759ea), then follow the [installation guide](https://www.westforge.net/sgf/docs/start-here/install/). Before you buy, check that the listing includes Unreal Engine 5.9
- The C++ tools for Unreal Engine 5.9, if you install SGF from source, even for a Blueprint project

You don't need finished art to start. Simple shapes and Unreal's own template mannequin are enough to test an idea. Your game will need its own characters, animations and worlds later, because SGF doesn't include them.

SGF buyers also receive a download link for a Base Project to start from and a Sample Project to explore.

## What's next

Version 1.0 works with SGF 2.2. Version 1.1 is planned for SGF 3, with commands that let your assistant set up characters, items and NPCs in Unreal. [See the plan](Docs/StudioRoadmap.md).

## Get help

Join the [SGF Discord](https://discord.gg/ZnEvmR6puV) to ask questions and show what you're making.

## Licence and credit

The SGFStudio guides are free to use and change under the [MIT licence](LICENSE). SGF is a separate product with its own licence. The SGF name, logos and images in `Docs/Images` are not covered by the MIT licence.

SGFStudio was inspired by [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) by Donchitos.
