---
layout: default
title: Semester 1 Summary
---

# Semester 1 Summary

**10 December 2026 · Project Void: Breach (黑洞：突破收容) · Group progress review**

| | |
|---|---|
| Project | Project Void: Breach (黑洞：突破收容) — 3D mobile action-puzzle |
| Engine / platform | Tuanjie (Unity) 2022.3.62t6, C#; Android and iOS |
| Team | Lin Siu Wai · Kuang Tsz Hei · Yu Sai Ho |
| Supervisor | Vincent Lam |

## What the game is

The player controls a black hole that has escaped from a containment laboratory. It moves through the facility, absorbs matter to grow, and at the end of the level fights a military helicopter gunship. The core loop is: absorb → grow → survive the boss → absorb what the boss throws at you and send it back.

## What is playable now

By the end of Semester 1 the whole loop exists in one playable scene:

1. **The black hole** — moves with a virtual joystick, absorbs props and debris on contact, grows as it absorbs, and is destroyed by the kill zone if it falls out of the level.
2. **The boss fight** — the helicopter keeps its distance, dives in to strafe, warns the player with a red rectangle on the ground, fires a locked sweep that can be dodged, and launches homing missiles.
3. **The counter-attack** — each boss missile leaves an energy payload on the ground. The hole absorbs it, and the charge can be fired back as a homing missile worth a quarter of the boss's health.
4. **The second stage** — at 50 % health the boss enters a berserk phase: three strafes, a staggered four-missile salvo, and a pulse battery drop. Counter-attack missiles stop damaging it in this phase; only the pulse wave does.

## What each member did

| Member | Work completed in Semester 1 |
|---|---|
| **Lin Siu Wai** | Black hole mechanics: touch movement, absorption, growth and scaling, the kill zone and score; HUD. |
| **Kuang Tsz Hei** | Boss system: state machine, machine-gun strafing run with ground warning, homing missiles and reload, counter-attack loop (payload, reflected missile, pulse wave), berserk phase, audio and effects integration. |
| **Yu Sai Ho** | Level design: the laboratory layout, prop placement, obstacle and cover placement, lighting, and the boss arena. |

## Technical summary

- **Engine** — Tuanjie (Unity) 2022.3, Universal Render Pipeline, C#.
- **Boss** — a coroutine-driven state machine (`Idle`, `NormalAttack`, `BerserkMode`, `Defeated`). Attacks are coroutines so they can be interrupted safely by a phase change; all cleanup is in `finally` blocks.
- **Damage** — a single `IDamageable` interface used by the player, the boss and the projectiles, instead of message passing.
- **Telegraphing** — every attack that can hurt the player is previewed: the strafe line is projected on the ground for 0.7 s before the burst starts, and the aim is locked when the burst begins, so moving sideways avoids it.
- **Cross-team interface** — the payload is a plain rigidbody. The boss drops it, the teammate's absorption system takes it, and the inventory simply counts it. Neither system needs to know about the other.

## What is still missing

| Item | Plan |
|---|---|
| Boss health bar and hit feedback | December |
| Pulse wave tuning and the berserk interaction | December |
| Mobile performance pass on a real handset | December |
| Arena transition and the camera sequence that introduces the fight | December |
| Code cleanup — `BossController` is around 1,400 lines and needs splitting | After feature freeze |

## Next semester

The plan for Semester 2 is to finish the arena sequence, tune the fight with play-tests, and move from a single playable scene to a complete level. The Interim Report in January will cover the full implementation in detail.

---

*The three development diary entries below record the work period by period:*
[Entry 1](2026-10-15-entry-01.md) · [Entry 2](2026-11-13-entry-02.md) · [Entry 3](2026-12-10-entry-03.md)
