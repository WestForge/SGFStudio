---
name: sgf-promote-delivery
description: Promote an approved Unreal feature or asset set from a named staging project to the game's Master project and verify the integrated result.
---

# Promote work to Master

Read the named delivery and the game's project registry. Identify the source project and revision, the destination Master revision, the accepted staging behavior, and the game behavior to verify after integration. Use the [project workflow](../../../Architecture/ProjectWorkflow.md#promotion-to-master).

1. Identify the canonical owner and transferable files. Inspect Unreal package references, asset mount paths, soft references and outside-package changes such as gameplay tags, scans, input config or plugin pins. Resolve destination conflicts before importing.
2. Transfer approved assets through the project's dependency-aware Unreal workflow. Carry code or plugin changes through their existing source control path. Apply the required project settings and keep test maps and fixtures with their agreed owner.
3. Reopen Master and exercise the feature with the actual game map, input and content. Record asset resolution, native state and player-visible results. Rerun affected baseline checks and use the [playable delivery skill](../../../Architecture/SGF/Skills/sgf-playable-delivery/SKILL.md) when the plan requires an integrated map or package.

Update the existing named delivery with source and destination revisions, transferred dependencies, real observations and open integration issues.
