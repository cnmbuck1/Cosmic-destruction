# Implementation notes

## Build 6 (one brick castle per level, each with its own personality)

Chris's asks, in order: one robust structure per level ("more pentagon, less leaning tower of Pisa", castle towers welcome); then taller walls and "hundreds of smaller blocks rather than 20 bigger blocks"; then "they all play exactly the same: aim middle, move left and right". So every level is now one brick castle with its own shape and its own way to crack it.

| # | Castle | Shape | How to crack it |
| --- | --- | --- | --- |
| 1 | Lunar Gateway | small pentagon fort with a gate | through the gate to the keep |
| 2 | Twin Spires | two 4 m spires, low gatehouse wall | aim high; most bricks are in the spires |
| 3 | Orbital Citadel | low octagon ring, tall two-tier citadel | lob over the ring |
| 4 | Neon Pylons | square fort left, wall out to a tall pylon right | off-center targets |
| 5 | Relay Array | high bridge with cores on two brick piers | knock out a pier |
| 6 | Jade Steps | stepped pyramid of nested rings | peel the rings |
| 7 | Arc Causeway | narrow and deep, keep at the far end | shoot down the line / lob |
| 8 | Sentinel Wall | very tall front wall, keep hidden behind | arc over |
| 9 | Cryo Spires | seven needles on an arc, low gravity | start the dominoes |
| 10 | Reactor Ring | hexagon of core towers around a reactor donjon | |
| 11 | Twin Bastions | kite/arrowhead pointing at the cannon | break the point, then the flanks |
| 12 | Prism Keep | one colossal three-tier keep | hit it low and topple it |
| 13 | Crown of the Void | outer pentagon plus inner ward with four spires | walls within walls |
| 14 | Rust Towers | zigzag skyline of log towers | each tower stands alone |
| 15 | Valles Span | log-pier bridge; shields guard the piers | hit the deck or lob |
| 16 | Olympus Steps | big stepped mound | peel the rings |
| 17 | Red Citadel | hexagon outer ring plus inner ward | breach outer, then inner |
| 18 | Phobos Array | lopsided: low yard left, tall log cluster right | off-center, behind shields |
| 19 | Dust Devil | six swept arms around a core | |
| 20 | Crown of Mars | pentagon of log towers around a stepped citadel | everything |

- Kit (web preview `LEVELS` block): `turret`, `curtain`, `ringCourse`, `donjon` (stacked tiers), `keep`, `terraces` (nested rings), `chain` (towers at arbitrary points joined by walls; `skip` anchors a wall to an existing tower), `bridge`, `fortress` (regular polygon).
- Block kind `brick`, density 15 (a wall brick is about 0.75 kg). At density 6 the 14 kg orb plowed through and most castles fell in one or two shots.
- Level toughness `impactScale` (web: `tough`) scales the high-energy impact per level; armored castles absorb part of each blast.
- Impact presets A and B: radius 2.0 -> 1.5 m.
- Footprint: the island's physics floor narrows at the back (rel. z -2.0 spans only x -1..2); castles stay within |x| <= 3, z -2..3.1. Shield walls at z 2.6-2.85.
- 112 to 355 pieces per level. Frame rate with 300+ bodies on a device is not verified; the CI simulator is CPU-rendered.
- Foundations (heavy non-targets) are static (BlockSpec.isStatic): heavy bricks on light dynamic foundations made SceneKit towers sag and fall unprovoked. The web preview also needed `body.aabbNeedsUpdate = true` for static bodies.
- Checks: no overlapping pieces; all levels stand still for 8 s with and without stabilizer damping (web) and with the stabilizer released and no shot (iOS CI `-SmokeTestIdle`); an un-aimed first shot hits every level. iOS (SceneKit) is more destructive than the web preview, so check CI smoke results too.

## Build 5 (planets every 10 levels, FIRE button, 20 levels)

- Worlds: levels 1–10 are on the Moon, 11–20 on Mars, and 21–80 will be Mercury, Venus, Jupiter, Saturn, Uranus and Neptune. A world is only the look: a painted equirectangular sky with its planet (Earth over the Moon, Phobos and Deimos over Mars, the Sun for Mercury, cloud decks for Venus, and the giants themselves), a ground tint, recolored glowing veins, and relit scenes. Physics stay per level. Data: `Core/WorldTheme.swift` and `WORLDS` in the web preview; sky painting: `Scene/SkyPainter.swift` and `spaceTexture(w)`.
- Sky placement: the default camera looks down -z, which is u = 0.25 in the web sky image and u = 0.5 in SceneKit (`SkyPainter.viewCenterU`). In portrait the visible sky is a thin band about 5° above to 8° below the horizon, so planets sit near the horizon to the sides of the structure.
- Arriving on a world shows a "WORLD n · NAME" title card. The level list is grouped by world, and worlds without levels show as coming soon.
- FIRE button: lifting the finger only sets the aim; the FIRE button (bottom right) launches. Space or Enter also fires in the web preview.
- Mars levels 14–20 add a log tower (beams laid in alternating directions under an energy core; on armored levels the logs are reinforced). Most Mars levels put shield walls in front, so lobbed shots matter.
- Fixed in the web preview: cannon.js 0.6.2's sweep-and-prune broadphase sorted bodies by AABB but ended each sweep using bounding spheres, so it skipped contacts between long, thin pieces and some towers collapsed on load. The sweep now uses the AABB. Levels 1–13 balance the same after the fix. SceneKit is not affected.

## Build 4 (13 levels)

- Levels are authored once, in `web-preview/index.html` (the `LEVELS` block and its structure kit: pylon, gate, ziggurat, spire, bridge, wall). `node tools/export-levels.js` regenerates `CosmicDestruction/Core/Levels.swift`; never edit that file by hand.
- Difficulty comes from more separate pieces (one direct hit wrecks about one piece), armored `reinforced` blocks, fixed `barrier` shield walls that force arcing shots, and higher targets. Shots vary per level (5 to 11).
- Impact resistance: blocks up to 0.55 kg use the Build 3 curve; heavier ones get clamp((0.55 / mass)^0.6, 0.3, 1).
- Neon trims: cyan (original), magenta (L4), lime (L6), amber (L8), red (L10), violet (L12).
- Balance check: a scripted player aims at a random standing block with ±3° error and lobs after a blocked shot; it uses a synchronous test hook (`__cd.run`) so 16 runs of all 13 levels take a few minutes. Average shots to win rise from 2.3 (L1) to 7.3 (L13); win rate drops to about 70% on L13.
- Fixed in the web preview: the island's floor physics missed its back 1.2 m (an angle-wrap bug in `radiusAt`), so blocks pushed there sank through the visible ground.

## Build 3.0 (Level 1 gameplay redesign)

Root causes found in v0.2.0 before changing anything:

- The cannon sat 10.4 m from the structure on an 18 × 16 m platform, so Level 1 filled about 15% of the screen height.
- The radial impulse used quadratic falloff over 2.4 m with a mass-scaled cap, so a block 1 m from the hit got only about 2.5 m/s.
- Debris had 4+ m of flat ground to cross before it could reach an edge, so almost nothing fell into the void.
- Progress counted only blocks that fell off the platform, so a wrecked structure could still read 10%.

What changed (web preview and iOS are kept in step):

| Area | Value |
| --- | --- |
| Island | 7.8 × 10 m, centered at z −0.6, 2.2 m thick, nearly convex (no bites), craters only in the rim band |
| Cannon | z 3.4, drawn at 72% scale |
| Camera | elevation 5.4, 4.2 m behind the cannon, looks at (origin.x, 1.2, origin.z + 0.6), horizontal FOV 38° |
| Orb | 14 kg, radius 0.4, launch 30 m/s |
| Blocks | standard 0.55 kg per 0.8 m cube, heavy 1.8, friction 0.42, restitution 0.12, damping 0.02 / 0.04, max speed 26 m/s |
| Impact energy | clamp(incoming speed / launch speed, 0.3, 1.2), halved for the orb's second impact; max 2 impacts per orb, 0.25 s apart |
| Displacement | a target counts once it moves > 0.7 m from its slot or tilts > 30° |
| Score | 100 per displaced target, 150 per target in the void, 250 per unused shot at victory |

Impact presets (`ImpactPreset`, debug switch in the HUD and the debug panel):

| Preset | Δv (m/s) | Radius | Forward | Radial | Up | Spin | Cap | Falloff exp. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A Moderate | 6.5 | 2.0 | 0.7 | 0.35 | 0.25 | 3 | 9 | 1.4 |
| B Powerful (default) | 10.5 | 2.0 | 0.7 | 0.3 | 0.35 | 5 | 14 | 1.2 |
| C Spectacular | 15 | 3.2 | 0.6 | 0.5 | 0.45 | 8 | 20 | 1.0 |

Each block within the radius gets Δv × energy × (1 − d/r)^falloff × clamp((0.55 / mass)^0.2, 0.6, 1.15), capped, along normalize(forward × incoming + radial × horizontal-away + up × Y), plus tumble about the axis perpendicular to the push. The struck block counts as distance 0. SceneKit reports contacts after resolving them, so the orb's velocity from the previous frame is used as the incoming velocity.

Level 1 (Lunar Gateway) is now three separate pieces: two pylons at x ±2.3 and a central gate. 5 shots, 60% target, stars at 2 / 3 / 5 shots. Levels 2 and 3 were moved onto the smaller island with 5 shots and a 70% target but were not rebalanced.

Verification so far (web preview, cannon.js, headless): every direct hit on one piece destroys it (33%, 4–7 blocks into the void) under presets A and B; a simulated new player with ±2.5° aim error wins in 2–3 shots. The iOS build is checked by CI only; feel and frame rate on a device are not verified.

## Build sheet 2.0 (v0.2.0)

Goal: destroying futuristic structures on a moon suspended over an endless
void, not shooting blocks on a circular board.

- **Destruction physics.** `DestructionPhysicsConfig` (Core/GameConfig.swift)
  holds every tunable value. On a significant orb hit, `GameSession` triggers a
  supplemental radial impulse (`StructureManager.applyRadialImpulse`) with
  quadratic distance falloff, a forward bias along the shot, an upward
  component, impulses scaled by block mass, and a hard clamp. It fires at most
  twice per orb, with a 0.3 s cooldown. The struck block also gets an extra
  push (`orbImpulseMultiplier`). Block speed is clamped every frame.
- **No invisible walls.** `AbyssCleanupManager` lets debris fall freely. It
  fades it between 4 m and 22 m below the platform (or very far sideways) and
  removes it only once it is fully faded.
- **Components.** standard, beam, column, heavy, wedge (triangular prism with
  a convex-hull body), and energy. Only energy cores glow. Columns are 2.5x
  denser so stacks never sit heavy-on-light, which makes solvers jitter.
- **Levels.** Lunar Gateway (21 pieces), Twin Spires (31), Orbital Citadel
  (37). All were checked for stability with a headless cannon.js simulation
  over 8 s at both stabilizer damping and zero damping (max drift under 6 cm).
  Each level has a `defaultElevation`, so an un-aimed first shot hits the
  structure instead of flying through the gate or under the deck.
- **Lunar fragment.** `PlatformBuilder` builds an 18 x 16 m fragment from
  custom meshes: an irregular outline (harmonic noise plus bites), a top
  surface that is exactly flat over the play area and cratered in the outer
  band, stacked strata rows, and a tapering rocky root under the island.
  Neon is limited to broken cyan edge accents, sparse fractures and veins,
  crystals, and the energy circle under the structure. Physics is a flat
  convex slab with its top at y = 0.
- **Camera.** It sits behind and above the cannon, tilted about 32 degrees
  down. The structure is in the upper third and the fragment's front edge,
  with the void beneath it, is at the bottom. Wide levels pull back via
  `cameraPullBack`. After the first impact the look target leans up to 18%
  toward it and eases back.
- **Completion.** A shot resolves when the orb is done, every block on the
  platform is below the settle speed, and nothing significant has collided
  for 0.5 s, or after 5 s. Victory waits 1.1 s so the collapse can play out.
- **HUD.** "DESTRUCTION: 65%" has a rolling number and a pulse on each
  increase.
- **Effects.** An expanding flat cyan shockwave plays at each supplemental
  impulse. Up to 6 debris pieces moving faster than 7 m/s carry glowing
  trails. Camera shake is scaled by `cameraShakeIntensity`.

# Prototype v0.1.0

## Architecture

| Spec component | Implementation |
|---|---|
| GameManager | `Core/GameManager.swift`: phases (aiming → resolving → won / failing → failed), shot counting, resolution timing, star scoring. Pure Swift, so it's unit-testable. |
| LevelManager | `Core/LevelManager.swift` + `Core/Levels.swift` (hand-authored block lists) + `Core/LevelDefinition.swift`. |
| SceneManager | `Scene/SceneManager.swift`: background, lighting, camera rig, containers, cleanup. Platform in `Scene/PlatformBuilder.swift`. |
| CannonController | `Gameplay/CannonController.swift`: geometry, yaw/elevation limits, charge glow, recoil. |
| OrbController | `Gameplay/OrbController.swift` (physics, lifecycle, cap of 3 active orbs) + `Gameplay/OrbVisual.swift` (swappable visual). |
| StructureManager | `Gameplay/StructureManager.swift`: builds blocks, tracks targets, displacement, abyss fade and cleanup. |
| EffectsManager | `Effects/EffectsManager.swift`. |
| AudioManager | `Audio/AudioManager.swift` (sound + haptics) + `Audio/SoundSynth.swift`. |
| GameUI | `UI/*`: HUD, overlays, menus; aiming indicator in `Gameplay/TrajectoryIndicator.swift`. |

`Engine/GameSession.swift` is the coordinator. It owns the SceneKit systems and
the engine-agnostic `GameManager`, and runs the game loop. Moving to RealityKit
means replacing `Scene/`, `Gameplay/`, `Effects/` and `GameSession`, while
`Core/` and `UI/` stay as they are.

## Key decisions

- **Main-thread game loop.** A `CADisplayLink` drives all game logic on the
  main thread. SceneKit physics contacts arrive on its render thread, so
  `ContactCollector` buffers them behind a lock and the loop drains them each
  frame. This keeps every gameplay class single-threaded and `@MainActor`.
- **Simulation clock.** Resolution timers use a clock that advances with
  physics speed and stops while paused. Pause and slow motion therefore never
  cut a shot short.
- **Stable stacks at load.** Blocks start a few millimeters apart vertically.
  Until the first shot they get heavy damping (`stabilizerDamping`), which
  stops the start-of-level jitter and creep that rigid-body stacks often show.
  Damping goes back to normal the moment the player fires.
- **Removal rule.** A target counts as removed once its center drops below
  `y = -1.6` (just under the platform's 1.5 m thickness) or leaves the ±12.5 m
  play area. Small moves and rotations never count.
- **Abyss.** Falling blocks keep simulating. Between y = -5 and y = -18 they
  fade and shrink (the scaling is on a child visual node, so physics isn't
  disturbed), and below -18 they are removed.
- **Shot resolution.** The next shot unlocks after at least 1 s, once the orb
  has resolved and the on-platform blocks have settled, or after at most 4.5 s.
  If the objective is already met, it ends early.
- **Failure grace.** After the last shot, there is a 1 s settle window before
  the Level Failed overlay. A block that falls during that window can still
  win the level.
- **Slow motion.** This triggers once per shot, when at least 35% of target
  blocks have moved more than 0.6 m during that shot. It runs at 0.3× physics
  speed for 0.4 s, then eases back over 0.25 s. It can be turned off in the
  developer settings.
- **Visuals.** HDR camera with bloom, PBR materials, and a procedural
  equirectangular starfield/nebula that also serves as the reflection
  environment. One shadow-casting directional light. Materials and block
  geometry are shared and cached.
- **Platform.** An irregular superellipse outline is extruded with `SCNShape`.
  Its collision shape is a convex hull: stable and cheap, but up to about
  0.3 m generous at the notches in the edge. Glowing rims are slightly larger
  thin copies of the outline that show along the edge.
- **Audio.** All sounds are synthesized at launch with `AVAudioEngine` (sine
  sweeps, filtered noise, arpeggios, and a seamless ambient drone loop). There
  are no audio files and no licensing questions. If the engine fails to start,
  the game continues silently.
- **Orb branding.** `SignatureOrbVisual` is a placeholder that uses no logo or
  wordmark. To use the final design, implement `OrbVisual` and assign it to
  `OrbController.visual`.
- **Swift 5 language mode** with minimal concurrency checking, chosen for
  prototype speed. Moving to Swift 6 strict concurrency is a later cleanup.

## Tuning starting points (`Core/GameConfig.swift`)

| Value | Default |
|---|---|
| Orb mass / radius | 12 kg / 0.4 m |
| Launch speed | 24 m/s |
| Gravity | -12 (levels 1 and 2), -10 (level 3) |
| Block mass | 0.55 kg per 0.8 m cube (heavy 1.8 kg, scaled by volume and kind density) |
| Block friction / restitution | 0.55 / 0.12 |
| Radial impulse | strength 7.5, radius 2.4 m, vertical 0.35, forward bias 0.45, max 9 |
| Max block speed | 22 m/s |
| Physics timestep | 1/120 s |
| Camera | horizontal FOV 60°, elevation 7.6 m, 4.2 m behind the cannon |

(Values updated for v0.2.0.)

These values have **not been playtested on a device yet**. Use the debug
overlay sliders to tune feel, then copy the values you like back into
`PhysicsTuning`.

## Known gaps

- No unit test target yet. `GameManager`, `LevelDefinition.stars`, and
  `ProgressStore` are written to be testable.
- The app icon slot is empty (the asset catalog only has a placeholder entry).
- Level difficulty and the 80% threshold need tuning in real playtests.
- There is no collapse-specific camera dolly. Only shake and slow motion are
  used, to keep the camera from disorienting the player.

## Suggested next iteration

1. Playtest on device and tune `PhysicsTuning` and the level layouts.
2. Add an XCTest target covering GameManager, scoring, and progression.
3. Energy block mechanic (for example, chain-reaction pulse on impact).
4. App icon and the final branded orb visual.
5. More levels, data-driven (JSON) once the format settles.
6. Profile with Instruments (draw calls, physics cost at 40+ bodies).
