---
name: unreal-blueprint-and-perf
description: "Architect Unreal Engine gameplay across Blueprints and C++, enforce strict Actor Tick hygiene, manage soft asset references, and profile frame bottlenecks."
---

# Unreal Blueprint and Performance

## Choose an architectural boundary
Put stable data structures, replication rules, expensive loops and core simulation in C++ classes. Expose narrow BlueprintCallable methods and BlueprintImplementableEvent presentation hooks so designers can tune feedback without changing authority. Use EditDefaultsOnly for configuration and distinguish instance state from class defaults. An interaction interface should accept a small context and return a result; avoid long cast chains across unrelated actor subclasses. Use gameplay tags for capability queries and Data Assets for authored definitions, with validation for missing assets and invalid numeric ranges.

Keep Blueprint graphs readable through named functions with explicit inputs. Pure Blueprint functions may be evaluated more often than their visual placement suggests; cache costly results once per update. Do not use a giant macro to hide expensive iteration. Critical combat outcomes run on the authoritative server; cosmetic events respond to confirmed state. Test a listen server and dedicated server because local ownership can hide missing replication or initialization order.

## Make Tick an earned cost
Default PrimaryActorTick.bCanEverTick to false when continuous updates are unnecessary. Use overlap delegates, event dispatchers, timers and state transitions for activation. An actor that interpolates only while moving should enable Tick at transition start and disable it on completion. For distant AI use a coarser cadence such as 0.1 seconds with staggered offsets, then measure whether response time remains fair. Do not put frame-critical input or collision resolution on that coarse timer. Assign Tick groups deliberately when a camera must follow post-physics movement; prerequisites make ordering explicit rather than accidental.

A timer still costs work and can accumulate bursts. Clear timer handles and delegates during EndPlay, and guard asynchronous callbacks with weak ownership. Confirm that pausing, streaming out and destroying an actor cannot call into stale state. Pool only where profiling justifies it: pooled actors must reset damage, teams, replication state, delegates and effects before reuse.

## Audit dependency and loading graphs
Hard references to heavyweight Blueprint classes can drag their dependency trees into memory; a cast to a lightweight native base does not inherently do so. Use Reference Viewer and Size Map to observe actual edges. Replace optional cosmetic references with TSoftObjectPtr or TSoftClassPtr and request asynchronous loads through the Asset Manager or Streamable Manager. Keep the load handle alive until completion and release it when ownership ends. A soft reference alone does not guarantee the asset is cooked: configure primary asset rules or explicit cook inclusion and verify the packaged build.

Display a placeholder while loading and reject late completions from a previous level generation. Avoid synchronous load calls in Tick or interaction hot paths. Separate a small menu asset from the full playable character definition so opening inventory does not load an entire level. Watch resident memory before and after repeated menu and level transitions, accounting for intentional caches.

## Profile a packaged target
Begin with stat unit: distinguish Game, Draw and GPU time; total frame time follows the bottleneck rather than their simple sum because threads overlap. Capture Unreal Insights with a fixed encounter and target hardware. Use stat game for gameplay, stat scenerendering for submission and stat gpu or GPU profiling for passes. CPU waits can look like work; inspect thread timelines before moving code. Reduce resolution as a diagnostic: a large gain suggests pixel cost, while no gain points toward CPU or fixed GPU costs.

Audit translucent overdraw, dynamic shadow casters, Niagara bounds and spawn rates, mesh LOD transitions and streaming hitches. Pin scalability and resolution when comparing captures. Test expensive effects together, not only isolated assets. Record p50, p95 and p99 frame durations and the worst hitch during a cold traversal, then repeat warm to separate loading from steady-state cost.

## Ship gate
Require clean Blueprint compilation, no Accessed None messages, valid asset references and no unexpected hard-reference growth. Run a packaged Development build for diagnostics and a Shipping build for final behavior. Verify a clean first launch, offline operation where supported, pause, save, travel and reconnect. Include engine version, map, hardware, quality settings and trace identifier with each performance finding. An editor-only improvement does not establish a shipping improvement; preserve before and after captures with identical workloads.
