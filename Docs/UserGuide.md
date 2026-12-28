# How to use SGFStudio

This guide takes you from an idea to your first playable version. It follows **Last Lantern**, an example game we used to test the planning steps: you guard the only light in a dark village, and every creature you scare away comes back smarter.

You talk to your assistant in ordinary words. It follows the detailed guides for you.

## Before you start

- An AI coding assistant that can read and write files on your computer, such as Claude Code or Codex.
- One copy of the SGFStudio folder for each game.
- Unreal and SGF can wait until step 4.

## 1. Tell it your idea

Open the SGFStudio folder in your assistant and say:

> Help me set up my game in SGFStudio. It's called Last Lantern. You guard the only light in a dark village, and every creature you scare away comes back smarter.

It will ask a short round of questions, such as the camera, the controls, how long you play and who is making it. If you don't know, say "you choose". It will mark that choice as provisional so you can change it later.

Already have a design document? Give it the file instead.

**You get:** a first game design in `Docs/Design/GDD.md`.

## 2. Check that it's your game

Read the design. It doesn't need to be perfect. Ask yourself whether you'd want to play it, then say what's wrong in plain words:

> The creatures should feel clever, not just stronger. And I don't want to build barricades.

For Last Lantern, the big decision became: *which scare do I use, knowing the creature will learn from it?*

**You get:** a design you agree with.

## 3. Choose the smallest version worth playing

> What should we build first?

Aim for one small version that tests your main idea. Last Lantern's was one night, one creature and three ways to scare it, using simple shapes. Menus, saving and more creatures could wait.

The plan should also say what might not work. Here that was the creature's learning, because SGF doesn't do that by itself. So it was planned early, while changing direction was still cheap.

**You get:** `Docs/Delivery/Roadmap.md` for the whole game, and a `Delivery.md` for this first version.

## 4. Set up Unreal

> Set up my Unreal project.

You need Unreal Engine 5.9 on Windows and SGF 2.2. [Get SGF on Fab](https://www.fab.com/listings/b3a08918-3fa1-45ae-99ed-652c9e1759ea), and check that the listing includes Unreal Engine 5.9. SGF buyers also receive a download link for a Base Project to start from.

Some of this happens in the Unreal Editor. Your assistant tells you what to click, or does it itself if it has tools that control Unreal. When something looks wrong, paste the error or describe what you see.

For your first character, Unreal's template mannequin is enough. SGF's asset check will report missing foot contact curves on its walk and run clips. That's expected, and it can wait until you polish the movement.

**You get:** a project that opens with SGF, recorded in `Docs/Architecture/Projects.md`.

## 5. Build one piece at a time

Ask for something you can see or play:

> Let me walk between the lantern and the bell.

> Make the creature run from the flare and come back another way.

Play after each piece, before asking for the next. Small pieces are easier to judge and easier to fix.

**You get:** a game that grows in steps you've tried yourself.

## 6. Play it and say what you felt

This is the part only you can do. Your assistant can check that a rule works. It can't tell whether the game is fun.

> I didn't notice the creature had learned anything. It just felt random.

That's more useful than "it's good" or "fix it". Watching someone else play helps even more.

**You get:** a record of what was tested, and a clear next change.

## 7. Decide what's next

> What's next?

Your assistant updates the plan from what you learned. Go back to step 5 for the next piece, or to step 2 if the idea itself needs to change.

## Useful things to say

| When | Say |
| --- | --- |
| Starting a new session | "Read our design and current delivery, then tell me where we are." |
| You're not sure SGF can do it | "Can SGF do this, or would we make it ourselves?" |
| The plan is too big | "What can we cut and still test the idea?" |
| It says something is finished | "How did you check that? Show me how to try it." |
| It keeps failing | "Stop. Explain what you know, what you're guessing and the simplest next test." |
| You don't understand | "Explain that without technical words." |

## Good habits

- **Save your work often.** Use source control, such as Git, or keep dated backups. Do it before any big change.
- **Keep decisions in the design.** Your assistant may forget a chat, but it can read the file next time.
- **Ask for one thing at a time.**
- **Don't accept "it should work".** Play it, or ask to see the check.

## What SGFStudio doesn't do

- It doesn't include art, animations or a finished game.
- It doesn't control Unreal by itself. That depends on your assistant's tools.
- It doesn't decide whether your game is fun.

Setup commands that create characters, items and NPCs for you are planned for version 1.1. See [what's next](StudioRoadmap.md).

## Go deeper

- [The full workflow](Workflow.md)
- [What SGF can do](Architecture/SGF/CapabilityMap.md)
- [Setup guides](Architecture/SGF/Skills/README.md)
- [Get SGF on Fab](https://www.fab.com/listings/b3a08918-3fa1-45ae-99ed-652c9e1759ea)
- [SGF documentation](https://www.westforge.net/sgf/docs/)
- [SGF Discord](https://discord.gg/ZnEvmR6puV)
