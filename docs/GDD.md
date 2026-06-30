# Game Design Document — TIPPING POINT

## 1. Vision statement
A platform fighter where **the stage is a contested object, not a backdrop.** Players fight each
other *and* fight over control of a moving battlefield. Stages are **vehicles in motion** — plane,
boat, car convoy, surfboard, skis, train — whose tilt, momentum, and heading respond to the
combined weight/position of the fighters on them, so moving across the platform physically shoves
the arena toward (or away from) hazards. The mechanic is the constant; the vehicle is just the
skin and the flavor of external force (lift / waves / cornering / gravity). The **plane is the
launch vehicle**, not the project's identity — see vehicle archetypes in
[BRAINSTORM.md](BRAINSTORM.md).

## 2. Design pillars
1. **Positioning is a weapon.** Where you stand changes the world, not just your reach. The stage
   is a second resource layer on top of damage.
2. **Distinct identities.** Each character is a verb, not a stat block. If two characters could
   swap movesets without anyone noticing, one of them is wrong.
3. **Readable chaos.** Lots can happen at once, but every threat telegraphs. Hazards wind up
   visibly; the plane banks before it dives.
4. **Feel before content.** Hitstop, knockback arcs, landing lag, and air control are tuned until
   a single move feels good *before* we build the 12th character.

## 3. Reference points (and how we differ)
- **Smash Bros** — KO-by-ringout, percent-based knockback, platform movement. We adopt this base.
- **Halberd / Delfino / Big Blue (Smash traveling stages)** — moving vehicle stages. We differ:
  movement is **player-driven**, not on a script/timer.
- **Rivals of Aether / Brawlhalla** — tight indie platform-fighter combat. Our north star for feel.
- **Gang Beasts / physics party games** — the joy of shoving bodies around a destabilizing
  platform. We borrow the *physical tug-of-war* feeling, but keep precise fighter controls.

What no major fighter does, and what we own: **the stage's motion is an emergent result of player
positioning**, making it a strategic battleground in itself.

## 4. Core combat model (Smash-like baseline)
- **Damage as %**, knockback scales with accumulated %. KO by launching opponents past the blast
  zone (ringout), not by depleting an HP bar.
- **Move kit per character (baseline):** ground normals (jab/tilts), aerials, a 4-direction
  special set, a shield/dodge/roll defensive layer, grab + throws.
- **Stocks** (lives) as the default win condition; timed % mode as secondary.
- **Movement:** run, short/full hop, double jump, fast-fall, air-dodge, ledge grab. Tight air
  control is mandatory for the launch-toward-hazard fantasy to feel fair.

## 5. The signature layer — player-driven stage
Full design in [STAGE_MECHANIC.md](STAGE_MECHANIC.md). Summary:
- The plane is a rigid body balanced around a center of lift.
- Each fighter contributes "load" at their position. Net torque tilts the plane (pitch/roll).
- Tilt changes which hazards the stage drifts into and alters slope/footing for everyone.
- This creates **stage-control mini-games**: bait an opponent onto a wing then bail so it dips;
  cooperate (or grief) to steer the plane into a hazard that hurts whoever's caught in it.

## 5b. Time-structured play — phases, events, altitude (design candidates)
Beyond moment-to-moment combat and tilt, the match has a **temporal shape**. Full idea bank in
[BRAINSTORM.md](BRAINSTORM.md) §H–K. Candidates we're seriously considering:
- **Phases:** match as a flight arc (Takeoff → Cruise → Storm → Descent/Sudden Death), each phase
  changing hazards/rules so one stage stays fresh and the match builds to a climax.
- **Events:** telegraphed shared interrupts (turbulence, engine failure → permanent list, missile
  lock, loose cargo, depressurization) that reshuffle positioning mid-fight.
- **Altitude as a shared resource:** a global meter driven by net pitch — gives tilt a *purpose*
  beyond sliding people off, and a collective objective to fight over.
- **Destructible/shrinking stage:** wings shear off across phases for natural escalation.

Adoption discipline: prototype **altitude** and **one event (turbulence)** early; phases and
destructible wings are Milestone 3–4. One system at a time — feel before content.

## 6. Win/lose & match structure
- Default: **3-stock, 2–4 players, free-for-all or 2v2.**
- KO sources: launched past blast zone, or killed by a stage hazard the plane was steered into.
- Hazard KOs and ringout KOs are scored identically (keep it simple early; revisit).

## 7. Tone & fantasy
- High-energy, readable, slightly cartoon-physics. Think "Saturday-morning dogfight."
- The plane is a character too: it groans, banks, and reacts. Players should *feel* it list.

## 8. Open design questions (decide during prototyping)
- Does player load tilt continuously, or in stepped "tiers" (flat / banking / diving)? Stepped is
  easier to read and balance; continuous feels more alive. **Prototype both.**
- Should there be a pilot/AI trying to re-level the plane (a tug against the players)?
- How punishing are hazard KOs vs ringouts — same value, or hazards do % and ringouts do the kill?
- Item system: in or out for v1? (Leaning out — one signature mechanic at a time.)
