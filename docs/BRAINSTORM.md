# Brainstorm — idea bank (not commitments)

Raw ideas to pull from. Filter through the GDD pillars: *positioning is a weapon*, *every
character is a verb*, *readable chaos*, *feel before content*.

## A. Characters — each is ONE signature verb
The roster theme that fits the living-stage concept: **everyone's ability interacts with the
stage's tilt, weight, or motion.** That makes the moving stage the connective tissue of the whole
cast — the abilities read the same whether the vehicle is a plane, a boat, or a surfboard.

1. **The Anchor** — *verb: pin.* Can plant himself and massively increase his "load" on the plane,
   forcing a violent tilt. Heavy, slow, a walking center-of-gravity bomb. Stage-control king.
2. **The Updraft** — *verb: float.* Near-zero load; can hover and negate slope-slide briefly.
   Contests wings without contributing to the tilt — a tilt *denier*.
3. **The Magnet** — *verb: pull.* Yanks opponents toward herself, relocating their load to swing
   the plane. Wins by moving *other people's* weight, not her own.
4. **The Gust Pilot** — *verb: redirect.* Can shove the plane's heading a notch independent of
   weight (a manual steer), briefly overriding the crowd. Tempo/control character.
5. **The Saboteur** — *verb: trigger.* Can prematurely set off an approaching hazard, or arm a
   small one. Turns the environment into his moveset.
6. **The Ballast** — *verb: transfer.* Can dump weight to one wing on command (drops cargo/ballast)
   for a burst tilt with a cooldown. Skill-shot stage manipulation.
7. **The Glider** — *verb: ringout-survivor.* Strong recovery; thrives when the plane dives and
   everyone's near the blast zone. Punishes the chaos others create.
8. **The Conductor** — *verb: zone.* Plants fields on the deck that amplify or cancel slope-slide
   in an area — terraforms footing locally.

> Design rule: if you removed the stage, would the character still be interesting *and* still feel
> different from the others? Aim yes to both, but lean into stage-interaction as the hook.

## A2. Vehicle archetypes (the core is vehicle-agnostic)
The signature mechanic is one engine (`VehicleDynamics`) with many skins. Each vehicle = same
load→tilt loop + a different **external force** + different hazards. The plane is just the launch
vehicle.

| Vehicle | Tilt/motion axis | External force | Signature hazards | Ringout flavor |
|---|---|---|---|---|
| **Plane** (launch) | pitch + roll | lift / air | storms, peaks, flak | flung off the wing |
| **Boat / raft** | roll + pitch (rocking) | waves | rocks, whirlpools, rogue waves | man overboard |
| **Car / truck convoy** | lean + fishtail | momentum / cornering | traffic, oncoming, cliff turns | thrown into traffic |
| **Surfboard** | carve balance (tiny deck) | the wave itself | wave breaking / closing out | wipeout |
| **Skis / snowboard / sled** | weight-shift steering | gravity (downhill) | trees, cliffs, avalanche behind | hit a tree / off-piste |
| **Train (car tops)** | sway + couple/uncouple | track curves | tunnels (duck!), low bridges | knocked off / under a tunnel |

Wilder later: mine cart, hot-air balloon, walking mech, giant creature's back, raft on lava,
runaway elevator. **Vehicle transitions** within one match (ski → train → boat) make the "phases"
literal — see §H and STAGE_MECHANIC §7.

## B. Plane archetypes (sub-variants of the launch vehicle)
- **Bomber** — huge, heavy, slow to tilt, very stable. Forgiving / beginner stage.
- **Fighter jet** — small deck, twitchy, extreme tilt. High-skill, high-chaos.
- **Cargo plane** — open rear ramp = a moving blast zone; cargo shifts as a hazard.
- **Biplane / vintage** — exposed wings to walk on, wires as platforms/ledges.
- **Airship / zeppelin** — slow, balloon above as upper platform; puncture hazards.
- **Transforming craft** — sheds wings mid-match, shrinking the stage over time.

## C. Environmental hazards the tilt steers into
- **Canyon walls / mountain peaks** — bank too far and a wing clips terrain (instant danger zone).
- **Storm cell / lightning** — drift into a cloud; telegraphed strikes on the low wing.
- **Bird/drone flock** — a wall of small hits sweeping from one side.
- **AA flak bursts** — timed explosions in zones the plane drifts toward.
- **Other aircraft** — a near-miss that shears across a wing.
- **Altitude band** — dive too low = ground rush KO floor rises; climb = thin-air slow-fall mod.
- **Fuel fire** — a spreading hazard on the deck itself that tilt causes to flow downhill.

## D. Stage-control "mini-games" the mechanic enables
- **Bait-and-bail:** lure an opponent onto a wing, then leave so it dips and slides *them* off.
- **Weight wars:** two heavies on opposite wings — a literal seesaw standoff while lights skirmish.
- **Steer-to-kill:** coordinate (2v2) to bank the plane into a hazard timed on the enemy's hitstun.
- **Re-level race:** after a big dive, everyone scrambles to the high side to recover — a reset
  scramble that's its own moment.

## E. Modes (later)
- **Standard** stock/time FFA & 2v2.
- **Pilot mode:** one player controls the plane's steering vs. fighters on deck (asymmetric).
- **Survival:** escalating hazards, last one airborne wins.
- **Turbulence:** randomized tilt events for casual chaos.

## H. Phases — the match as a flight arc
Structure a match as a 3–4 act "flight" instead of a flat timer. Each phase changes the rules so
one stage stays fresh and the match builds to a climax. Lean **timer-driven** for readability;
alt triggers = stock count or altitude.
- **Takeoff** (~first 30s): low altitude, stable plane, terrain hazards close below. Punishes
  early ringouts, rewards aggression.
- **Cruise** (neutral mid-game): calm, minimal external hazards. Tilt is the only threat → pure
  skirmish.
- **Storm / combat zone** (peak): weather + external hazards ramp; tilt coupling constantly steers
  you toward danger. The chaos peak.
- **Descent / Sudden Death**: nose dips, everyone slides forward, blast zones tighten. A *thematic*
  forced resolution (replaces Smash's abstract sudden death).

## I. Events — telegraphed interrupts that demand a reaction
Fire *during* phases as shared threats that reshuffle positioning:
- **Turbulence** — brief forced tilt spike; brace or get slid. The "everybody panic" beat.
  *(Recommended first event to prototype — see §K.)*
- **Engine failure** — one engine dies; plane gains a **permanent list** to that side for the
  phase. Puts a thumb on the seesaw and reorients the whole fight.
- **Missile lock / AA** — a reticle paints a zone of the deck; stand there in 3s = hit.
  Weaponizes positioning directly.
- **Cargo breaks loose** — a physics crate that **slides with the tilt**: mobile hazard + moving
  platform.
- **Door blows / depressurization** — a new mid-fuselage blast zone opens and applies suction for
  a few seconds.
- **Bird / drone flock** — sweeping wall from one side; only safe spot is the dipped wing, forcing
  a risky weight commitment.

## J. Bigger systems (design candidates, not all for v1)
- **Altitude as a shared resource:** a global meter driven by net pitch (everyone forward = nose
  down = losing altitude). Low = ground-rush hazards + tighter bottom blast zone but easier
  recoveries; high = floaty/thin air; zero = crash/phase-change event. **Gives the tilt a purpose
  beyond sliding people off** — a collective objective to fight over. *(Recommended early — §K.)*
- **Destructible / shrinking stage:** sustained hazards shear off wingtips → fightable area shrinks
  each phase (natural escalation, no artificial blast-zone creep). A sheared wing also permanently
  changes the balance physics.
- **Defensive counterplay to tilt (fairness-critical):** bracing/handholds (grab a rail to ignore
  slope-slide briefly, at the cost of offense); grip/magnet-boots ability; the re-level scramble as
  a recognized reset moment.
- **Risk/reward economy:** ballast pickups (carry cargo to add steering load at the cost of
  mobility); a **banking / G-force meter** that fills under sustained extreme tilt — cash it for a
  reward, or it stresses the airframe toward an engine-failure event. Pushing chaos has payoff *and*
  cost.

## K. Other thoughts / wilder seeds
- **Flight-path preview UI:** a minimap/route strip showing upcoming hazards & phase changes, so
  the chaos is *foreseeable* and players can plan weight commitments (serves Pillar: readable chaos).
- **Wind indicator:** a persistent HUD arrow for current slope-slide direction/strength — make the
  invisible force legible.
- **Capturable pilot seat:** a control point; whoever holds it gets a manual steer nudge. Adds a
  king-of-the-hill objective layered on the brawl. (Pairs with "Pilot mode" in §E.)
- **Weather front as a moving wall:** a storm boundary that sweeps across the deck; the plane can
  be tilted to outrun or dive under it.
- **Comeback via the stage, not stats:** instead of rubber-band damage, give the trailing player
  positional advantage (e.g. they spawn on the high wing) — keeps comebacks skill-based.
- **Shared-fate moments:** a crash/stall event everyone must collectively avoid, briefly turning
  rivals into reluctant cooperators before the knives come back out.

## K-priority. What to actually adopt first (don't build all of §H–K)
For the **Milestone 0 / early** build, the two highest-leverage additions:
1. **Altitude as a shared resource** — gives tilt a *purpose*, not just a slide.
2. **One event type: Turbulence** — cheapest test of whether periodic forced-tilt spikes are fun
   or just annoying.
Phases, destructible wings, economy, and pilot seat are **Milestone 3–4 content** — note them,
don't build them yet.

## F. Things to deliberately NOT do in v1 (scope discipline)
- No item system (one signature mechanic at a time).
- No online (deferred — see ROADMAP).
- No 3D free-movement; stay 2.5D plane-of-action.
- No more than ~4 characters until combat + stage are proven.

## G. Naming / theme seeds
- **Title: TIPPING POINT** (chosen). Names the mechanic directly — the balance threshold where the
  platform commits — and is vehicle-agnostic (works for plane, boat, ski, surf, train alike).
- Runner-up seeds if ever revisited: *Overboard*, *SWAY*, *Joyride*, *Counterweight*, *Capsize*.
- Tone: readable, punchy, slightly cartoon-physics. The **vehicle is a co-star with personality** —
  it lurches, lists, and reacts; players should *feel* it move.
