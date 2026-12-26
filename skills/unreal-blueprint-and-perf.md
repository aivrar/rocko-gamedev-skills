---
name: unreal-blueprint-and-perf
description: "Architect Unreal Engine gameplay across Blueprints and C++, enforce strict Actor Tick hygiene, manage soft asset references, and profile frame bottlenecks."
---

# Unreal Blueprint and Performance

Use this procedure when designing Blueprint systems, C++ gameplay classes, and performance optimization passes in Unreal Engine.

## 1. Draw a Clean Boundary Between Blueprints and C++
- Implement foundational data types, heavy math, spatial queries, replication-critical state, and tight per-frame loops in C++ base classes.
- Expose clean `BlueprintCallable`, `BlueprintImplementableEvent`, and `EditDefaultsOnly` hooks so Blueprint subclasses handle designer tuning, VFX triggers, audio cues, and UI presentation.
- Avoid deeply nested Blueprint macros or multi-hundred-node Event Graphs; collapse repeated orchestration into pure Blueprint Function Libraries or C++ helpers.

## 2. Enforce Actor Tick Hygiene
- Disable `bCanEverTick` by default on every new Actor and Component; enable Tick only when continuous per-frame interpolation is genuinely required.
- Replace polling in Tick with Event Dispatchers, Timers, Timelines, Overlap delegates, and Gameplay Ability events.
- When an Actor must tick, configure a coarser `TickInterval` (such as 0.1 s for distant AI or environmental props) and disable Tick while idle or out of relevance range.

## 3. Eliminate Hard-Reference Memory Bloat
- Never cast to heavy Blueprint classes (`Cast To BP_HeroCharacter`) inside frequently spawned actors or UI widgets, because hard Blueprint casts pull entire texture and mesh dependency trees into memory.
- Communicate through Blueprint Interfaces, Gameplay Tags, or lightweight C++ base classes.
- Store optional cosmetic assets, level icons, and large audio banks as `TSoftObjectPtr` or `TSoftClassPtr` and load them asynchronously on demand.

## 4. Profile Before Optimizing
- Capture `stat unit` first to classify the bottleneck: `Game` thread (CPU gameplay and physics), `Draw` thread (scene traversal and draw calls), or `GPU` (shaders, shadows, overdraw, post-processing).
- Drill down with `stat game`, `stat scenerendering`, `stat gpu`, and Unreal Insights traces rather than guessing at hotspots.
- Audit dynamic shadow casters, translucent overdraw, Niagara particle over-spawning, and missing mesh LODs in every playable level.

## 5. Pre-Submission Verification
- Confirm zero Blueprint compile warnings, zero Accessed None runtime log errors, and zero circular asset references in Reference Viewer.
- Verify target frame time in a packaged Development or Shipping build, not solely inside Play In Editor.
