---
name: threejs-webgl-webgpu-speed-and-budgets
description: "Enforce strict draw-call, triangle, fill-rate, shadow, and memory budgets using InstancedMesh, BatchedMesh, LOD hysteresis, DPR clamping, and WebGPU compute."
---

# Three.js WebGL and WebGPU speed and budgets

## Set a budget on the lowest supported device

Capture a repeatable camera route on a named integrated GPU at 1280 × 720 CSS pixels, DPR 1, and a 60 Hz display. Include the densest vista, a particle burst, a moving shadow caster, and an asset upload. Record the browser, renderer backend, antialiasing, resolution, and quality tier next to the trace. Warm shader variants and asset caches for the steady-state run. Capture cold startup separately.

| Metric | Example integrated GPU gate at 60 Hz |
| --- | --- |
| Visible frame interval | p95 at or below 18 ms, p99 at or below 25 ms over 60 seconds |
| Main-thread game and submission time | p95 at or below 6 ms |
| GPU frame time | p95 at or below 12 ms, with at most 3 ms for shadows and reflections combined |
| Draw calls and submitted triangles | Under 100 draws and at most 250,000 triangles per frame, summed across passes |
| Render resolution | At most 921,600 pixels per full-resolution surface on the baseline tier |
| Estimated resident GPU resources | At most 128 MiB, including mip chains, geometry, shadow maps, and transient targets at peak overlap |

Use these as initial gates and recalibrate against the shipping device matrix. CPU and GPU work can overlap. Check frame pacing directly and record the worst route segment for each breach. On WebGL, disable `renderer.info.autoReset` around a multi-render frame and call `renderer.info.reset()` once at its start so shadow, reflection, world, and post passes can be counted together. Check which passes and counters the pinned renderer exposes and verify totals with a GPU capture. For memory, add actual buffer byte lengths and texture block sizes across mips, faces, and layers. Count every simultaneously live color and depth attachment, including MSAA storage and resolve targets. `renderer.info.memory` reports object counts, so maintain a separate byte ledger.

## Spend fewer draws and vertices

- Use `InstancedMesh` for repeated identical geometry and materials. Allocate capacity at load, set the active count, write matrices into existing slots, and flag instance attributes for upload once per batch. Refresh aggregate bounds when transforms change. Split a forest by spatial cell so one visible tree cannot keep the entire batch in view. Apply the same rule to shadow visibility.
- Use `BatchedMesh` for differing geometries that share a material and compatible vertex layouts. Reserve vertex and index capacity up front. Enable per-instance frustum culling where supported and measure whether its CPU cost pays off. Verify batching on each backend because draw submission paths vary with multi-draw support. For static scenery, bake transforms and merge compatible opaque geometry by cell and material. Material groups still cost separate draws.
- Frustum-cull cells using conservative bounds that include wind and animation. Let opaque depth reject expensive fragments where possible. Use portal or room visibility for enclosed levels. For wide outdoor maps with dense occluders, consider conservative hierarchical depth occlusion. Keep newly visible, moving, or uncertain bounds visible and clear temporal occlusion history on camera cuts. Avoid synchronous readback of per-object occlusion results.
- Pick LOD from projected bounds in pixels. For example, switch to medium below 80 px and switch back above 96 px. For a dynamic resolution tier, measure projected bounds against CSS pixels or another stable reference so resolution changes do not toggle LOD. Use a cheap shadow mesh for distant casters and compare its silhouette against the visible tier. Check the worst-case draw and fill cost of any crossfade that renders both levels.

## Control pixel cost and secondary passes

Set effective DPR to `Math.min(devicePixelRatio, tierDpr, 2) * renderScale`. Resize dependent targets and update pixel-size shader uniforms from the drawing buffer. A scale of 0.75 shades about 56 percent of the full-resolution pixels per pass. If GPU time exceeds the target for several measurement windows, reduce scale by 0.05 down to a measured floor. Raise scale only after a longer period below a lower threshold, and rate-limit changes to avoid allocating targets repeatedly. Keep the HUD at its own display resolution.

Render opaque geometry with depth writes before translucent effects. Trim particle quads to their visible silhouettes, cap overlapping emitters, and consider alpha-tested foliage or half-resolution smoke with depth-aware upsampling. Run an overdraw view during the largest burst. Compare a DPR 1 trace with the target DPR to isolate fragment and bandwidth cost. Compare with shadows, reflections, and post passes disabled individually to identify the pass worth changing.

Start with one shadowed directional light and a tightly fitted map. For WebGL, turn off automatic shadow updates only when the application can mark shadows dirty on caster, light, and relevant view changes. Refresh camera-dependent maps when their view changes meaningfully. Budget reflections and shadows together, and match their update cadence when both depict the same moving subject. For example, update both at 30 Hz on a 60 Hz tier if motion stays coherent, and stagger independent probes across frames. Use a fixed filtered environment for distant reflections where dynamic updates add little.

## Use compute where data can stay on the GPU

In WebGPU, keep particle state in storage buffers and update it with a compute dispatch before drawing. For culling, write visible instance indices into a compacted buffer and update an indirect draw count where the pinned renderer supports indirect draws. Reset counters each dispatch and bounds-check threads past the live count. Use the same visible list for a pass only when its field of view matches. Configure a bounded CPU fallback for WebGL and lower-end hardware. Compare the total compute plus draw time with the baseline at peak load, including any extra dispatches and buffers. A path that reads results back every frame can erase the savings.
