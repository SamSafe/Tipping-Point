# Tipping Point

Design for a 2.5D platform fighter where players steer a moving stage through their positioning and fight around the hazards it creates.

[Stage mechanics](docs/STAGE_MECHANIC.md) · [Game design document](docs/GDD.md)

A 2.5D platform fighter in the spirit of *Super Smash Bros.*, built in **Unity**, with two
core differentiators:

1. **Unique-ability roster** — every character is built around one signature mechanic, not a
   palette-swap of shared moves.
2. **Living vehicle stages** — stages are *moving platforms whose motion (tilt, momentum, heading)
   is driven by where the players stand*, steering the shared battlefield toward or away from
   hazards. The concept is **vehicle-agnostic**: plane, boat/raft, car convoy, surfboard, skis,
   train. The **plane is the launch vehicle**, not the identity. See vehicle archetypes in
   [docs/BRAINSTORM.md](docs/BRAINSTORM.md).

Combat feel and the player-driven stage are the two pillars. Everything else serves them.

## Status
- Pre-production. Empty repo. No code yet.
- Target: **local couch multiplayer first** (2–4 players, shared screen). Online (rollback) is
  explicitly deferred — see [docs/ROADMAP.md](docs/ROADMAP.md).

## Docs
- [docs/GDD.md](docs/GDD.md) — Game Design Document (vision, pillars, combat model, win conditions)
- [docs/STAGE_MECHANIC.md](docs/STAGE_MECHANIC.md) — deep dive on the player-driven moving stage (vehicle-agnostic)
- [docs/TECHNICAL_ARCHITECTURE.md](docs/TECHNICAL_ARCHITECTURE.md) — Unity systems, project layout, data model
- [docs/ROADMAP.md](docs/ROADMAP.md) — milestones, what to prototype first, risk register
- [docs/BRAINSTORM.md](docs/BRAINSTORM.md) — characters, abilities, stage themes, hazards (idea bank)

## First thing to build
A "grey-box" prototype of the tilting plane with capsule players — **prove the stage is fun to
manipulate before adding combat.** If pushing cubes around a banking aircraft isn't fun, art and
characters won't save it. See ROADMAP Milestone 0.
