---
name: godot-scene-and-gdscript
description: "Structure Godot Engine projects with composable scene trees, signal-up communication, strictly typed GDScript, physics layer discipline, and deterministic exports."
---

# Godot Scene and GDScript

## Compose an actor with explicit ownership
Use a CharacterBody root with focused movement, health, interaction and visual children. A reusable health component emits died and health_changed; its parent decides whether to despawn, respawn or award score. Children signal upward and parents call downward, avoiding global singleton discovery for every dependency. Inject dependencies with typed exported references or scene-unique names. Document which node owns timers, pooled children and loaded resources. Avoid deep paths across unrelated branches because an artist reorganizing a scene should not break combat.

## Typed state and mutable resources
Pin Godot and export-template versions. Annotate variables, parameters, return values and arrays, for example var targets: Array[Node2D] = []. Use class_name Resource types for weapon tuning and validate ranges on load. Resources are shared by reference: changing a loaded weapon Resource can modify every actor that uses it. Store runtime ammunition and cooldown on the actor, or duplicate the resource deliberately when per-instance mutation is required. Mark a dependency as optional and guard it explicitly instead of hiding failures behind get_node_or_null everywhere.

A health component can declare signal depleted and expose func apply_damage(amount: int) -> void. Clamp the new health to zero, emit changed only on a real change, and emit depleted only on the first transition to zero. This makes repeated overlap callbacks idempotent. Connect the parent once during setup, and disconnect external event-bus connections when leaving the tree. Tests should apply damage twice after death and confirm one death event, then respawn and confirm one new event.

## Separate simulation from presentation
Read action intent into a small input state. Perform velocity integration, CharacterBody movement and collision-dependent decisions in _physics_process(delta: float) -> void. Godot 4 move_and_slide uses the body's velocity and internal step; do not multiply velocity by delta before passing through that motion path. Accelerations do use delta. Reserve _process for presentation smoothing, HUD and visual-only effects. Choose an interpolation policy and test at several render rates. Fixed physics alone does not guarantee deterministic floating-point replays across platforms; record authoritative states or use a deterministic simulation layer when that guarantee matters.

Name collision layers such as World, PlayerBody, EnemyBody, Hurtbox, Attack and Interactable. A layer says what an object is; a mask says what it queries. Write expected interaction pairs in a matrix and verify both Area monitoring and monitorable flags. Keep decorative meshes out of physics. Queue tree mutations and queue_free during physics signals rather than immediately removing a body during a solver callback. After deferred operations, verify is_instance_valid before dereferencing retained nodes.

## Loading and export boundaries
Preload small frequently spawned scenes. For large levels request threaded ResourceLoader loading, poll status without blocking each frame, and only attach the completed scene on the main thread. Keep a cancellation generation so a completed old request cannot overwrite a newer transition. Object creation and scene-tree mutation are not automatically thread safe. Free temporary instances on failed transitions and release loading UI state on success, error and cancellation.

Use a named RNG stream per system with persisted seed and state; never let a cosmetic particle draw change the next loot roll. Test resource names on a case-sensitive filesystem. Export presets, import settings and input maps belong in version control; credentials and signing secrets do not. Run a clean import with pinned tools, then a headless startup smoke and a real exported build outside the editor. Headless success cannot validate GPU shaders, controller layouts or audio routing.

## Acceptance and diagnosis
Exercise main scene load, pause, death, restart and quit without parser errors or orphan warnings. Stress spawn and despawn for ten waves while watching node and resource counts. Check an intentionally missing optional resource and a failed threaded load to verify visible recovery. Validate the layer matrix using an isolated collision scene. Profile physics separately from rendering before replacing scripts with native code. Capture engine version, export target, test seed and actual errors so another developer can reproduce the result rather than relying on an editor-only claim.
