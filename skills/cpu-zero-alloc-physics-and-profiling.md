---
name: cpu-zero-alloc-physics-and-profiling
description: "Eliminate GC stalls with typed-array pools, spatial partitioning, fixed-step physics tuning, Web Worker offloading, and systematic frame-time and GPU profiling."
---

# CPU zero allocation, physics, and profiling

## Make hot storage bounded

Size typed-array object pools using stress-scene high-water marks. For 16,384 entities, six `Float32Array` fields for position and velocity cost 384 KiB. A structure of arrays lets movement stream those six fields while broadphase touches only bounds. Keep a dense typed array of live slots, an inverse slot-to-index table, and a free stack. On despawn swap in the final live slot and repair its inverse index. Tag external handles with a generation counter so late collision or worker events cannot target a reused slot. Use stable IDs and an explicit order for operations whose results depend on iteration, such as damage resolution. Swap removal is order-dependent.

Preallocate contact output, candidate-pair buffers, math scratch values, and event queues. Reuse records with explicit counts and write indices. Audit helpers such as vector clones, closures, object spread, array filtering, and physics accessors that return fresh wrappers. Read back only bodies that need presentation updates if the engine binding allocates per accessor. Measure JavaScript and native allocation separately. Choose an exhaustion policy for each pool. Drop a cosmetic emitter at capacity, and flag a blocking capacity error when an authoritative simulation buffer would overflow. Test repeated slot reuse and force exhaustion in a stress fixture.

## Reduce collision candidates before solving

Start with a uniform grid for similarly sized dynamic bodies and choose a cell width near their typical interaction diameter. Insert each AABB into all overlapping cells, preallocate the membership entries, and handle giant bodies in a separate bounded list or tree. For per-body queries, stamp candidates to avoid revisiting a slot across cells and emit only pairs with ascending stable IDs when every live body queries. Reset stamps on counter rollover. For fast movers, query swept AABBs from the previous transform to the predicted one. Measure peak occupancy, unique pair count, rejected pairs, and narrow-phase contact cost. A dense pile in one cell can still produce quadratic pairs.

Use a quadtree in sparse planar worlds and an octree in sparse 3D worlds when uneven object density makes fixed cells expensive. Use a BVH for static triangle collision and long rays, or a dynamic AABB tree when bodies vary greatly in size and membership changes frequently. Loose bounds or refitting can reduce maintenance cost. Measure rebuild time and memory together with query time. Apply collision masks early and compare candidate results with a brute-force small fixture that crosses cell boundaries, including negative coordinates and large colliders.

## Step and tune in engine units

Use a fixed world tick such as 60 Hz and set Rapier's timestep in seconds to match it. Keep catch-up steps bounded by the outer game loop. Validate mass ratios, collider thickness, gravity, and scale before raising solver iterations. Test stacks, slopes, and fast movers. For Rapier, allow idle dynamic bodies to sleep and wake them on relevant impulses, player actions, or scripted changes. Enable CCD on select fast dynamic bodies when their travel in one tick approaches the thinnest obstacle they must hit. Measure active CCD cost and raise the CCD substep limit only when a repro shows remaining missed impacts or inadequate motion. Solver iterations, world ticks, and CCD substeps address different errors.

For Phaser Arcade Physics, align the world step with the game's fixed update. If stepping manually, disable automatic stepping and follow the pinned Phaser API's time units. Sleeping and continuous collision need explicit gameplay handling here. Disable or park simulation for inactive bodies with a defined wake trigger, and use a segment or swept-AABB test for fast projectiles against thin obstacles. Exercise waking on overlap or proximity whenever parked bodies can become relevant, and verify that extra release or collision events cannot fire twice.

## Offload work without creating a frame barrier

Move broadphase, path searches, or a whole physics world to a Web Worker when a trace shows enough work to pay for handoff. Let a single owner advance authoritative state. Transfer preallocated buffers from a small pool and return them to their producer after consumption. Transferred buffers are detached from the sender. Tag input and snapshots with tick and world generation, publish complete snapshots, and discard late replies after reload. Interpolate the latest complete snapshots so rendering can continue during a round trip. Measure input-to-visible latency. For shared memory, feature-detect cross-origin isolation and publish a ready slot with Atomics after completing writes. Reuse it only after acknowledgement. Keep a transferable fallback and avoid blocking the main thread.

## Bisect frame-time tails against a fixed replay

Use a recorded tick input stream, fixed camera route, and the same device and quality settings. Time update phases with a monotonic clock and write samples into a bounded ring. On a 60 Hz target, start with p95 below 4 ms for simulation on the weakest CPU and correlate p50, p95, and p99 frame intervals with allocated bytes, collection pauses, tick backlog, candidate pairs, and worker queue depth. Run steady-state and cold-load captures separately. Inspect browser performance and allocation traces for a long task or GC event. Compare traces after disabling one suspect category at a time, such as broadphase, AI, animation, or render submission, while keeping the recorded workload and camera comparable.

Use asynchronous GPU timer queries when supported, rejecting WebGL disjoint samples and avoiding synchronous readback. On WebGPU, check timestamp-query support and collect results later. Record browser frame intervals alongside GPU times because presentation, uploads, and CPU scheduling also contribute. Lower resolution as a controlled fill-rate probe. Re-run the full workload after each fix and compare percentiles and worst event windows. Accept a change only after collision results, sleep and wake behavior, and replay outcomes still pass under stress.
