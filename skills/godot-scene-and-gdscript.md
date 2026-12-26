---
name: godot-scene-and-gdscript
description: "Structure Godot Engine projects with composable scene trees, signal-up communication, strictly typed GDScript, and deterministic export checks."
---

# Godot Scene and GDScript

Use this procedure when building or refactoring 2D or 3D games in Godot Engine with GDScript.

## 1. Composition-First Scene Trees
- Break complex actors into focused reusable child scenes (health component, hitbox component, movement controller, audio bank) rather than monolithic inheritance chains.
- Follow the signal-up, call-down rule: child scenes emit typed signals upward to notify parents, and parents invoke methods downward on direct children.
- Avoid fragile deep node path lookups (`get_node` chains across unrelated branches); inject dependencies via exported node references or scene-unique names.

## 2. Strict Static Typing in GDScript
- Annotate all variables, function parameters, return types, and typed arrays (`var speed: float = 240.0`, `var items: Array[String] = []`).
- Prefer `class_name` on reusable data `Resource` scripts (weapon stats, enemy configs, loot tables) so designers can edit `.tres` assets safely in the Inspector.
- Separate pure state-transition logic into standalone helper scripts that can be unit tested headlessly without instantiating full visual scenes.

## 3. Physics and Frame Loop Discipline
- Keep `CharacterBody2D` and `CharacterBody3D` motion, raycasts, and `move_and_slide()` strictly inside `_physics_process(delta)`.
- Reserve `_process(delta)` for camera smoothing, shader uniforms, animation blending, and HUD updates.
- Name every physics collision layer in Project Settings and document the layer-and-mask matrix (for example: World, Player, Enemy, Hurtbox, Hitbox, Interactable) so triggers never collide accidentally.

## 4. Resource and Memory Hygiene
- Use `preload()` for small frequently spawned scenes (projectiles, hit effects) and background `ResourceLoader` threading for large levels to avoid frame hitches.
- Call `queue_free()` rather than immediate `free()` during physics callbacks, and verify freed references with `is_instance_valid()` before calling methods.

## 5. Export and Verification Checklist
- Confirm every resource path matches exact on-disk casing so exports succeed on case-sensitive Linux and mobile filesystems.
- Run headless smoke verification of startup, main scene load, input actions, and clean quit with zero script errors or orphan node warnings.
- Test the exported build outside the Godot editor to verify all `.tscn`, `.tres`, shader, and audio dependencies are packaged cleanly.
