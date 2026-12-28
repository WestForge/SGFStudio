# Unreal project workflow

Master integrates the game, carries the accepted content and produces release candidates. Staging projects are game-owned workspaces for an authoring, integration or qualification workflow. Create one when the work benefits from its own map, dependencies or build and test cycle. Small changes can be developed in Master.

## Project registration

The [SGF project setup skill](SGF/Skills/sgf-project-setup/SKILL.md) creates the game's `Docs/Architecture/Projects.md` when it creates or adopts the first project. Use the game's project name for the `.uproject`. **Master** is its role in the registry. Name any later staging projects for their individual workflows.

For each project, record its `.uproject` path, role, owner and purpose, source revision, engine and plugin pins, target and launch or test command, authoritative assets, and what it can promote into Master. A game can place its projects under `Projects/` or register paths in other checkouts. Use one Master entry per game workspace.

Useful staging roles include character and camera authoring, item or equipment validation, world and encounter authoring, and a clean qualification host. Each keeps its own project settings, authored test maps and generated build output. Record an intentional version difference before relying on compatibility with Master.

## Promotion to Master

Use the [promotion skill](../Delivery/Skills/sgf-promote-delivery/SKILL.md) when staging has work ready to integrate.

1. Name the source project and revision, the target Master revision, and the behavior being delivered. Record the assets and dependencies, native code or plugin pin, required tags, scans, maps or settings, and the staging evidence that matters.
2. Move approved assets with Unreal's dependency-aware tools, or transfer the owning plugin or code through its normal source control workflow. Account for package paths, conflicts, references and changes that travel outside asset packages. Keep one canonical owner for each shared asset or module.
3. Reopen the destination, resolve its assets and run the feature with actual Master controls and content. Rerun affected regressions and any relevant cook, launch or network checks. Record the Master artifact and observations alongside the staging results.

Staging evidence demonstrates behavior in its named setup. Acceptance and release evidence come from the relevant Master revision or exact Master package. Retain or retire staging projects according to the next work they support.
