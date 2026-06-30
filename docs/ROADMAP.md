# Roadmap — TIPPING POINT

Sequencing principle: **de-risk the two pillars first.** Prove the living stage is fun, then prove
combat feels good. Content (characters, art, menus) comes after both are proven. Don't build the
12th character before the 1st move feels right.

## Milestone 0 — "Is the stage fun?" (the make-or-break prototype)
**Goal:** validate the player-driven moving stage with zero combat.
- **Vehicle choice for M0:** the plane works, but a **surfboard/single-board** may be the *purer*
  test — a tiny deck where balance is everything. If the weight/balance loop is fun there, it's fun
  on every vehicle. Pick whichever is faster to grey-box; the `VehicleDynamics` model is the same.
- Greybox scene: flat deck mesh + 2–4 capsule players (move + jump only).
- `TiltSolver` (pure C#) driving roll/pitch from capsule positions, spring-damped, clamped.
- Slope-slide force; ONE telegraphed hazard the tilt steers into.
- Debug overlay: roll/pitch/torque, per-player load.
- **Exit test:** pushing capsules around + steering into the hazard is fun & legible (per
  STAGE_MECHANIC.md §6). If not, retune — do not proceed.

## Milestone 1 — Combat feel vertical slice
**Goal:** one character that feels *good* on a static stage.
- One fighter: ground normals, aerials, 1–2 specials, jump/double-jump/fast-fall/air-dodge.
- Data-driven hitbox/hurtbox + per-frame `MoveData`.
- Damage %, knockback scaling, hitstop/hitstun, blast-zone KO.
- Training room with a reset dummy + frame-data overlay.
- **Exit test:** a single combo feels satisfying; landing a KO feels earned.

## Milestone 2 — Marriage: combat ON the living stage
- Put the M1 fighter onto the M0 plane. Make tilt + slope interact correctly with hitstun,
  launches, and recovery.
- Add hazard KOs scored alongside ringouts.
- Tune the anti-degenerate guardrails (STAGE_MECHANIC.md §5) with real combat pressure.
- **Exit test:** stage control meaningfully changes fights without overwhelming them.

## Milestone 3 — Roster & identity
- 3–4 characters, each built around ONE signature ability (see BRAINSTORM.md).
- Character-select screen; local 2–4 player join.
- First balance pass.

## Milestone 4 — Content & polish
- 2–3 stages (1–2 more living stages beyond the plane).
- HUD, menus, pause, match settings (stocks/time).
- Art/audio pass, hitstop/screenshake juice, hazard telegraphs.

## Milestone 5 — Vertical-slice playtest build
- Stable local-multiplayer build for outside playtesters. Gather feel/balance data.

## (Deferred) Future — Online
- Only after the local game is proven fun. Likely rollback; the architecture habits in
  TECHNICAL_ARCHITECTURE.md §5 keep this option open. Treat as a separate project phase.

---

## Risk register
| Risk | Severity | Mitigation |
|---|---|---|
| Stage mechanic isn't actually fun | **Highest** | Milestone 0 gates everything; cheap to kill/pivot early |
| Combat feel is mediocre | **High** | Dedicated M1; copy proven knockback math; tune relentlessly |
| Tilt feedback death-spiral / griefing | High | Clamps, self-leveling, recovery affordances (STAGE §5) |
| Scope creep (items, online, 12 chars too early) | High | Milestone gates; one signature mechanic at a time |
| Retrofitting netcode later | Medium | Sim/presentation split + fixed timestep now (cheap) |
| Char identities blur together | Medium | "Is it a verb?" test in GDD Pillar 2 |

## What to do this week
1. Create the Unity project + folder structure (TECHNICAL_ARCHITECTURE §2).
2. Build the Milestone 0 greybox plane + `TiltSolver`. Nothing else.
3. Playtest it yourself. Iterate the tunables. Answer: is it fun?
