---
name: art-direction-cameras-and-visual-qa
description: "Direct value grouping, target readability, dual-pass FPS viewmodels, spring-arm cameras, temporal stability, and quantitative visual regression gates."
---

# Direct the frame and measure it in motion

Choose the first decision a player must make in the shot. Mark the target, the route and the surface immediately behind the target in a reference capture. Reduce the frame to three grayscale value groups and view it at one quarter size. Move a background highlight or simplify an overlapping contour when the target merges with its surround. Repeat against the worst background on the route, with the effect burst at its brightest and at the narrowest supported aspect.

## Keep the player camera legible

For a dual-pass FPS viewmodel, draw the world with its gameplay camera into the scene color and depth targets. Consume or preserve world depth for fog and other depth-dependent effects. Draw hands and held props on a separate layer with an independent projection and a fresh depth buffer so fingers still occlude one another. Match pose orientation, key lighting, exposure and display transform across passes. Composite in linear color before the common display transform. Render the reticle afterward. Derive interaction rays from the world camera so a viewmodel FOV change cannot move the target. In tight corners, shorten or lower the visible pose based on a proximity query to keep it from floating through the wall.

For a third-person spring arm, compute the desired endpoint behind an interpolated shoulder pivot. Sphere-cast from pivot to endpoint against solid camera blockers, excluding the avatar. Size the probe to protect the near-plane corners at the widest FOV. On contact limit arm length to the hit travel distance minus a small skin. Retract immediately and smooth extension with blend weight one minus exp of negative return rate times frame delta. Recheck the final segment after shoulder changes. Resolve a starting overlap separately because a sweep may miss it. Teleports reset the spring and its history. Test backing into a concave corner while looking up and walking out through a narrow doorway.

## Diagnose unstable detail

MSAA improves coverage on polygon edges. Sparkling highlights inside a triangle need specular AA. Filter the normal map and use lost normal length or local normal variance to increase effective roughness as the footprint grows. Inspect a glossy moving railing with each treatment isolated. TAA can stabilize subpixel detail when motion vectors include skinning, previous camera jitter is accounted for and history is rejected on disocclusion. Clamp history to the current neighborhood and reduce its weight on translucent particles. Compare a rapid pan and abrupt stop at normal playback speed. A trailing hand calls for corrected viewmodel velocities or separate composition after temporal resolve.

## Ten-category visual scorecard

Score each row from zero to two. Zero means the stated cue fails in ordinary play, one means it survives only some sampled conditions and two means it survives all agreed views. Record the weakest frame for each row. Treat a missing target or camera penetration as a blocking defect regardless of total score.

| Category | Evidence to inspect |
| --- | --- |
| Figure-ground | Target outline survives the grayscale thumbnail. |
| Navigation | Floor boundary and upcoming exit read at the first decision point. |
| Silhouette | Pose and facing direction survive the lowest detail level. |
| Color language | Interactions retain a shape cue under reduced color discrimination. |
| Lighting | The key reveals the important plane in both sun and shade. |
| Materials | Gloss and rough surfaces stay distinguishable during a pan. |
| Composition | HUD and foreground props leave the target visible on narrow screens. |
| Camera clearance | The near plane clears ceilings at maximum pitch. |
| Temporal stability | A newly exposed background sheds foreground history. |
| Effects hierarchy | The next cue remains visible through the previous effect's decay. |

## Gate changes against a fixed capture

Record build, seed, viewport, resolution scale, camera pose, tick, exposure and quality preset for each reference. Fix animation phase and replay the same warm-up frames, including jitter sequence, before reading pixels. Capture object masks beside the final display image. Measure target pixel area, centroid displacement and median luminance against an exterior ring that excludes the HUD. Example initial gates at fixed resolution are a centroid shift above two pixels, area loss above five percent or a contrast drop above ten percent from the approved view. Establish tolerances from repeated unchanged captures on each supported backend.

Compare per-region absolute luminance differences and save a heat map beside the candidate and baseline. A frame-wide average can hide a vanished reticle. Add a short deterministic pan and stop sequence to expose trails that a still misses. Compare matching frame indices, inspect newly visible surfaces separately and note the first divergent tick. Approve a changed baseline only after the intended difference is identified in the corresponding region.
