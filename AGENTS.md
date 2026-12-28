# Working in SGFStudio

- **Game workspace** means this folder, unless the owner chooses another one. Use one copy per game. The game's own documents go in its `Docs/` folder beside the guides.
- **Master** means the main Unreal project that becomes the finished game. It is not a git branch. A staging project is an optional second project for testing something in isolation.
- Use the [onboarding skill](Docs/Design/Skills/sgf-onboard-game/SKILL.md) when someone wants help getting started or setting up their game. In an established game, read its GDD, active delivery, project registry and owning project instructions. Write new game records in the owning game's `Docs/` when the work that produces them begins.
- Use the [game design skill](Docs/Design/Skills/sgf-design-game/SKILL.md) to draft the GDD, the [project setup skill](Docs/Architecture/SGF/Skills/sgf-project-setup/SKILL.md) to register an Unreal project, and the [delivery planning skill](Docs/Delivery/Skills/sgf-plan-delivery/SKILL.md) to create a roadmap and delivery plan.
- Keep the player's experience, rules and scope in the GDD. Raise decisions that materially change those commitments with the owner. Carry out routine implementation and documentation within the agreed scope.
- The owner decides what the game should feel like and whether it is fun. Offer clear choices with a recommendation, build something they can play, and ask what they noticed. Never report a feature as fun on their behalf.
- Break work into playable deliveries. Identify the outcome, the project and artifact for each phase, and the acceptance checks in Master. Use repository documents as the handoff between people, assistants and sessions.
- Build for Unreal Engine with SGF. Pick the relevant [setup skill](Docs/Architecture/SGF/Skills/README.md), check the selected revisions and keep game policy in the game project. Use only features in the installed SGF version, and keep changes to SGF itself separate from the game.
- Derive completion from the actual build and verification record. Keep exact commands or play steps, results and evidence paths. Call out checks that are still pending.
- Use the game's documented commands in PowerShell on Windows. Follow the game's repository and plugin boundaries. Commit or publish only on request.
