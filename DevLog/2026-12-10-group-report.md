---
layout: default
title: Group Progress Report — Semester 1
---

# Progress Report — Group

**10 December 2026 · Project Void: Breach (黑洞：突破收容)**

| | |
|---|---|
| Project | Project Void: Breach (黑洞：突破收容) — 3D mobile action-puzzle |
| Engine / platform | Tuanjie (Unity) 2022.3.62t6, C#; Android and iOS |
| Team | Lin Siu Wai · Kuang Tsz Hei · Yu Sai Ho |
| Supervisor | Vincent Lam |
| Period covered | Semester 1 (October – December 2026) |

This page combines the individual progress reports of the group. Each section is written by the member responsible for that part of the project and describes only their own work.

---

# Yu Sai Ho — Level design

## What I did

Over this period I built and dressed the two spaces the game plays in: a small outer laboratory (Level 1) and the main facility (Level 2).

- **Level 1 — laboratory.** One 12 × 16 m room laid on a 3 × 4 grid of 4 m floor modules, closed by 27 wall segments and 4 corner posts with a single opening left on the south side. Four stasis tanks, three consoles and a containment door carry the story. The protagonist, Black Hole, will appear in this scene.
- **Level 2 — Experimental Studio.** A 40 × 35 m L-shaped plan built from 68 floor modules, 58 wall segments, 4 pillars and 33 corner posts, with 6 doors and 6 ceiling screens. The partitions split it into energy, medical, storage and living rooms, and 118 props and obstacles are dressed so that each room can be identified from its contents alone. Once you clear the first level, you will move on to the second level.
- **Lighting and readability.** Level 1 runs on 7 point lights plus emissive materials; Level 2 on 18 lights, with pillar lights and strip lights tracing the room edges. Exposure is kept low on purpose so the neon is the only highlight, which keeps the facility reading as half-running and half-abandoned.

### Screenshots

**Level 1 — laboratory**

| Before | After |
|---|---|
| ![Level 1 after the structural pass](images/yu-level1-before.png) | ![Level 1 dressed and lit](images/yu-level1-after.png) |
| Level 1 after the structural pass — 27 wall segments and 4 corner posts, with the single south opening left unblocked. | Level 1 dressed and lit: the directional light switched off, so the 7 point lights (green tanks, orange-red beacons, cyan consoles) carry the whole room. |

The room is meant to read as one sealed box: a single 12 × 16 m floor, walls on all four sides with only the south door, and one stasis tank in the centre so the eye lands there first. The other three tanks repeat evenly along the east wall, which implies the facility's original capacity without any text.

**Level 2 — Experimental Studio**

| Before | After |
|---|---|
| ![Level 2 after the structural pass](images/yu-level2-before.png) | ![Level 2 dressed and lit](images/yu-level2-after.png) |
| Level 2 after the structural pass — floor, walls, posts and doors only. | The same plan dressed and lit. Each room can now be identified from its contents alone, and the 18 lights carry the mood. |

## Problems faced

| Problem | Cause and fix |
|---|---|
| Level 2 went almost black once the walls went up. | The kit materials are dark and I was lighting the hall with a single directional light, which left every interior in shadow. I rebuilt the lighting on the 18 ceiling and pillar lights, dropped the directional light to a low fill that only separates silhouettes, and the rooms became readable while keeping the neon accents. |
| Missing Script errors on almost every imported prop. | The kit came in from a URP template and carried about 22 leftover script components. I backed the prefabs up to a Backups folder first, then removed them one by one until the console was clean and every object could be selected again. |

## Next period

- Add all remaining objects for Level 1 and finalize the design of the entire environment.
- Set up the third scene.
- Adjust Lighting

---

# Lin Siu Wai — Black hole mechanics

## What I did

During this period, I worked on the black hole effect. I made a visual hole that looks like a real opening in the floor, a physical hole that objects can really fall through, and a scoring and growth loop that connects them. I kept the visual hole and the physical hole as two separate systems, linked by one value: HoleController.WorldRadius. This way I can fix one side without breaking the other. I also set up the two-level Cinemachine camera rig: horizontal follow at 0.12 s, right-half drag yaw at 0.15, and dynamic FOV 20–80.

![A hole in the floor viewed from above](images/lin-4.png)

Stencil-based visual hole — I set up three Render Objects passes in URP. A mask disc 0.02 m above the floor writes Stencil=1 with ColorMask 0 and ZWrite On. The inner wall and bottom only draw where Stencil equals 1, with ZTest Always. A Falling Objects Pass redraws absorbed props inside the marked area and does not write depth. This removes the invisible cutting plane, so the player can see the shaft and the prop falling into it.

![The shaft with a prop falling into it](images/lin-1.jpg)

Dynamic physical hole and drop path — A PolygonCollider2D uses a fixed 8-point outer floor boundary and a 32-segment inner circle. The inner circle is recalculated from WorldRadius every frame, and CreateMesh(true, true) feeds a MeshCollider. If position or radius changes by less than 0.01, rebuild is skipped. When an object enters the trigger, HoleAbsorb calls Physics.IgnoreCollision on cached Floor colliders. KillZone at y ≈ −6 destroys and scores the object, so the fall is physical.

![The hole from above with props around it](images/lin-3.png)

Mass-driven growth and movement validation — Growth uses R = min(sqrt(R0² + 0.015·M), 2) with R0 = 0.5, and SmoothDamp over 0.3 s. Movement uses joystick direction rotated by camera yaw at speed 8. IsValid checks a downward ray to Floor, an OverlapSphere against Wall with 0.1 m margin, and 12 rim samples with maxHeightStep 0.3 m. X and Z are tested separately, so the hole slides along walls instead of sticking.

![The hole after growth](images/lin-5.png)

## Problems faced

| Problem | Cause and fix |
|---|---|
| Props looked cut at the hole edge. | The mask wrote depth close to the floor, so the Falling Objects Pass failed the depth test; props underground were also unlit black. I set Depth Compare = Always and Write Depth off, and tested with a lit material. |

![A prop cut at the hole edge](images/lin-2.jpg)

## Next period

- Attach Absorbable to scene props and set mass values instead of relying on Rigidbody.mass fallback.
- Background Music — Added looping background music for Levels 1 and 2.
- Black Hole Health Bar — Added a health bar for the black hole; it decreases when the black hole takes damage, allowing players to see how much "health" it has left.
- Growth UI — Displays the current radius and the mass required for the next stage of growth on the screen, providing players with a clear, visual representation of the black hole's expansion.

---

# Kuang Tsz Hei — Boss battle system

## What I did

The plan for this period was to close the counter-attack loop and to make the berserk phase a real second stage. Both are now playable end to end in the team's URP project.

Everything below builds on the strafing run finished last period: the boss locks an aim line, projects a warning rectangle on the ground for 0.7 s, then walks the burst up from the ground to the player.

![Ground warning zone before a strafe](images/01-telegraph.png)
*The red rectangle is projected on the ground 0.7 s before the burst starts; the aircraft is already diving.*

### Counter-attack loop

Every missile the boss launches drops an energy payload where it left the aircraft.

![The boss launching a missile](images/03-missile-launch.png)
*A missile leaving the pylon, with the energy payload it drops falling beside it.*

The payload is a plain rigidbody, so my teammate's black hole simply absorbs it — no custom magnet logic on my side.

![The black hole absorbing a payload](images/04-absorb.png)
*My teammate's absorb system takes the payload, and the inventory count goes up.*

Picking it up adds one charge to the player's inventory, and the charge can be fired back as a homing missile worth 25 % of the boss's maximum health.

![Reflected missiles returning to the boss](images/05-counterattack.png)
*Counter-attack: the payload launched back, each hit worth 25 % of the boss's health.*

### Berserk phase

At 50 % health the boss does three strafes in a row, then a four-missile salvo, then the pulse battery drop. The salvo is staggered by 0.15 s per missile so the four do not detonate each other on the pylon.

![The berserk salvo](images/06-berserk-salvo.png)
*Berserk phase: four missiles in a staggered salvo, spaced so they do not hit each other.*

Counter-attack missiles do no damage while the boss is berserk, so the second stage cannot be skipped with four consecutive shots; only the pulse wave hurts it.

![The pulse wave](images/07-pulse.png)
*The pulse wave expands from the player, detonates every incoming missile it sweeps through, and is the only thing that damages the boss in this phase.*

### Missiles, audio and URP

The same prefab was being used for the missiles hanging on the aircraft, the dropped pickups and the player's reflected missiles, which meant the pylon missiles fell off at scene start. They are now three separate roles: a bare model for the pylons, a dynamic rigidbody for the pickup, and a launch-time assembly for the reflected missile. When the four pylon missiles are spent, all four are re-instantiated on their original hardpoints after a 0.8 s reload delay.

The machine gun sound is one continuous clip per strafe rather than one shot per bullet, and the boss raises an explicit "firing stopped" event so the clip fades out instead of being cut.

![Tracers during a strafe](images/02-strafe.png)
*A burst in progress — short tracers from both muzzles walking up the locked line towards the player.*

The boss, its scripts and prefabs now live in the team's Universal Render Pipeline project; built-in particle materials had to be rebuilt for URP.

## Problems faced

| Problem | Cause and fix |
|---|---|
| The dropped payload hung in mid-air, then fell through the floor. | Three separate causes in sequence: the rigidbody inherited from the missile prefab was kinematic; after that a non-convex mesh collider is ignored by a dynamic rigidbody; and finally the ground is a zero-thickness plane, which a fast falling object tunnels through under discrete collision. Fixed with a dynamic gravity rigidbody, a convex collider, and `Continuous Dynamic` detection. |
| The gun sound changed speed several times inside one strafe, and kept playing after firing stopped. | The audio component guessed "firing stopped" from the time since the last shot, so a frame hitch made it fade down and restart mid-burst. Replaced with an explicit `OnGunStopped` event raised by the boss. |
| Every effect turned magenta after the move to URP. | The particle materials were built for the built-in pipeline. Converted them to the URP particle shaders; a few still needed their blend mode and alpha corrected by hand. |
| The berserk missiles exploded each other before reaching the player. | All four spawned on the same frame on adjacent pylons. Fixed by staggering the salvo and by making missiles ignore other missiles. |
| The boss could not be damaged by the pulse wave. | The wave's maximum radius (18 m) was smaller than the distance the boss keeps (25 m), so the hit test never passed. |

## Next period

- Boss health bar and hit feedback, using the events already in place.
- Pulse wave radius and the berserk/pulse interaction tuned in play-test.
- Mobile performance pass on a real handset: tracer count, particle budget, frame rate.
- Arena transition and the camera sequence that introduces the fight.
- Code cleanup: `BossController` is around 1,400 lines and needs to be split into attack, movement and telegraph components.
