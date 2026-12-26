---
name: phaser-2d-game-feel
description: "Craft responsive Phaser 2D gameplay with clean scene lifecycle management, input buffering, coyote time, fair hitboxes, hit-stop, pooling, and pixel crispness."
---

# Phaser 2D Game Feel

## Own the scene lifetime
Put asset declarations in preload, world construction in create, and presentation in update(time, delta). Keep a separate HUD scene so camera zoom cannot move the interface. Register external subscriptions once per activation; pair each with removal on shutdown. Scene-local emitters differ from the global game emitter: automatic scene teardown does not remove a listener held by an external service. Cancel timers, tweens, asynchronous callbacks and looping sound handles when restarting. Tag asynchronous results with a scene generation token so a late fetch cannot populate the next run.

## Timestamp inputs and contact
Store jumpPressedAt and lastGroundedAt in the same millisecond clock. Start with a 120 ms jump buffer and 100 ms coyote window; treat these as tuning values rather than universal constants. At each simulation step, update the grounded timestamp from the physics body's contact state, then evaluate bufferedJump AND (grounded OR recentlyGrounded). On acceptance consume the buffer, invalidate coyote eligibility, set vertical velocity and mark jumping. Otherwise repeated frames inside the coyote window can grant multiple jumps. Keep a separate releasedSinceJump flag when a held key must not auto-hop. Inspect physics callback order for the pinned Phaser release; contacts from the previous world step need consistent interpretation.

Use acceleration and braking in pixels per second squared. For an intended jump height h and apex time t, choose gravity = 2*h divided by t squared and launch speed = 2*h divided by t. Start at h=64 pixels and t=0.30 seconds, giving approximately 1422 acceleration and 427 launch speed. Cut negative vertical velocity to about 45 percent on early release; do not multiply it each frame while released. Arcade fixed physics and render updates are distinct: never apply movement both in update and a second manual world step. Verify the same apex, travel distance and input acceptance at 30, 60 and 144 rendered frames per second.

## Colliders and reusable actors
Set body size and offset after scaling the sprite; inspect a debug overlay rather than assuming transparent texture borders match geometry. A hurtbox reduced by 15 percent is a starting hypothesis for fairness. Attack volumes should be separate, active only during authored frames and deduplicated by attack ID and target ID. For one-way platforms require downward motion and the previous feet position above the platform top. High velocities can cross thin tiles between steps; cap travel per step, thicken collision surfaces or use a swept segment query for fast projectiles.

Create bounded Groups for bullets and effects. On acquire reset position, velocity, acceleration, body enable state, alpha, scale, tint, animation, owner and hit history. On release disable the body and rendering, stop attached timers and clear references. Exhaustion policy must be explicit: drop a cosmetic spark, but reserve capacity for gameplay projectiles. Profile a sustained worst-case burst and record both active count and allocation rate.

## Impact without corrupting time
Start heavy hit-stop around 40 ms with a cap on chained extension. Freeze the affected simulation or use a controlled scene time scale; manage physics, tweens and animation clocks explicitly because their time scales are independent. Keep pause controls, UI and stop-expiry on an unscaled clock. Camera shake can begin at 100 ms with small amplitude, but expose a zero-shake option. Flash tint and impact sound can preserve feedback when shake is disabled. Never pause the whole game clock and schedule its own unpause on that clock.

## Pixel output and restart evidence
Use pixelArt true, nearest texture filtering and integer camera zoom for deliberately pixelated output. roundPixels affects rendering, not physics; keep subpixel world positions and snap only the image. Avoid fractional CSS scaling, test odd viewport sizes and add atlas extrusion around tile edges. HUD text may need its own high-resolution layer. Run ten rapid restarts, then check single input delivery, zero orphan loops and stable pool counts. Test focus loss while holding jump, death during hit-stop and restart during a delayed callback. Record worst-frame duration as well as averages; a crisp screenshot cannot prove responsive control.
