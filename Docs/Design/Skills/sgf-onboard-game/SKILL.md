---
name: sgf-onboard-game
description: Start an SGFStudio game from its name and vision or an existing Markdown design, then guide it through design review, SGF fit and Unreal project setup.
---

# Get a game started in SGFStudio

## Start with the game

For a general request like “Help me set up my game in SGFStudio,” use the game name and vision already supplied. If they are missing, ask for them together. Accept a short statement, pasted Markdown, or a path to a vision document or GDD. For example:

> What’s the game called, even as a working title? In a few sentences, what should players do and what experience are you aiming for? If you already have a vision document or GDD in Markdown, send it or point me to the file and we’ll start there.

Then ask only what is still unknown and would change the design. Ask in one short round:

1. What does the player do most of the time, and what makes it hard?
2. Is it single player, co-op or online?
3. What is the camera: first person, third person or something else?
4. Which platforms and controls?
5. How long is one session?
6. Who is building it, and what time, art and animation do they have?

Offer a recommendation with each question. If the owner says "you choose", choose, and mark the decision **provisional** in the design.

Use workspace inspection to recover facts the user has already supplied. Ask about the project path or engine when the work reaches setup. If the request is specifically to configure a known project, use the relevant setup skill directly.

## Review and document the design

Read supplied Markdown or existing design first. Summarize the player promise, core loop, intended inputs and supported modes in the user's terms. Call out gaps and conflicting decisions that would change the experience or its feasibility. Ask only the questions that affect the current pass. Use the [game design skill](../sgf-design-game/SKILL.md) to draft or refine the vision and GDD in the game workspace. A request to set up a game includes a first GDD draft. Preserve the source document and agreed decisions. Label proposals and unanswered questions.

Stop here for the owner. Show the concept and the proposed first slice in a few sentences, and ask whether it is the game they want to make before planning the work.

## Work out the first slice and its SGF fit

Choose the first player decision worth proving and the smallest playable loop that shows its result. For the systems needed to make that loop work, map each game rule to a native Unreal or SGF capability, game-owned implementation, or a small feasibility check. Use the [SGF capability map](../../../Architecture/SGF/CapabilityMap.md) and check concrete requirements in the owning plugin's docs. Use the [delivery planning skill](../../../Delivery/Skills/sgf-plan-delivery/SKILL.md) when the first slice is ready to scope into phases.

## Set up Unreal when the work reaches implementation

Resolve the compatible Unreal build and core SGF revision before creating the host. Check any plugin that affects the engine choice at this point. Use the [project setup skill](../../../Architecture/SGF/Skills/sgf-project-setup/SKILL.md) to create the named Unreal project or adopt the selected `.uproject`, register it as Master and verify it opens with core SGF. Add optional plugins as the delivery uses them.

Walk through one material decision or result at a time. If a dependency is missing, give the specific requirement and continue the design or planning work that can proceed independently.
