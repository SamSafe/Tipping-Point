# Signature Mechanic — The Player-Driven Plane

> **Scope note:** this mechanic is **vehicle-agnostic**. The plane below is the *launch vehicle*
> and the running example, but the same model drives boats (waves), car convoys (cornering),
> surfboards/skis (gravity), and trains (track curves). Read "plane" as "the current vehicle"; the
> only thing that changes per vehicle is the **external force channel** and the hazards. The code
> abstraction is `VehicleDynamics` (see TECHNICAL_ARCHITECTURE.md); `TiltSolver` is its plane case.

This is the feature that makes TIPPING POINT *not* "Smash but worse." Treat it as the riskiest and
most important design problem. This doc is the source of truth for how the living stage works.

## 1. The fantasy
You're fighting on the wings and fuselage of a flying aircraft. The plane isn't on rails — **it
banks, pitches, and dives based on where the fighters are standing.** Crowd onto the left wing and
the plane rolls left, sliding everyone toward a passing cliff face, a flock of hazards, or a
lightning cloud. Positioning becomes a tug-of-war over the whole battlefield.

## 2. Physics model (conceptual)
Model the plane as a single rigid body with:
- A **center of lift / pivot** (roughly the fuselage center).
- A set of **load points** sampled from fighter positions. Each fighter applies a downward load
  proportional to weight at their (x) offset from pivot → produces **torque**.
- Net torque → target **roll** (left/right wing dip) and **pitch** (nose up/down).
- The plane's body chases that target tilt with damping (springy, not instant) so it feels heavy.
- Tilt feeds back into the fighters: the deck becomes a **slope**, adding sliding force toward the
  low side — which can snowball (more bodies slide low → more torque → steeper dip). That
  feedback loop is the fun *and* the balance risk. Clamp it.

### Key tunables (expose all of these in the editor)
| Tunable | Effect | Risk if wrong |
|---|---|---|
| Max roll/pitch angle | How extreme the stage tilts | Too high = unplayable; too low = no drama |
| Tilt spring / damping | How fast it banks & settles | Twitchy vs. mushy |
| Per-fighter load weight | How much one body matters | One player can't move it / one player dominates |
| Slope-slide coefficient | Footing loss on the tilt | Snowball death spiral |
| Re-leveling force | Auto-correction toward level | Negates the mechanic / fights players |
| Hazard drift coupling | How tilt maps to heading/hazards | Hazards feel arbitrary |

## 3. Continuous vs. tiered tilt (decide via prototype)
- **Continuous:** smooth analog tilt. Alive and emergent, harder to read/balance.
- **Tiered:** snap to discrete states — `LEVEL → BANKING → DIVING` — with clear visual/audio cues.
  Much easier for players to read and for us to balance hazard timing against. **Recommended
  starting point**; add continuous nuance later if needed.

## 4. Hazard coupling — how tilt becomes danger
Two layers, can combine:
1. **Footing/slide:** tilt alone slides fighters toward the low side and the wing-edge blast zone.
   Tilt is *already* a soft weapon even with no external hazard.
2. **Trajectory/heading:** sustained roll/pitch steers the plane through an environment that
   scrolls past — into a canyon wall, a storm cell, a flock, AA fire, etc. Hazards approach from a
   predictable direction and **telegraph** before they hit (Pillar: readable chaos).

## 5. Anti-degenerate-strategy guardrails (critical)
The obvious failure mode: everyone clumps to grief the leader, or the stage death-spirals. Mitigations to test:
- **Clamped max tilt** so the deck never becomes a pure slide-to-death.
- **Self-leveling bias** (mild) so an unattended plane drifts back toward level — standing still
  isn't a stable winning strategy.
- **Recovery affordances:** ledge grabs on the high wing, handholds, or reduced slide while
  shielding, so a tilt isn't an unavoidable KO.
- **Symmetry of access:** anyone can fight for the wing; control is contestable, not locked.
- **Hazard windup time** long enough to escape with good movement.

## 6. Prototype acceptance test (Milestone 0)
Grey-box: flat plane mesh, 2–4 capsule "players" with move/jump, one hazard, tilt physics, debug
readout of roll/pitch/torque. **Ship nothing else until this is true:**
> "Pushing capsules around the banking plane, and steering it into the one hazard, is *fun* and
> *legible* with zero combat and zero art." If not, retune the model above before building combat.

## 7. Stretch / later
- **Other vehicles** as stages (boat, car convoy, surfboard, skis, train) — same `VehicleDynamics`,
  different external force + hazards. See BRAINSTORM.md "Vehicle Archetypes."
- **Vehicle transitions mid-match** (ski down → crash onto a train → launched onto a boat) — the
  Descent phase made literal.
- Multiple plane archetypes (heavy bomber = slow & stable; fighter jet = twitchy & extreme).
- Mid-match transformations (wings shear off, shrinking the stage).
- A neutral AI pilot fighting to re-level — a third "force" on the board.
