---
name: game-loop-architecture
description: "Design deterministic fixed-timestep game loops, explicit game state machines, input decoupling, zero-allocation update pipelines, and multi-FPS verification."
---

# Game loop architecture

## Separate simulation time from presentation

Use one authoritative integer tick and fixed seconds per step, typically `1 / 60`. Try `1 / 120` when collision and input tests justify the cost on the weakest device. On each animation frame, accumulate monotonic elapsed time, run zero or more ticks, and interpolate render snapshots with the remainder. Keep positions, rotations, and other display state in two preallocated buffers. Before each tick, retain the current state as the previous state, then write the new current state after simulation. Use linear position interpolation and quaternion slerp. On spawn, teleport, or resume from a suspended scene, copy current into previous to suppress unintended sweeps.

```text
stepSeconds = 1 / 60
maxFrameSeconds = 0.100
maxSteps = 5

onFrame(now):
    elapsed = clamp(now - lastFrameTime, 0, maxFrameSeconds)
    lastFrameTime = now
    updateMenusWithRealTime(elapsed)
    if state == Playing:
        accumulator += elapsed
        steps = 0
        while accumulator >= stepSeconds and steps < maxSteps and state == Playing:
            previous.copyFrom(current)
            input.writeSnapshotForTick(tick, scratchInput)
            simulate(tick, stepSeconds, scratchInput)
            current.captureWorld()
            tick += 1
            accumulator -= stepSeconds
            applyPendingTransition()
            steps += 1
        if accumulator >= stepSeconds:
            countDiscardedTicks(accumulator, stepSeconds)
            accumulator %= stepSeconds
    present(previous, current, accumulator / stepSeconds)
```

Normalize animation frame timestamps to seconds once and initialize the clock on the first callback. The cap above discards excess wall time for a local game, without advancing the tick counter through work that never ran. Count clamped wall time and dropped backlog separately. On visibility loss, pause or suspend local play, clear the accumulator, and reset the clock on visibility restoration. A server-synchronized runtime needs a bounded resynchronization or catch-up policy that preserves its authoritative tick sequence. Use tick deadlines for cooldowns, coyote time, and gameplay timers. Drive menu animation, accessibility transitions, and loading feedback with presentation time.

## Commit input and lifecycle changes at tick boundaries

Have DOM and device callbacks update held state and queue press and release edges into a preallocated ring. Assign an eligible tick and sequence number at ingestion, and record the resulting per-tick input for replay. Poll analog controls with a consistent dead zone and hold the sampled values until the next poll. Consume each edge once on its eligible tick, hold continuous state across catch-up ticks, and retain edges across render frames with no tick. A press and release between two ticks should remain observable in order. On blur or device disconnect, release held state, clear obsolete edges, and define an overflow policy that avoids stuck inputs. During pause, route UI actions to the menu and clear stale gameplay edges before resuming.

Define legal transitions among `Boot`, `Loading`, `Title`, `Playing`, `Paused`, `Victory`, and `GameOver`. Request transitions during simulation and commit them after the current tick. Keep cleanup and initialization in paired exit and entry handlers tied to a session generation. For example, suspend gameplay audio and collapse the interpolation snapshots on pause, then reset the clock and accumulator before accepting new gameplay input. On restart, reset RNG, score, entity pools, queues, and timers, and invalidate pending callbacks and asset requests from the previous match. Check the generation before applying an asynchronous load completion.

## Make the tick order explicit

Sample committed input, resolve intent and AI, step physics, apply contacts and gameplay effects, then publish events and the render snapshot. Handle creation and removal at defined phase boundaries. Stable IDs and a deterministic tie breaker give simultaneous events a reproducible order. Seed a match-owned PRNG and record its initial seed and draw order. Separate cosmetic randomness so a graphics setting cannot alter enemy decisions. Keep wall time, render interpolation, and asynchronous completion out of simulation state unless the result is committed as a recorded tick event. Same-build repeatability needs stable inputs and iteration order. Cross-platform or cross-engine replay also requires proving floating-point and physics determinism on the supported targets, or choosing a verified deterministic simulation representation.

Allocate entity state, snapshots, scratch vectors, collision buffers, and event storage at load. Use bounded queues and recycle storage on each tick. Audit allocations after warmup, including helper methods and physics wrappers. Start with tick ceilings such as 1 ms for input and AI and 3 ms for physics on the weakest device. Reserve CPU time for animation, render submission, and audio. Record p50, p95, and p99 frame intervals, tick time, and saturated catch-up frames in a sampled profiler.

## Verify with recorded inputs and synthetic frame schedules

Drive the frame callback with synthetic 30, 60, and 144 FPS schedules plus jitter. Replay the same tick-indexed inputs to the same tick count and compare a canonical snapshot at checkpoints, including positions, score, cooldown deadlines, event IDs, and PRNG state. Check jump apex, travel distances, contact timing, and animation continuity. Use exact comparisons for discrete state and explicitly chosen tolerances for floating-point observations where the contract allows them. Exercise a frame with no tick and a frame with multiple ticks. Verify short taps, one-shot effects, and input expiry in both cases. Test a separate deliberate long frame and assert the configured catch-up cap and discard policy. Pause and resume five times mid-action, then restart ten matches and check initial state, retained resources, and listener counts.
