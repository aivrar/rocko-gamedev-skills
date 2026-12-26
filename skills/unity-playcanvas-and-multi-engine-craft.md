---
name: unity-playcanvas-and-multi-engine-craft
description: "Apply production architecture patterns across Unity C#, PlayCanvas, Gelatin 3D, and custom engines including data assets, batching, async loading, and clean exports."
---

# Unity, PlayCanvas and Multi-Engine Craft

## Start with a portable simulation contract
Define input commands, world state, fixed simulation step, asset IDs and event outputs without engine objects. Adapters translate commands into engine-specific motion and visuals. Keep distances, angles, handedness, gravity and serialization units explicit; a meter convention is insufficient without an up axis and rotation convention. Port a small playable scene first, including loading failure and shutdown, before attempting an entire project. Record the pinned engine version and graphics backend for each target.

## Unity ownership and configuration
Use ScriptableObject assets for immutable designer definitions such as weapon damage and cooldown; keep runtime ammunition and owner state in components or a simulation store. Mutating a shared asset at runtime can affect every consumer and can persist unexpectedly in editor workflows. Validate assets in editor tooling and reject missing references at build time. Subscribe in OnEnable and unsubscribe in OnDisable for enabled-lifetime listeners; pair longer-lived service registration with a clearly defined teardown. Avoid static event subscriptions retaining destroyed scenes.

In Update reuse vectors, buffers and query arrays; avoid LINQ, per-frame string interpolation, boxing and allocating closures in hot paths. Prefer Physics non-allocating queries when suitable, but handle buffer saturation explicitly instead of silently dropping hits. Use the Profiler allocation column and target-device captures to establish zero steady-state managed allocation in the measured loop. FixedUpdate handles fixed simulation, while cameras and UI use a defined presentation phase. Input gathered during rendering must be buffered so short presses survive until the next simulation step.

Use the SRP Batcher with compatible shader constant-buffer layouts to reduce CPU material setup. It does not itself merge all draws. Compare GPU instancing, static batching and mesh merging against memory, culling and material needs. MaterialPropertyBlock behavior and batching compatibility depend on the pipeline; verify the Frame Debugger rather than assuming a win. Jobs and Burst benefit independent data-parallel work in NativeArray layouts; schedule coarse enough jobs to amortize overhead, respect dependencies and dispose native allocations. UnityEngine object APIs generally belong on the main thread.

## Addressable loading and release
Use Addressables asset keys or labels for optional content and retain every operation handle with a named owner. Await completion without blocking the main thread; on failure show recovery and release the handle. Instances created through Addressables need the matching release path, while assets still used by a scene must stay retained. Test cancellation by changing scenes before completion. A late completion must release its resource rather than attach into a destroyed scene. Validate remote catalog versions and offline fallback using pinned build content, and measure both cold and cached startup.

## Browser engines and WASM boundaries
In PlayCanvas use initialize for local wiring, postInitialize for dependencies and update for variable presentation. Pair event on calls with off during disable or destroy. Keep large asset loads asynchronous, release owned asset references and validate scene changes under repeated enable cycles. Batch static render instances where material and culling behavior permit; use instancing for repeated dynamic geometry and profile on a real integrated GPU.

For Gelatin 3D or a custom WASM runtime, first inspect the actual runtime version and supported API; do not invent component names from another engine. Feature-detect WebGPU, select an implemented fallback or present an explicit compatibility message. WASM is not automatically faster: repeated tiny calls and copies across the JavaScript boundary can dominate. Batch transforms into typed arrays, document ownership of linear-memory views, and refresh views after memory growth. Bound allocations, avoid storing stale views and define disposal for GPU handles independently of garbage collection.

## Portable export evidence
Test browser focus loss, context loss, resize, high pixel density, touch input and audio unlock. Clamp device pixel ratio to the measured budget and reduce dynamic resolution with hysteresis. A desktop editor test does not establish mobile browser behavior. Produce a clean export with pinned dependencies, no development-only asset paths, no missing case-sensitive references and a deterministic configuration. Exercise the same input replay on every adapter and compare semantic outcomes within declared tolerances. Report unsupported features explicitly and keep gameplay requirements separate from optional rendering quality.
