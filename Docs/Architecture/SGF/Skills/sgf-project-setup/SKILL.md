---
name: sgf-project-setup
description: Create a named Unreal project for a new SGF game or staging workflow, or configure an existing project with compatible Storm Game Framework dependencies and verify startup.
---

# Set up an SGF project

Use the game design and any existing project registry to resolve the game name, intended host, project location and compatible Unreal and core SGF revisions. Check optional plugin constraints early when they affect the engine choice. Enable optional plugins when a delivery needs them. If a game name or destination is missing and cannot be inferred, ask for it before creating the project. See the [project workflow](../../../ProjectWorkflow.md).

## Create or adopt the project

1. Choose the starting point with the owner.
   - **Base Project.** The usual choice for a new game. It already has SGF set up. Work on a copy and keep the original. Rename the folder and the `.uproject` file to the game's name before adding content. If the project contains C++ code, keep its module names unless the owner wants a full rename.
   - **Sample Project.** For exploring how the systems work together. Do not build the game in it.
   - **Blank or existing project.** Needs SGF installed and the setup below.

   SGF buyers receive a download link for the Base and Sample Projects. Check what the downloaded project contains before relying on it.
2. For a blank project, create it under the game's name. Use the [blank project recipe](../../ProjectSetup.md#create-a-blank-project-from-files) to author a content-only host directly, or use the selected engine's Unreal Project Browser when the game needs a template or C++ targets. Use the existing `.uproject` when adopting a project. For staging, create a separately named project for the specific workflow and start from the Master dependency pins unless the work explicitly needs a different setup.
3. Use the agreed location. For a new project inside the game workspace, a typical path is `Projects/<GameName>/<GameName>.uproject`. Once the project exists, create or update the game's `Docs/Architecture/Projects.md` with its actual descriptor path, purpose, owner, engine and plugin inputs, target and launch or test entry point. Use **Master** for the project that integrates and ships the game. Record a staging project's intended promotion target. Preserve other entries and the project's established documentation paths.
4. Make sure exactly one copy of SGF is installed, following [Get SGF in place](../../ProjectSetup.md#get-sgf-in-place). Enable `SGF` by name and resolve the actual plugin installation. Use the project's chosen dependency arrangement for builds and packaging. Check the descriptor, preserve existing classes and scans, and apply the settings required by the capabilities selected for the first delivery.

## Configure and verify

- For a blank or existing project, open **SGF > Project Dashboard** and work through **Project Setup**. Check the SGF Asset Manager or compatible subclass, Enhanced Input defaults, CommonUI viewport when relevant, and tag import. Extend existing primary asset scans and appearance tag indexing for the capabilities and package paths in use. Investigate custom-class conflicts before replacing defaults.
- Verify the expected scans after restart where required. Run `UnrealEditor-Cmd.exe <project> -run=DataValidation` with the [command-line guide](../../Commandlets.md) for a headless startup and asset check. Confirm the named project and plugin loaded and the commandlet actually ran. Open the project and verify an applicable authored asset resolves when the delivery has one. Record the observed scope and result in the registry and link it from the active delivery when one exists.

See [project setup and launch](../../ProjectSetup.md) and [Install Storm Game Framework](https://www.westforge.net/sgf/docs/start-here/install/).
