# Rocko GameDev Skills

> Official MIT Skill Pack (`v2.0.0`) for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (`topic:agent-rocko-skill`).

Production-grade game development craft library (**24 deep skills · 40 curated lessons · ~120 KB**) covering photorealistic Three.js and WebGPU rendering, every major visual art style, strict GPU and CPU speed budgets, asset compression and streaming, multi-engine architecture, gameplay kinesthetics, procedural worlds, adaptive audio, and multiplayer netcode.

- **Wiki & Reference:** [GitHub Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki)
- **Releases & Checksums:** [Latest Release (`v2.0.0`)](https://github.com/aivrar/rocko-gamedev-skills/releases/latest)
- **Companion Rocko Apps:** [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio)
- **Catalog:** [All 6 Official Skill Packs](https://github.com/topics/agent-rocko-skill) · [Agent Rocko Ecosystem](https://agentrocko.com/projects/)

> **Non-destructive upgrade (`v1.0.0` → `v2.0.0`):** Preserves all 6 original skill names and all 10 original lesson IDs while upgrading depth across every track and adding 18 new production skills and 30 new lessons. Deep `>4 KB` skill procedures require Agent Rocko with the 32 KB skill procedure cap (`1c6ff28b+`).

## Included Skills (24 Deep Skills · 40 Curated Lessons)

### Track 1 — Photorealistic Three.js & WebGPU Rendering (6 Skills)

| Skill | Purpose | File |
| --- | --- | --- |
| `threejs-photoreal-lighting-and-gi` | Author physically coherent Three.js lighting, HDRI fill, single-sun ratios, baked irradiance probe grids, practical fixtures, and real-time reflections. | [`skills/threejs-photoreal-lighting-and-gi.md`](skills/threejs-photoreal-lighting-and-gi.md) |
| `threejs-shadows-gtao-and-grounding` | Build stable cascaded shadow maps, texel-snapped frustums, tight bias tuning, and half-resolution GTAO contact grounding without halos or horizon artifacts. | [`skills/threejs-shadows-gtao-and-grounding.md`](skills/threejs-shadows-gtao-and-grounding.md) |
| `threejs-atmosphere-exposure-and-bloom` | Implement Rayleigh and Mie sky scattering, aerial perspective, AgX and ACES tone mapping, eye adaptation, 3D LUT color grading, and physically grounded HDR bloom. | [`skills/threejs-atmosphere-exposure-and-bloom.md`](skills/threejs-atmosphere-exposure-and-bloom.md) |
| `threejs-custom-shaders-and-tsl` | Author custom GLSL extensions via onBeforeCompile and modern WebGPU TSL NodeMaterial shaders with triplanar mapping, derivative normals, and NaN-safe math. | [`skills/threejs-custom-shaders-and-tsl.md`](skills/threejs-custom-shaders-and-tsl.md) |
| `threejs-photoreal-materials-and-water` | Craft authored PBR materials with specular antialiasing, weather wetness, snow, glass dispersion, and photoreal water optics with FFT waves, Fresnel, absorption, and caustics. | [`skills/threejs-photoreal-materials-and-water.md`](skills/threejs-photoreal-materials-and-water.md) |
| `threejs-procedural-worlds-and-vfx` | Construct authored procedural hero geometry, modular architecture, continuous terrain, GPU-instanced wind vegetation, and 5-beat HDR combat VFX without primitive soup. | [`skills/threejs-procedural-worlds-and-vfx.md`](skills/threejs-procedural-worlds-and-vfx.md) |

### Track 2 — Every Visual Style, Cameras & Visual QA (5 Skills)

| Skill | Purpose | File |
| --- | --- | --- |
| `stylized-cel-anime-and-toon-shading` | Build crisp anime and cel-shaded looks with quantized lighting bands, SDF face shadow maps, distance-compensated ink outlines, rim lights, and color-shifted shadows. | [`skills/stylized-cel-anime-and-toon-shading.md`](skills/stylized-cel-anime-and-toon-shading.md) |
| `painterly-watercolor-ink-and-comic-styles` | Create painterly oil, watercolor, ink-wash, comic halftone, and cross-hatching rendering styles that stay temporally stable during camera motion. | [`skills/painterly-watercolor-ink-and-comic-styles.md`](skills/painterly-watercolor-ink-and-comic-styles.md) |
| `retro-ps1-n64-pixel-and-voxel-aesthetics` | Deliver authentic PS1 vertex-snapped, N64 three-point filtered, ordered-dithered, pixel-art 3D-to-2D, and greedy-meshed voxel aesthetics with comfort controls. | [`skills/retro-ps1-n64-pixel-and-voxel-aesthetics.md`](skills/retro-ps1-n64-pixel-and-voxel-aesthetics.md) |
| `low-poly-isometric-clay-and-minimal-craft` | Craft sculpted low-poly silhouettes, isometric orthographic scenes, tactile stop-motion clay shaders, and high-contrast neon or noir lighting hierarchies. | [`skills/low-poly-isometric-clay-and-minimal-craft.md`](skills/low-poly-isometric-clay-and-minimal-craft.md) |
| `art-direction-cameras-and-visual-qa` | Direct value grouping, target readability, dual-pass FPS viewmodels, spring-arm cameras, temporal stability, and quantitative visual regression gates. | [`skills/art-direction-cameras-and-visual-qa.md`](skills/art-direction-cameras-and-visual-qa.md) |

### Track 3 — Speed, Compression, Profiling & Core QA (5 Skills)

| Skill | Purpose | File |
| --- | --- | --- |
| `threejs-webgl-webgpu-speed-and-budgets` | Enforce strict draw-call, triangle, fill-rate, shadow, and memory budgets using InstancedMesh, BatchedMesh, LOD hysteresis, DPR clamping, and WebGPU compute. | [`skills/threejs-webgl-webgpu-speed-and-budgets.md`](skills/threejs-webgl-webgpu-speed-and-budgets.md) |
| `3d-asset-compression-and-streaming` | Compress glTF and GLB pipelines with KTX2 BasisU GPU textures, Meshopt and Draco geometry compression, power-of-two mipmaps, LOD chains, and progressive streaming. | [`skills/3d-asset-compression-and-streaming.md`](skills/3d-asset-compression-and-streaming.md) |
| `cpu-zero-alloc-physics-and-profiling` | Eliminate GC stalls with typed-array pools, spatial partitioning, fixed-step physics tuning, Web Worker offloading, and systematic frame-time and GPU profiling. | [`skills/cpu-zero-alloc-physics-and-profiling.md`](skills/cpu-zero-alloc-physics-and-profiling.md) |
| `game-loop-architecture` | Design deterministic fixed-timestep game loops, explicit game state machines, input decoupling, zero-allocation update pipelines, and multi-FPS verification. | [`skills/game-loop-architecture.md`](skills/game-loop-architecture.md) |
| `threejs-playable-scene-qa` | Build and audit playable Three.js scenes for stable frame rates, strict GPU memory disposal, lighting balance, resize resilience, and headless playability QA. | [`skills/threejs-playable-scene-qa.md`](skills/threejs-playable-scene-qa.md) |

### Track 4 — All Engines, Gameplay Feel, Procedural Systems, Audio & Netcode (8 Skills)

| Skill | Purpose | File |
| --- | --- | --- |
| `phaser-2d-game-feel` | Craft responsive Phaser 2D gameplay with clean scene lifecycle management, input buffering, coyote time, fair hitboxes, hit-stop, pooling, and pixel crispness. | [`skills/phaser-2d-game-feel.md`](skills/phaser-2d-game-feel.md) |
| `godot-scene-and-gdscript` | Structure Godot Engine projects with composable scene trees, signal-up communication, strictly typed GDScript, physics layer discipline, and deterministic exports. | [`skills/godot-scene-and-gdscript.md`](skills/godot-scene-and-gdscript.md) |
| `unreal-blueprint-and-perf` | Architect Unreal Engine gameplay across Blueprints and C++, enforce strict Actor Tick hygiene, manage soft asset references, and profile frame bottlenecks. | [`skills/unreal-blueprint-and-perf.md`](skills/unreal-blueprint-and-perf.md) |
| `unity-playcanvas-and-multi-engine-craft` | Apply production architecture patterns across Unity C#, PlayCanvas, Gelatin 3D, and custom engines including data assets, batching, async loading, and clean exports. | [`skills/unity-playcanvas-and-multi-engine-craft.md`](skills/unity-playcanvas-and-multi-engine-craft.md) |
| `gameplay-feel-combat-and-kinesthetics` | Tune responsive movement, combat hitstop, trauma shake, FOV punch, telegraphed enemy AI, encounter pacing, and readable feedback loops across genres. | [`skills/gameplay-feel-combat-and-kinesthetics.md`](skills/gameplay-feel-combat-and-kinesthetics.md) |
| `procedural-levels-saves-and-systems` | Build deterministic seeded procedural worlds with reachability guarantees, data-driven loot and economy tables, and versioned checksummed save schemas. | [`skills/procedural-levels-saves-and-systems.md`](skills/procedural-levels-saves-and-systems.md) |
| `game-audio-and-multiplayer-netcode` | Combine adaptive layered music, procedural SFX, loudness mastering, and deterministic client prediction, server reconciliation, and rollback netcode. | [`skills/game-audio-and-multiplayer-netcode.md`](skills/game-audio-and-multiplayer-netcode.md) |
| `gamedev-studio-coordination` | Coordinate design, engineering, art, audio, and QA around vertical slices, explicit asset contracts, structured playtests, and deterministic ship gates. | [`skills/gamedev-studio-coordination.md`](skills/gamedev-studio-coordination.md) |

## Install in Agent Rocko

1. Open **Work → Role Packs** inside [Agent Rocko](https://github.com/aivrar/AgentRocko).
2. Search `topic:agent-rocko-skill` or paste `https://github.com/aivrar/rocko-gamedev-skills` into **Import from GitHub**.
3. Review the preflight diff and secret scan, then approve installation (or **Merge Update** when upgrading from `v1.0.0`).
4. Skills stage inert into the target role's **Value Check Skill Inbox** and lessons merge non-destructively.

Offline install: download `rocko-gamedev-skills-v2.0.0.rocko-role.zip` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) and import the verified ZIP.

## License

MIT — see [`LICENSE`](LICENSE).
