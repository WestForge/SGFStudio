# Unreal and Storm Game Framework

SGF 2.2 targets Unreal Engine 5.9 on Windows (Win64). Each registered project uses a compatible Unreal engine and SGF installation. Record the `.uproject`, engine build and distribution, SGF source and exact revision or release, optional plugin pins, and target configurations in the game's registry or its linked setup. See the [project workflow](../ProjectWorkflow.md). Check the descriptors and referenced modules in the selected installation. On Windows use PowerShell for commands that take Unreal package paths.

## Get SGF in place

Use one of these routes, and keep only one copy of SGF visible to the project.

- **From the Fab Library.** If it offers a build that matches your engine, install it to Unreal Engine 5.9 from the Launcher.
- **From the source ZIP.** Close Unreal and extract it so the plugin file is at `YourProject/Plugins/SGF/SGF.uplugin`. Install the C++ tools for Unreal Engine 5.9 and build the project before opening it. This applies to Blueprint projects too. If the project has no C++ code, add an empty C++ class from the editor or start from a C++ template so there is something to build.

Then enable **Storm Game Framework** in **Edit > Plugins**, restart, and open **SGF > Project Dashboard**. [Installation guide](https://www.westforge.net/sgf/docs/start-here/install/)

## Create or open the game project

Use the [project setup skill](Skills/sgf-project-setup/SKILL.md) to create a project under the game's name, or to configure an existing project. For the first integration project, record Master as its role. Configure the Asset Manager, CommonUI viewport as applicable, Enhanced Input defaults and gameplay tag import. Register the scans and tag index entries for the asset types the game uses, and assign the game map when the first playable delivery exists.

To open a registered project, set `$engineRoot` to the selected Unreal installation and `$gameProjectPath` to the path of the registered `.uproject`.

```powershell
$gameProject = (Resolve-Path -LiteralPath $gameProjectPath).Path
& (Join-Path $engineRoot 'Engine/Binaries/Win64/UnrealEditor.exe') $gameProject
```

## Create a blank project from files

For a content-only project that starts blank, create the agreed project directory and save this descriptor under the chosen game or staging project name, with the `.uproject` extension. Associate it with the selected engine through Unreal or open it with that engine's explicit editor path. Projects that need an Unreal template or C++ targets can use the Project Browser to generate those from the selected engine.

```json
{
  "FileVersion": 3,
  "Category": "SGF",
  "Plugins": [
    { "Name": "SGF", "Enabled": true }
  ]
}
```

For the standard SGF starter configuration, set the following values under the project’s `Config/`. Keep any compatible project-specific classes when adopting an existing project.

| File | Section | Setting |
| --- | --- | --- |
| `DefaultEngine.ini` | `[/Script/Engine.Engine]` | `AssetManagerClassName=/Script/StormAssets.StormAssetManager` |
| `DefaultEngine.ini` | `[/Script/Engine.Engine]` | `GameViewportClientClassName=/Script/CommonUI.CommonGameViewportClient` when using CommonUI |
| `DefaultInput.ini` | `[/Script/Engine.InputSettings]` | `DefaultPlayerInputClass=/Script/EnhancedInput.EnhancedPlayerInput` |
| `DefaultInput.ini` | `[/Script/Engine.InputSettings]` | `DefaultInputComponentClass=/Script/EnhancedInput.EnhancedInputComponent` |
| `DefaultGameplayTags.ini` | `[/Script/GameplayTags.GameplayTagsSettings]` | `ImportTagsFromConfig=True` |

Add a startup map and game rules as the delivery starts to use them.

**Asset scans.** SGF finds some assets, such as Actor Definitions and items, by ID. Unreal must be told where to look for them. In **Project Settings > Asset Manager**, add the type and the project folder that holds those assets, then restart. **Project Dashboard** shows which scans and settings are missing. [Set up your project](https://www.westforge.net/sgf/docs/start-here/create-a-character/#1-set-up-your-project)

## What SGF includes

SGF includes a native character Blueprint, animation graph templates, UI controls, input prompt examples and materials. It does not include a visible character mesh, animation clips, levels or game rules.

For a first slice, use simple shapes for the world. For a visible character, Unreal's Third Person template has a mannequin with compatible bone names and basic movement animations. Assign them to a project-owned child of `/SGF/StormAnimation/BP_StormNativeHumanoid`. [Make a Native pawn](https://www.westforge.net/sgf/docs/start-here/create-a-character/#2-make-a-native-pawn)

**Expect one asset check error with those clips.** SGF's check reports that walk and run cycles lack `LeftFootContact` and `RightFootContact` curves. The template's clips don't have them, and many bought clips won't either. The clips can still be used for a first test, but feet may slip when the character changes speed or direction. Add the curves before treating the movement as finished: 0 while the foot swings and 1 while it is planted.

The **Playable Starter** wizard in Project Dashboard needs starter content that the SGF download does not include. If it is unavailable, use the steps above.

## Select a setup and prove it

- **Base Project.** Start here for a new game with SGF already set up. SGF buyers receive a download link.
- **Sample Project.** Open this to see the systems working together. SGF buyers receive a download link.
- **Your own project.** Install SGF and work through **SGF > Project Dashboard > Project Setup**. [Install SGF](https://www.westforge.net/sgf/docs/start-here/install/) · [Create a playable character](https://www.westforge.net/sgf/docs/start-here/create-a-character/)

A game must build from its own recorded dependencies and setup.

## Unreal evidence

| Claim | Relevant evidence |
| --- | --- |
| A capability works | Targeted Unreal automation or a reproducible runtime scenario checking success, relevant refusals and cleanup against actual SGF state |
| Players can complete the loop | An ordinary-input run with map, controls, expected outputs and observed success, failure and retry |
| A build runs outside Unreal Editor | The named cooked package, its startup map and an observed play-through or smoke result from its native executable |
| Network behavior works | The intended client/server setup and observed authority, replication, and contention or disconnect behavior where relevant |
| Performance meets the agreed budget | Captures on the named hardware, build and scenario with the metric, measured values and thresholds |
| A package is suitable for handoff | A clean launch of the exact staged artifact and verification of its allowed contents. Keep DeveloperTool code and test fixtures outside Shipping delivery. |

See the [setup skills](Skills/README.md) for authoring steps and the [command-line guide](Commandlets.md) for checks that run without the editor.
