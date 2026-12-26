---
name: threejs-playable-scene-qa
description: "Build and audit playable Three.js scenes for stable frame rates, strict GPU memory disposal, lighting balance, resize handling, and headless playability QA."
---

# Three.js Playable Scene QA

Use this procedure when building or reviewing interactive Three.js browser games and playable 3D scenes.

## 1. Renderer and Viewport Baseline
- Clamp pixel ratio with `Math.min(window.devicePixelRatio, 2)` so high-DPI laptops do not quadruple fragment shader cost.
- Enable ACES filmic tone mapping and correct sRGB output color space so PBR materials stay readable without clipped highlights.
- Handle viewport resize deterministically: update camera aspect ratio, call `camera.updateProjectionMatrix()`, and resize renderer and any post-processing targets together.
- Attach `webglcontextlost` and `webglcontextrestored` handlers so the scene pauses gracefully and recovers cleanly if the GPU resets.

## 2. Draw-Call and Asset Budgets
- Keep active draw calls under 100 for web scenes targeting integrated GPUs; batch static props with `InstancedMesh` or merged buffer geometries.
- Cap shadow-casting lights to one primary directional light with a tight orthographic shadow frustum snapped to texel increments to stop shadow swimming.
- Audit texture dimensions before loading: prefer power-of-two textures (512 to 2048 px) with mipmaps and avoid uncompressed 4K maps on minor props.

## 3. Strict Resource Disposal
- Track every dynamically created `BufferGeometry`, `Material`, `Texture`, and `WebGLRenderTarget` inside a scene resource registry.
- On scene teardown or level switch, traverse the scene graph, call `.dispose()` on geometries, materials, and texture maps, cancel `requestAnimationFrame`, and remove DOM event listeners.
- Inspect `renderer.info.memory` (`geometries` and `textures`) before and after five scene reloads; counts must return to baseline.

## 4. Camera, Collision, and Control Readability
- Verify the initial camera framing shows the focal subject, primary landmark, and clear floor reference on the very first rendered frame.
- Clamp camera pitch to prevent gimbal lock and add gentle collision pullback when walls obstruct the line of sight.
- Ensure keyboard and pointer controls release cleanly on window blur so movement keys never stick.

## 5. Playability QA Gate
- Confirm zero uncaught runtime exceptions, zero shader compilation warnings, and zero missing asset 404 responses during startup and core gameplay.
- Verify frame stability under continuous camera movement and particle bursts using `renderer.info.render.calls` and p95 frame-time measurements.
- Confirm the scene remains playable at narrow desktop widths (960 px) as well as standard 16:9 viewports.
