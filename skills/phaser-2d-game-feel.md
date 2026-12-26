---
name: phaser-2d-game-feel
description: "Craft responsive Phaser 2D gameplay with clean scene lifecycle management, input buffering, coyote time, fair hitboxes, and restrained visual feedback."
---

# Phaser 2D Game Feel

Use this procedure when implementing or polishing 2D action, platformer, or arcade games in Phaser.

## 1. Clean Phaser Scene Lifecycle
- Keep asset loading in `preload()`, object wiring in `create()`, and per-frame logic in `update(time, delta)`.
- Register a `shutdown` event handler in `create()` to remove custom event emitters, clear timed events, stop looping sounds, and release external references.
- Use dedicated overlay scenes (`scene.launch` for HUD and Pause) so UI layout stays decoupled from camera zoom and world scroll.

## 2. Responsive Movement and Control Tuning
- Implement jump input buffering (100 to 150 ms) so pressing jump slightly before touching ground still triggers on landing.
- Implement coyote time (80 to 120 ms) after walking off a platform edge so late jumps succeed reliably.
- Support variable jump height by cutting upward velocity when the jump key is released early, and reduce gravity slightly near the jump apex for extra air control.
- Use distinct ground and air acceleration curves so horizontal movement feels snappy without slippery sliding.

## 3. Physics and Hitbox Hygiene
- Size Arcade Physics bodies explicitly with `body.setSize()` and `body.setOffset()` instead of accepting raw transparent sprite borders.
- Keep player hurtboxes 15 to 25 percent smaller than the visible character body while keeping attack hitboxes slightly generous.
- Cap maximum fall velocity so fast actors never tunnel through thin one-way platforms or tilemap colliders.

## 4. Restraint in Game Juice and Audio Feedback
- Apply brief hit-stop (30 to 60 ms) on heavy impacts so collisions carry tangible weight without feeling sluggish.
- Keep camera shake short (80 to 150 ms) with low intensity and smooth decay; provide a reduced-motion toggle that disables shake while preserving visual flashes.
- Pool bullets, hit sparks, and floating damage text using Phaser Groups with `maxSize` caps so combat bursts never spike GC.
- Vary SFX playback rate slightly (plus or minus 6 percent) on repeated footstep and weapon sounds to avoid listener fatigue.

## 5. Pixel Crispness and Verification
- For pixel art games, enable `pixelArt: true`, `roundPixels: true`, and integer camera zoom to prevent sub-pixel shimmer and tilemap seam lines.
- Playtest ten rapid restarts via `scene.restart()` and verify zero duplicate input handlers, zero lingering audio loops, and consistent frame pacing.
