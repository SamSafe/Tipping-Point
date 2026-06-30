# Technical Architecture — Unity, local-first

Engine: **Unity** (LTS). Scope: **local couch multiplayer** (2–4 players, shared screen, multiple
gamepads). Online is deferred; see "Future-proofing for netcode" below for the cheap insurance we
take now so we don't get wrecked later.

## 1. Why these choices
- **Unity** picked by project owner: large ecosystem, strong gamepad/Input System support, good
  2D/2.5D rigidbody physics, lots of hiring/tutorial coverage.
- **Local-first** lets us focus 100% on the two pillars (combat feel + living stage) without the
  multi-month cost of rollback. Retrofitting rollback is hard — so we keep simulation logic
  cleanly separated from rendering/Unity lifecycle now to ease a future port.

## 2. Project layout
```
/Assets
  /_Project
    /Scripts
      /Core        # game loop, match state, stocks, scoring, pause
      /Fighters    # FighterController, state machine, abilities
      /Combat      # hit/hurtboxes, damage %, knockback, hitstop
      /Stage       # VehicleBody rigidbody, VehicleDynamics (tilt/torque + external force), hazards
      /Input       # InputSystem wrappers, per-player device binding
      /Data        # ScriptableObjects: characters, moves, stages, hazards
      /UI          # HUD (% / stocks), menus, char select
      /Debug       # on-screen tilt/torque readouts, frame-data overlay
    /Prefabs
    /ScriptableObjects   # the actual character/move/stage assets
    /Scenes      # Greybox_Plane, CharSelect, Match, TestRoom
    /Art /Audio
/docs
```

## 3. Core systems

### 3.1 Combat (the part that actually makes or breaks the game)
- **Hitbox/Hurtbox system:** data-driven, not hand-coded per move. Boxes are defined per
  animation frame (a `MoveData` ScriptableObject + per-frame box list). This is the single most
  important system to get right — budget real time here.
- **Damage & knockback:** percent accumulator per fighter; knockback = f(base, %, weight,
  scaling, launch angle), Smash-style. KO on crossing blast zone.
- **Hitstop / hitstun / shieldstun:** frame-based pause on connect for impact feel. Tune early.
- **State machine per fighter:** `Idle/Run/Jump/Air/Attack/Hitstun/Shield/Grab/Ledge/Dead`.
  Make it explicit and inspectable; most fighter bugs are illegal state transitions.

### 3.2 Stage (the signature layer) — see STAGE_MECHANIC.md for design
The stage is **vehicle-agnostic**: one engine, many skins (plane/boat/car/surf/ski/train).
- `VehicleBody`: a Rigidbody for the whole stage. Fighters are parented/coupled to its surface so
  tilt/motion carries them.
- `VehicleDynamics` (the core, formerly "TiltSolver"): each fixed step, sample fighter positions →
  compute load torque about the pivot → add the vehicle's **external force channel** (lift / wave
  noise / cornering / downhill gravity) → drive target roll/pitch/heading → spring-damp toward it
  (clamped). All tunables are serialized fields; the per-vehicle values come from `VehicleData`.
- `SlopeForce`: applies sliding force to fighters based on current tilt.
- `HazardController`: spawns/telegraphs/triggers hazards; couples vehicle heading to which hazards
  approach. Hazards are data (`HazardData` SO): windup time, damage, KO behavior, spawn side.
- Keep `VehicleDynamics` math **deterministic and Unity-decoupled** (plain C#, fed positions +
  external force + dt) so it's testable and netcode-portable. Each vehicle is a `VehicleData` SO
  filling the same tunables — a ski slope is "external force = gravity"; a boat is "external force =
  wave noise."

### 3.3 Input (local multiplayer)
- Unity **Input System** with `PlayerInputManager` for join-by-device. Each fighter owns a device
  (gamepad/keyboard). Buffer inputs (~a few frames) so attacks feel responsive.

### 3.4 Data model (ScriptableObjects)
- `CharacterData` (stats, weight, jump count, ability refs), `MoveData` (frames, boxes, damage,
  knockback, cancel windows), `StageData`, `VehicleData` (dynamics tunables + external-force type +
  hazard set per vehicle), `HazardData`. Designers tune in the Inspector; no recompiles to balance.

## 4. Determinism & fixed timestep
- Run all gameplay in `FixedUpdate` at a fixed tick (e.g. 60 Hz). Never tie gameplay to frame
  rate. This is good practice now and **mandatory** if rollback ever happens.
- Avoid float nondeterminism creep where cheap; keep sim state in plain structs where practical.

## 5. Future-proofing for netcode (cheap insurance, not a build-out)
We are NOT building netcode now. We only pay the low-cost habits that make it possible later:
1. Separate **simulation** (deterministic, input-in → state-out) from **presentation** (Unity
   GameObjects, particles, audio).
2. Funnel all gameplay randomness through one seeded RNG.
3. Keep the full game state serializable (no hidden state in MonoBehaviour fields that the sim
   relies on).
That's it. Anything more is premature.

## 6. Testing
- **EditMode unit tests** for the pure-C# `VehicleDynamics` and knockback math (no scene needed).
- A `TestRoom` scene with a dummy that displays % and resets, plus the debug frame-data overlay,
  for tuning move feel.
- The Milestone 0 greybox scene is itself the acceptance test for the stage mechanic.
