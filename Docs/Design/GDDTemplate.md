# [Game name] game design document

**Status** [Draft or agreed] · **Owner** [Name] · **Design lead** [Name or current collaborator]

A first draft needs only the vision, core loop, first-slice rules, controls, scope and open decisions. Delete or defer any section that doesn't help yet.

## Vision and concept

Describe the player, what they do, what makes it worth doing, and the intended play context. Summarize the concept chosen, the trade-off that drove it and any unresolved assumptions. Capture the owner's priorities and limits on time, people, assets or technology that materially affect the game.

## Player experience

- **Promise** [What experience should a player come away with?]
- **Pillars** [A few commitments that resolve trade-offs. Name an observable design consequence of each.]
- **First session** [Describe how the player learns the goal, makes the first meaningful choice and reaches a result.]

## Play and rules

Describe the core loop in player terms. Specify its start, actions, decisions, feedback, outcomes and retry. Add progression, difficulty, saving or multiplayer only where they affect the intended game.

| Rule | Observable behavior | Failure, edge or recovery case |
| --- | --- | --- |
| G01 [Name] | [Starting state, input, result and feedback] | [What happens when the precondition fails, the action repeats or play is interrupted?] |

Record meaningful tuning values and units. Label hypotheses that need a prototype or playtest. Use a linked system spec for rules, states or formulas too detailed for this overview.

## Input and support

| Area | Included or deferred | Observable behavior or boundary |
| --- | --- | --- |
| Platforms and input devices | [Platform, display and devices] | [Target hardware or budget and supported mappings] |
| Play modes and player count | [Standalone, local or online as applicable] | [Topology, seats and join or leave behavior] |
| Pause, persistence and resume | [Agreed support] | [When play pauses, what is restored and what starts fresh] |
| Accessibility and settings | [Requirements and scope] | [How feedback, focus, readability or remapping can be verified] |

List the player verbs and how they are mapped in gameplay, menus and recovery. Specify camera control, prompts, conflicting actions and transitions that affect input or focus.

## Content and scope

| First meaningful slice | Full agreed scope | Deferred or cut |
| --- | --- | --- |
| [The central decision, its outcome and recovery, with the minimum representative content] | [Quantities, variety, production costs and boundaries] | [Named exclusions] |

Describe art and audio direction and onboarding. Specify what the player can tell from the screen, sound and input response during both success and failure.

## Unreal and SGF fit

| Mechanic or rule | SGF capability to confirm | Game-owned rule, data or presentation | Risk or evidence needed |
| --- | --- | --- | --- |
| [Rule ID] | [Owning plugin/module and a source or recipe] | [Composition, content, policy] | [Prototype, test or unresolved dependency] |

## Acceptance and open decisions

State how the team will tell whether the rules work and whether the experience lands. Link rule IDs to checks and playable builds in the delivery plan. For each open decision, write the best current assumption, how it will be resolved and which work it affects.
