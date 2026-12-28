---
name: sgf-multiplayer-setup
description: Set up and verify a game's SGF multiplayer path with a host or dedicated server, a real client, and an accepted and refused gameplay request.
---

# Set up SGF multiplayer

Read the GDD support matrix. Name the topology, player count and roles. SGF supplies replicated gameplay systems. The game owns its session setup, rules and hosting.

1. Start small. Run **Play As Client** with two players on one map. Confirm each player possesses the right pawn and controls only their own character.
2. Send one real gameplay request, such as claiming a single pickup from both windows. Compare the server, the owning player and the other player. Expect one success, one refusal and the same final state everywhere.
3. Exercise the cases the game promises, such as late join, disconnect, rejoin or travel. Add simulated latency and repeat the movement and combat checks.
4. For a dedicated server or packaged build, repeat the essential checks on that exact build. Update servers and clients together when the SGF version changes.

Record the topology, build, players, request and what each participant saw. [Multiplayer inventory recipe](https://www.westforge.net/sgf/docs/recipes/multiplayer-inventory/) · [Check who owns the change](https://www.westforge.net/sgf/docs/start-here/test-and-package/#check-who-owns-the-change)
