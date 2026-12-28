# Game architecture

One game workspace has one Master Unreal project, one GDD and one delivery roadmap. It can have staging projects for workflows that benefit from isolation. Master is the integration and release source. See the [project workflow](ProjectWorkflow.md) for roles, registration and promotion.

For each active game rule, record the SGF or Unreal capability it uses, where the game owns the policy, the chosen asset or module boundary, and the first check that exercises it. Link to the game design, the relevant delivery and the owning plugin documentation. Put durable project decisions under `Docs/Architecture/Decisions/` as they are made.

Use native SGF operations and lifecycle rules. The game owns gameplay policy, authored data and presentation, and reads runtime state from the authoritative result. Keep mutable state on the owning instance and shared assets as configuration. For networked features, verify authority and replication on the intended topology. Changes to a shared SGF contract belong with the owning plugin. [SGF capability map](SGF/CapabilityMap.md) · [SGF documentation](https://www.westforge.net/sgf/docs/)
