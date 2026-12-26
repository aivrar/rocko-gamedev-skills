---
name: game-loop-architecture
description: "Design deterministic fixed-timestep game loops, explicit game state machines, input decoupling, and zero-allocation update pipelines."
---

# Game Loop Architecture

Use this procedure whenever structuring or refactoring the core runtime loop of a 2D or 3D game.

## 1. Separate Simulation From Presentation
- Choose a fixed simulation step (`FIXED_DT = 16.67 ms` for 60 Hz, or `8.33 ms` for 120 Hz for fast physics).
- Accumulate elapsed wall-clock delta each frame and clamp the incoming delta to a ceiling (`MAX_FRAME_DT = 100 ms`) so breakpoint pauses or browser tab switches cannot trigger a spiral of death.
- Run zero or more `stepSimulation(FIXED_DT)` ticks while `accumulator >= FIXED_DT`, then compute the normalized interpolation factor `alpha` (remainder divided by `FIXED_DT`, in 0.0 to 1.0) and interpolate visual positions and rotations for rendering.
- Never couple physics integration, cooldown timers, or movement speed directly to raw variable frame delta without clamping and fixed-step integration.

## 2. Enforce an Explicit Lifecycle State Machine
- Model top-level runtime states explicitly: `Boot`, `Loading`, `Title`, `Playing`, `Paused`, `Victory`, and `GameOver`.
- Route all transitions through a single `transitionTo(nextState)` method that runs `onExit` cleanup before `onEnter` initialization.
- Ensure `Paused` freezes the simulation accumulator, gameplay timers, and spatial audio without freezing UI navigation or settings controls.
- Verify that restarting from `GameOver` or `Victory` resets entity pools, score counters, RNG seeds, and active timers cleanly without leaking stale listeners.

## 3. Decouple Input Sampling and Simulation RNG
- Sample keyboard, gamepad, and pointer state into an immutable per-tick input snapshot (pressed, held, released, axis vectors) rather than mutating game entities directly inside OS or DOM event callbacks.
- Route gameplay randomness through an explicit seeded PRNG instance owned by the match state so replays, soak tests, and bug reports reproduce deterministically.

## 4. Guard the Frame Budget
- Partition the 16.67 ms frame budget into explicit ceilings: input and AI, physics, animation, draw submission, and audio.
- Pre-allocate scratch math vectors, matrices, and entity pools during level load; forbid per-frame object allocations inside hot loops.
- Log rolling p50, p95, and p99 frame times in a lightweight debug overlay so regressions surface immediately.

## 5. Verification Checklist
- Run the game at simulated 30 FPS, 60 FPS, and 144 FPS and confirm identical jump heights, travel distances, and cooldown durations.
- Pause and resume five times mid-action and confirm zero teleportation or timer drift.
- Restart a match ten times in a row and verify stable memory usage and deterministic initial state.
