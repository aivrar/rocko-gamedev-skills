---
name: 3d-asset-compression-and-streaming
description: "Compress glTF and GLB pipelines with KTX2 BasisU GPU textures, Meshopt and Draco geometry compression, power-of-two mipmaps, LOD chains, and progressive streaming."
---

# 3D asset compression and streaming

## Price the first playable cell and its peak overlap

Set budgets against a device, network, and route. For example, allow 2 MiB of transfer for the first playable cell, 32 MiB of resident textures in that cell, and 4 ms of main-thread instantiation and upload work per frame. At 10 megabits per second, 2 MiB takes about 1.7 seconds to transfer before latency, decoder startup, and GPU upload. Measure all four stages from a cold cache. Record encoded bytes, decoded geometry bytes, selected GPU texture format, and the peak with the next cell and both LODs resident. Budget against that overlap. A 2048 × 2048 RGBA8 image takes 16 MiB at the base level and about 21.3 MiB with a full mip chain. An 8-bit-per-texel GPU block format takes about 5.3 MiB with the same mips, before alignment. Use actual rounded-up block counts for tiny mips and inspect an uncompressed fallback separately.

## Encode textures by sampling role

Keep editable lossless sources. Use KTX2 with Basis Universal for delivery and export the full mip chain offline. Start with ETC1S for opaque base color and emissive maps, and UASTC for tangent-space normals, alpha cutouts, and packed occlusion, roughness, and metallic maps with visible channel artifacts. Compare each choice under grazing light and at distance. Inspect block edges in gradients, specular wobble caused by normal error, and foliage coverage from mip to mip. Generate base-color mips in linear light, average normal vectors and renormalize with a normal-aware baker, and preserve alpha coverage at the game's cutoff in authored cutout mips. Sample base color and emissive as sRGB and data maps as linear. Reduce dimensions before increasing compression on a minor prop. Pack channels only when the textures share UVs, resolution, and mip policy.

Prefer power-of-two dimensions such as 512, 1024, and 2048 for predictable mip chains and portable sampling. Rectangular power-of-two maps work for long strips. Preserve aspect ratio with a rebake or UV adjustment, and dilate around UV islands before mip generation. Modern WebGL 2 allows non-power-of-two mipmapped textures. If supporting WebGL 1 elsewhere in the toolchain, non-power-of-two textures require clamp-to-edge and a non-mip min filter. Verify padding in the actual minified atlas.

In Three.js, initialize a shared `KTX2Loader`, set its transcoder location, detect device support with the initialized renderer using the API of the pinned release, and register it on `GLTFLoader` before loading. Bound the number of transcoder workers on low-core devices. Inspect the selected format on each tier and set a lower-resolution tier if fallback residency exceeds budget. Dispose loader worker pools when their owner shuts down, and independently release textures when the last scene owner lets go.

## Encode geometry and check quantization error

Use `gltf-transform` on reproducible exported files. Deduplicate repeated data and weld only where UV seams, hard normals, and skinning boundaries remain intact. Keep collision meshes and gameplay anchors separate from visual decimation. Compare Meshopt and Draco as separate delivery variants built from the same prepared source.

```sh
gltf-transform meshopt prepared.glb meshopt.glb
gltf-transform draco prepared.glb draco.glb --quantize-position 14 --quantize-normal 10 --quantize-texcoord 12
```

Meshopt with `EXT_meshopt_compression` is a useful default for fast buffer-view decoding. Start with the Meshopt command's preset, then use the glTF Transform quantization controls when a specific attribute needs a stricter error bound. Draco with `KHR_draco_mesh_compression` can save mesh transfer bytes. Measure decoder initialization, worker time, and first-draw latency for the actual assets before choosing it. Register `MeshoptDecoder` or `DRACOLoader` as required by the chosen export. A scalar quantizer with 14 bits across a 40 m extent has a spacing of about 2.44 mm and worst-case error of about 1.22 mm on that axis before transforms. Check neighboring chunk seams, deformed skinned silhouettes, and UV drift at the largest texture resolution. Validate required extensions, animations, morph targets, material slots, and bounding volumes after compression.

## Stream playable units with bounded work

Partition by traversal and visibility. Deliver collision and a coarse visual shell for the spawn cell first. Fetch coarse neighbor cells in predicted travel order and stream higher LODs only after the current route is playable. Use separate addressable GLBs or external buffers with deliberate range support. A typical `GLTFLoader` request for a monolithic GLB fetches the whole asset before parsing. Integrate a manifest of bounds, dependencies, LODs, priorities, and byte estimates so the scheduler can make decisions before decoding.

Switch LODs on projected size with hysteresis, for example request higher detail above 100 px and return to coarse below 75 px. Preserve transforms, bounds, and material response across the chain. Keep the coarse mesh visible until the replacement and its textures are ready to draw. Limit concurrent requests and decodes, and stage bounded batches of scene activation and uploads. Prewarm representative shaders during slack. Abort obsolete fetches when supported and use a request generation check to release late results after a teleport or unload. Evict least-recently-used cells beyond a grace distance, retaining shared textures until the last reference is released.

Verify cold-cache arrival at spawn, a sprint through cell boundaries, rapid reversal, teleport, and a failed high-detail request under throttling. Log first control time, bytes fetched before spawn, peak residency, pending queue size, and worst frame during a swap. The low LOD must remain playable through retries and queue saturation, with collision and interaction anchors matching the final mesh.
