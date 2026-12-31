# Rocko GameDev Skills

![Rocko GameDev Skills](https://agentrocko.com/assets/skills/rocko-gamedev-skills-hero.png)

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

---

## Part of the Agent Rocko Ecosystem

This skill pack is built for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) — an open-source, MIT-licensed local-first multi-agent AI desktop workspace for Windows and Linux. Install any official app directly from **Apps → Discover** (`topic:agent-rocko-app`) or any official skill pack from **Work → Role Packs** (`topic:agent-rocko-skill`).

### Official MIT Rocko Apps (12 Apps)

| Project | Version | What It Does | Links |
| --- | --- | --- | --- |
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | **Core Hub** | Local-first multi-agent AI desktop workspace (Windows & Linux), Canvas apps, Role/Skill Packs & GPU creative studios | [Website](https://agentrocko.com/) · [Wiki](https://github.com/aivrar/AgentRocko/wiki) · [Windows `.exe`](https://github.com/aivrar/AgentRocko/releases/latest) |
| [**Rocko App Manager**](https://github.com/aivrar/rocko-app-manager) | `v1.2.2` | Starter hub & visual App Builder — pin apps, wrap GitHub repos, design `rocko-app.json` blueprints | [Wiki](https://github.com/aivrar/rocko-app-manager/wiki) · [Releases](https://github.com/aivrar/rocko-app-manager/releases) |
| [**Rocko DAW**](https://github.com/aivrar/rocko-daw) | `v0.4.1` | AI-native multi-track DAW — tactile piano roll, live stereo oscilloscope & FFT, per-track FX rack, FluidSynth WAV synthesis, Overtone 48 kHz mastering & ACE-Step 1.5 | [Wiki](https://github.com/aivrar/rocko-daw/wiki) · [Releases](https://github.com/aivrar/rocko-daw/releases) |
| [**Rocko 3D Studio**](https://github.com/aivrar/rocko-3d-studio) | `v0.4.2` | 3D Asset Factory — WebGL2 Cook-Torrance PBR viewport, shared `ashen_core` rendering, opt-in installers (`TRELLIS.2`, `TripoSR`, `UniRig`, `Hunyuan3D-2`, `HY-Motion-1.0`, `nerfstudio`) & procedural meshes | [Wiki](https://github.com/aivrar/rocko-3d-studio/wiki) · [Releases](https://github.com/aivrar/rocko-3d-studio/releases) |
| [**Rocko Game Studio**](https://github.com/aivrar/rocko-game-studio) | `v0.3.3` | Co-driven 2D & 3D playable game workbench — JS engine packs (Three.js/PlayCanvas/Phaser/Rapier/Gelatin/Rigby2D), Godot 4, shared Raea MP4 render & portable HTML5 export | [Wiki](https://github.com/aivrar/rocko-game-studio/wiki) · [Releases](https://github.com/aivrar/rocko-game-studio/releases) |
| [**Rocko CAD Studio**](https://github.com/aivrar/rocko-cad-studio) | `v0.3.1` | Code-first parametric mechanical CAD & 3D printing workbench in millimeters — CNC 3D viewport, printability checks, CadQuery/OpenSCAD/FreeCAD installers & binary STL/OBJ export | [Wiki](https://github.com/aivrar/rocko-cad-studio/wiki) · [Releases](https://github.com/aivrar/rocko-cad-studio/releases) |
| [**Rocko Motion Studio**](https://github.com/aivrar/rocko-motion-studio) | `v0.3.3` | Code-first 60 FPS motion graphics, explainers & launch video workbench — shared `raea` & `ashen_core`, `openmontage`, `bloodshot`, beat-synced timeline, Brand Kits & VME handoff | [Wiki](https://github.com/aivrar/rocko-motion-studio/wiki) · [Releases](https://github.com/aivrar/rocko-motion-studio/releases) |
| [**Rocko Code IDE**](https://github.com/aivrar/rocko-code-ide) | `v0.1.2` | VS Code-inspired co-driven codebase workbench — live diffs, SHA-256 locking, local Git, diagnostics, bounded runner & Stage 2 OpenVSCode status | [Wiki](https://github.com/aivrar/rocko-code-ide/wiki) · [Releases](https://github.com/aivrar/rocko-code-ide/releases) |
| [**Rocko LoRA Studio**](https://github.com/aivrar/rocko-lora-studio) | `v0.2.1` | FLUX.2, Wan 2.2, Qwen-Image, LTX-Video, HunyuanVideo, Z-Image Turbo, Flux, Wan 2.1 & SDXL LoRA training studio wrapping `ostris/ai-toolkit` | [Wiki](https://github.com/aivrar/rocko-lora-studio/wiki) · [Releases](https://github.com/aivrar/rocko-lora-studio/releases) |
| [**Rocko Model Arena**](https://github.com/aivrar/rocko-model-arena) | `v0.1.0` | Zero-dependency blind side-by-side AI evaluation lab — shuffled cards, unique-word diff highlights, local Elo leaderboard (base 1500, K=32) & Markdown/JSON scorecards | [Wiki](https://github.com/aivrar/rocko-model-arena/wiki) · [Releases](https://github.com/aivrar/rocko-model-arena/releases) |
| [**Rocko Talking Studio**](https://github.com/aivrar/rocko-talking-studio) | `v0.3.1` | Audio-driven lip-sync & portrait expression studio — 1-click isolated `MuseTalk` & `LivePortrait` runtime installers, TTS integration & VME handoff | [Wiki](https://github.com/aivrar/rocko-talking-studio/wiki) · [Releases](https://github.com/aivrar/rocko-talking-studio/releases) |
| [**Rocko Torrent**](https://github.com/aivrar/rocko-torrent) | `v0.1.4` | BitTorrent & open-weight AI model downloader — PirateFace, NostrFace, AcademicTorrents, Internet Archive, Torznab, magnets, optional seeding & static GGUF safety scanning | [Wiki](https://github.com/aivrar/rocko-torrent/wiki) · [Releases](https://github.com/aivrar/rocko-torrent/releases) |
| [**Rocko Train Studio**](https://github.com/aivrar/rocko-train-studio) | `v0.2.3` | Full-spectrum local model & adapter trainer (LLM QLoRA, VLM, `FLUX.2`, `Wan 2.2`, `LTX-Video`, `Kokoro-82M`, `ACE-Step 1.5`, `Whisper`, embeddings & `AnyFlow`) + static GGUF safety checks | [Wiki](https://github.com/aivrar/rocko-train-studio/wiki) · [Releases](https://github.com/aivrar/rocko-train-studio/releases) |

### Official Curated MIT Skill Packs (6 Packs · `v2.0.0` · `74` Deep Skills, `140` Lessons · [`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill))

Install directly inside Agent Rocko via **Work → Role Packs → Discover & Import → Search GitHub (Skill Packs)**:

| Skill Pack | Version | Included Craft | Links |
| --- | --- | --- | --- |
| **Rocko GameDev Skills** *(this pack)* | `v2.0.0` | 24 deep skills, 40 lessons — photoreal Three.js/WebGPU, every visual style, GPU/CPU speed & compression, all engines, combat feel, procedural worlds, adaptive audio & rollback netcode | [Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) |
| [**Rocko 3D Blender Skills**](https://github.com/aivrar/rocko-3d-blender-skills) | `v2.0.0` | 12 deep skills, 24 lessons — metric GLB, UV/PBR cage baking, rigging/blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation & Blender MCP/Ashen handoff | [Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) |
| [**Rocko Motion Video Skills**](https://github.com/aivrar/rocko-motion-video-skills) | `v2.0.0` | 10 deep skills, 20 lessons — damped beat-reactor envelopes, spring/easing choreography, 3D/Ashen shots, VME/FFmpeg bt709 rendering, -14 LUFS audio ducking & shortform cuts | [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki) · [Release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest) |
| [**Rocko UI Craft Skills**](https://github.com/aivrar/rocko-ui-craft-skills) | `v2.0.0` | 10 deep skills, 20 lessons — OKLCH/WCAG/APCA color systems, fluid typography, concentric surfaces/shadows/icons, purposeful motion, UX copy/tokens & zero-jank Canvas UI | [Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Release](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) |
| [**Rocko Gemini Dev Skills**](https://github.com/aivrar/rocko-gemini-dev-skills) | `v2.0.0` | 10 deep skills, 20 lessons — context caching, multimodal verification, structured tool loops, thinking budgets, streaming retries, eval harnesses & Search/Code grounding | [Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) |
| [**Rocko Game Modding Skills**](https://github.com/aivrar/rocko-game-modding-skills) | `v2.0.0` | 8 deep skills, 16 lessons — sandbox isolation, Unreal/Unity/Godot/Bethesda loaders, DDS/BC7 normals, skeleton retargeting, audio banks, digest rollback & VME showcases | [Wiki](https://github.com/aivrar/rocko-game-modding-skills/wiki) · [Release](https://github.com/aivrar/rocko-game-modding-skills/releases/latest) |

> **Explore more:** [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [All Projects](https://agentrocko.com/projects/) · [Rocko Apps Guide](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [Role & Skill Packs Guide](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs)

## License

MIT — see [LICENSE](LICENSE).
