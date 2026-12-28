# What's next for SGFStudio

This is the plan for SGFStudio itself. Your game's own roadmap goes in `Docs/Delivery/Roadmap.md`. Plans can change.

| Version | Works with | What you get |
| --- | --- | --- |
| **1.0** | SGF 2.2 | Guides that take an idea to a design, a plan and a playable build. Your assistant explains the Unreal steps, and you or its own tools carry them out |
| **1.1** | SGF 3 | Setup commands. You ask for something, and your assistant can create it in Unreal and check the result |

## Setup commands in 1.1

The commands will be C++ commandlets included with SGF 3. SGFStudio 1.1 will teach your assistant when and how to use them. None of them exist in SGF 2.2.

| You could say | What would be set up |
| --- | --- |
| "Get my project ready for SGF" | Project settings, controls and asset scans |
| "Make me a character called Mira" | A playable character, camera and test level |
| "Add a health potion and a lantern" | Items to find, carry and use |
| "Give Mira a sword with a three-hit combo" | A weapon, how it's held and its moves |
| "Put three guards at the gate" | NPCs, their team and where they appear |
| "Let players open this door" | Something the player can interact with |
| "Add a main menu and save progress" | Screens and saving |

We'll build them in stages: project and character first, then a playable fight, then a small complete game.

## How they will behave

- **Check first.** A test run reports every problem and changes nothing.
- **Never overwrite.** If something already exists, the command stops and says so.
- **Clean up.** If a step fails, the command removes what it made.
- **Build one system.** Characters share one Animation Blueprint. Clips, layers and data make each one different.
- **Leave you in charge.** You get normal Unreal assets to open and change. The commands don't choose your balance or your art, or decide what's fun.

Have an idea for a command? Tell us on the [SGF Discord](https://discord.gg/ZnEvmR6puV).
