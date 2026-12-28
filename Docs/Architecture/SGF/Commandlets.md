# Command-line checks

Most SGF authoring happens in the Unreal Editor. These checks can run without opening it. Use the game's registered `.uproject` and its own engine.

On Windows, run them from PowerShell so package paths such as `/Game/Maps` reach Unreal as written. Change the first two lines to match your PC.

```powershell
$engineRoot = 'C:/Program Files/Epic Games/UE_5.9'
$gameProjectPath = 'Projects/MyGame/MyGame.uproject'
$editor = Join-Path $engineRoot 'Engine/Binaries/Win64/UnrealEditor-Cmd.exe'
$project = (Resolve-Path -LiteralPath $gameProjectPath).Path
$logDir = Join-Path (Split-Path -Parent $project) 'Saved/Logs'
New-Item -ItemType Directory -Path $logDir -Force | Out-Null
$log = Join-Path $logDir 'DataValidation.log'
& $editor $project -run=DataValidation -unattended -nop4 -NullRHI "-abslog=$log"
$exitCode = $LASTEXITCODE
```

To run a different check, replace `-run=DataValidation` in the last command:

```powershell
# Saves: every map under these folders has valid save identities
& $editor $project -run=StormSaveValidate "-Paths=/Game/Maps" -unattended -nop4 -NullRHI "-abslog=$log"

# Combat: profiles, moves, weapons and damage under these folders
$report = Join-Path $logDir 'CombatReport.json'
& $editor $project -run=StormCombatValidate "-Paths=/Game/Combat" "-Report=$report" -unattended -nop4 -NullRHI "-abslog=$log"
```

| Command | When to use it | What to check |
| --- | --- | --- |
| `-run=DataValidation` | Startup and general asset check | SGF loaded, the check ran, and the log names the assets it covered |
| `-run=StormSaveValidate -Paths=<folder[,folder]>` | Maps that use StormSave | It fails if a map has missing or duplicate save identities, or if a folder holds no maps. Add `-AllowEmpty` only when an empty folder is expected. Read the log to tell a content fault from a scan that could not run |
| `-run=StormCombatValidate -Paths=<folder[,folder]> -Report=<file.json>` | Combat Workbench assets | The log's `STORM_COMBAT_VALIDATE` line gives the number checked and the issues found. Zero checked is a failure. Add `-Map=<map>` to include what a map uses, or `-RequireStyles` to require clip and trace checks for every move set |

An exit code alone does not prove the right content was checked, so read the log. Keep raw output in the project's ignored `Saved/` folder and link the result from the active delivery.

## Other SGF commands

SGF 2.2 also contains `StormCharacterContent`, `StormInputPromptsExampleAuthor` and `StormItemPresentationMigration`. They create or rewrite assets for SGF's own templates, examples and older item formats. A new game does not need them. Do not run them without the owner's agreement and a backup.

## Combat scripting

With Unreal's Python Editor Script Plugin enabled, editor scripts can call `unreal.StormCombatAuthoringLibrary` to validate a combat asset, bake a trace, and export or import moves as JSON. Import changes the asset, so export a copy first.

Use the editor's own tools for characters, items, combat and AI, and the project's normal build path for cooking and packaging. [Test and package](https://www.westforge.net/sgf/docs/start-here/test-and-package/)
