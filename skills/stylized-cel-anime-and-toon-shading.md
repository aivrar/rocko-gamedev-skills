---
name: stylized-cel-anime-and-toon-shading
description: "Build crisp anime and cel-shaded looks with quantized lighting bands, SDF face shadow maps, distance-compensated ink outlines, rim lights, and color-shifted shadows."
---

# Cel lighting that holds through a turn

Pose a face, a sleeve and a lock of hair under one movable key. Paint a lit swatch and a shadow swatch for each material and inspect them under the final display transform. Keep the cheek readable at conversation distance and the sleeve readable at play distance. Lock exposure during this pass. A changing exposure can make a perfectly stable band look like a lighting pop.

## Place the terminator

Normalize the interpolated normal and the direction toward the light in the same space. Let x be their signed dot product. For a break at t, use smoothstep(t - e, t + e, x), with e initially half the screen derivative width of x and a small positive floor. Mix the two palette colors with that weight in linear light. A third swatch needs a second, higher threshold. Keep the thresholds ordered and inspect a sphere moving across a pixel boundary. Widen the transition just until stair steps stop crawling.

Shift shadow hue by material. Use a muted plum for warm skin under cool fill and an indigo for blue cloth. Preserve the ordering of values after grading. Blend cast-shadow visibility into the lit weight once. Multiplying the whole finished palette by visibility crushes painted details in shade. For hair, gate a broad half-vector highlight by a painted strand mask. Limit rim lights with a grazing-angle mask, light direction and a material permission mask so adjacent dark locks still separate.

## Draw the face shadow in head space

Paint nested cheek shadow boundaries for several key azimuths from frontal to backlit. Encode the transition angle per texel as a monotone threshold field in a linear data texture. An SDF face shadow map can be built from signed distances to the painted boundaries at each sampled angle. Interpolate adjacent distance layers and threshold at zero. Give the nose its own island if its shadow must break away from the cheek. Preserve padding around the face UV island through mip generation.

Project the key onto the plane spanned by head forward and head right. Normalize the projection and measure its unsigned angle from forward. Select the mirrored field by the sign of the right component for a symmetric face. Use authored left and right fields for asymmetric bangs. Match both fields at frontal incidence. When the projection approaches zero, azimuth becomes undefined. Fade to a separate overhead or underlit pose using key elevation. Turn the head through a fixed light to catch a reversed axis or an accidental world-space lookup.

## Control the ink width

For an inverted hull, skin position and a welded extrusion normal together, expand the silhouette and cull front faces. Project a short normal displacement and subtract the projected base point after perspective division. Convert this direction to pixel units before normalizing. A requested width of two pixels becomes a clip-space offset of twice that width times clip w divided componentwise by viewport dimensions. Apply it along the normalized pixel direction to clip xy. Guard vanishing projected directions. Keep depth testing active so hair behind a collar cannot ink over it. Cap line width on distant faces before it closes their eye sockets.

A Sobel pass over linear view depth and decoded view normals can add creases the hull misses. Scale depth differences by local depth and tune normal differences separately on a smooth cheek and a hard collar. Exclude the sky from normal reads. Fade internal lines at small projected size and use the final output dimensions when converting widths under dynamic resolution. Inspect a slow orbit at near, medium and far distances with each ink pass isolated. Double lines along the jaw usually mean both passes claimed the same silhouette. Assign the outer boundary to one pass and reserve the other for internal changes.
