---
name: sgf-plan-delivery
description: Turn a game's GDD and current build evidence into a first meaningful slice or later playable delivery, and create the corresponding roadmap and delivery plan.
---

# Plan a playable delivery

Read the game's current design, any project registry, and what the latest playable build has proved. For the first slice, choose a scenario where the player makes the central decision, sees the consequence and can recover or retry. For later deliveries, use the prior acceptance, playtest findings, open defects and scope priorities to choose the next change a player can experience. Name the existing behavior to regress after integration.

Once the outcome is concrete, create or update the game's `Docs/Delivery/Roadmap.md` and write `Docs/Delivery/<Name>/Delivery.md` from the [delivery template](../../DeliveryTemplate.md). Use established paths if the game already tracks its work elsewhere. The roadmap lists known deliveries with their player outcome, status, and a link when a delivery plan exists. Keep later entries as broad as the available design and evidence warrant.

```markdown
| Order | Delivery | Player outcome | Status |
| --- | --- | --- | --- |
| 1 | [Name](Name/Delivery.md) | What someone can play or decide | Planned |
```

Link the GDD rules to the phases and their exit checks. Each phase names the project, a runnable output and what the reviewer should observe. Use staging where it resolves a specific integration or authoring risk. Include promotion and acceptance in Master. If a project has yet to be created, make setup an explicit dependency with a check. Keep planned checks pending until they are run.

Use the [studio workflow](../../../Workflow.md) to review the artifact with its owner and carry findings into the next delivery.
