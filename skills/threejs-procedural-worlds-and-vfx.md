---
name: threejs-procedural-worlds-and-vfx
description: "Construct authored procedural hero geometry, modular architecture, continuous terrain, GPU-instanced wind vegetation, and 5-beat HDR combat VFX without primitive soup."
---

# Build a windmill encounter from silhouette to impact

## Generate a recognizable hero

Sketch the taper, leaning cap and asymmetric sail damage in silhouette at gameplay distance. Expose base radius, shoulder height, roof pitch and sail span as art controls. Derive secondary beam widths from load and reserve bolts for near views. Use separate deterministic random streams for structure, dressing and damage so changing grass density preserves the landmark.

Build a closed tower shell from a radial profile of outer wall, lip, inner wall and base return. For each ring vertex use (r cos theta, h, r sin theta). Join consecutive rings with consistently wound indexed quads split on a common diagonal. Wrap the last sector to the first. Split render vertices for UV seams and sharp normals after validating topology. For openings omit matched inner and outer panels and bridge their boundaries with jambs, sill and lintel. Bevel exposed edges with profile loops sized below half the narrowest adjacent span.

Validate the welded manifold mesh by checking each undirected edge has two oppositely oriented uses and each vertex has a single connected fan. Reject zero-area triangles and intersecting shells. Inspect face orientation with backface culling. Give rotating sails their own hub pivot and sweep the full arc against the roof and playable clearance. Keep collision simple enough for stable steps.

## Assemble architecture and terrain

Snap wall sockets to a half-metre grid with explicit forward and up axes. Mate opposing normals, match opening widths and share the same floor datum. Generate corner pieces before filling remaining spans with integer bays. Use trim sheets with consistent texel density and place weather streaks below actual drainage points. Validate door clearance by sweeping the player capsule. Merge static opaque geometry by material within visibility cells so distant rooms can still be culled.

For tiles of N intervals evaluate N + 1 samples using global integer coordinates tileIndex times N plus local index. Sample one extra border for central differences. With spacing s, normalize (heightLeft - heightRight, 2s, heightBack - heightFront) for an upward normal with front along positive Z. Apply road cuts and foundation stamps in world space before computing normals. Sample collision from the same triangulation. Keep neighboring LOD levels within one step, stitch odd edge vertices to coarse segments and morph heights before switching indices. Traverse corners diagonally while watching wireframe and contact height.

## Animate vegetation coherently

Scatter by slope, soil moisture and minimum spacing with deterministic border candidates. Use InstancedMesh per species and cell. Store root position, bend stiffness, phase and scale per instance. Sample a moving wind field at the root so nearby plants share a gust. Multiply horizontal displacement by squared normalized vertex height and add small leaf flutter using local phase. Pin roots and bend normals with the same rotation. Expand cell bounds for peak deflection and repeat deformation in depth and shadow passes. Use alphaTest with coverage-preserving mips for cutout leaves. Reduce distant cards and shadow coverage before increasing pixel density.

## Stage a 5-beat HDR strike

Drive effects from one event clock and a seeded impact frame aligned to the hit normal. These times assume a heavy strike with contact at zero.

1. From -300 to -80 ms draw a contracting warning arc along the actual danger region. Keep its silhouette visible against bright sky.
2. From -80 to 0 ms taper a weapon trail from sampled socket pairs. Resample by distance to prevent gaps at low frame rates.
3. At 0 to 45 ms place a small linear HDR core at contact and emit sparks in a cone reflected away from the surface. Limit flash area and provide reduced intensity.
4. At 45 to 240 ms expand a shockwave annulus at radius speed times age. Write bounded radial offsets into a distortion target, attenuating at depth discontinuities. Add low-frequency upward heat haze and sample a separate scene copy once. Fade offsets near viewport edges.
5. From 240 to 900 ms let smoke rise and embers cool. Return expired instances to a pool. Preserve the next warning cue by retiring low-priority smoke first.

For 2-pass soft particles first capture opaque depth and color, then draw sorted translucent billboards with depth testing on and depth writes off. Multiply premultiplied RGB and alpha by smoothstep(0, softness, sceneDistance - particleDistance) using positive linear view depths. Start softness at 0.15 metres for dust. Composite before bloom. Replay overlapping hits against walls, count live particles and compare GPU time with distortion and smoke individually disabled. Cap projected translucent area and verify that disabling camera shake and flashes leaves the timing readable.
