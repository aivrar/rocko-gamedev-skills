---
name: retro-ps1-n64-pixel-and-voxel-aesthetics
description: "Deliver authentic PS1 vertex-snapped, N64 three-point filtered, ordered-dithered, pixel-art 3D-to-2D, and greedy-meshed voxel aesthetics with comfort controls."
---

# Retro rendering at the logical pixel grid

Choose a logical render size, such as 320 by 240, before tuning textures. Present the result with nearest sampling at an integer multiple and center any unused border. Render menus and captions at display resolution when the logical font would become illegible. Keep camera motion, input and collision in continuous coordinates. The rendering knobs below can be changed independently during play.

## PS1 geometry and palette

Project each vertex normally. Divide clip xy by w, map from normalized device coordinates into logical pixels, round there, then reverse the mapping and multiply by the original w. Preserve clip z and w. Guard the divide near the eye plane and subdivide very large polygons crossing the camera path. Share boundary vertices and the same transform between neighboring pieces so a snapped doorway stays watertight. Mix unsnapped and snapped clip xy for an adjustable strength.

Use screen-linear UV interpolation for affine wobble. Where a shader lacks a noperspective varying, pass UV multiplied by clip w and pass clip w itself as a second perspective-correct varying. Divide the first interpolated value by the second per fragment. Keep a separate ordinary UV varying and blend the two results for a wobble slider. Inspect long oblique floor triangles while walking. Split the worst stretches or reduce affine strength. Provide a stable preset with both vertex snap and wobble at zero while retaining the palette and logical resolution.

For ordered Bayer dithering, index a four by four rank tile with integer logical pixel coordinates modulo four. Normalize each rank as (rank + 0.5) divided by 16. For L output levels scale a display-referred channel by L minus one, add the normalized rank, floor, clamp, then divide by L minus one. Apply once after fog and lighting. A flat midgray patch should retain the expected average when viewed from a distance. Expose dither amplitude by blending the rank toward 0.5 before rounding.

## N64 three-point filtering and fog

Compute texture coordinates in texels at the chosen mip and subtract half a texel to address centers. Let u and v be the fractional parts. In the lower triangle, where u + v is at most one, weight the bottom-left, bottom-right and top-left samples by 1 - u - v, u and v respectively. In the other triangle weight the opposite top-right, top-left and bottom-right samples by u + v - 1, 1 - u and 1 - v. Fetch individual texels with explicit wrap or clamp rules. Test an asymmetric four-color tile on both sides of the diagonal to catch swapped corners. Blend fog from a near distance to a far distance using positive camera depth. Match the far fog swatch to the skyline and place the far clip beyond full fog.

## Pixel sprites and voxel terrain

For a 3D-to-2D sprite pass, use an orthographic camera with fixed vertical span. World units per pixel equal that span divided by logical height. Round camera translation along its right and up axes to that pitch. Quantize a character's projected root relative to this camera and carry the same offset into its attached equipment and contact shadow. Keep the animation pivot fixed across exported facing directions. Review a one-pixel pan across stair edges and a full walk cycle against a grid to catch alternating foot positions.

For voxel chunks, sweep planes perpendicular to each axis and mark faces at solid-to-empty transitions. Greedily expand rectangles only across equal material, face direction, lighting and compatible corner AO. At each corner sample the two side neighbors and their diagonal. If both sides are occupied, assign maximum occlusion. Otherwise use their occupancy sum including the diagonal. Choose the quad diagonal that reduces interpolation bias between opposite AO corners. Preserve internal shade changes by splitting rectangles wherever the merged face would lose the original gradient. Read a one-cell halo from adjacent chunks and invalidate neighboring meshes when boundary occupancy changes. Inspect a concave corner straddling two chunks before and after editing a boundary block. A bright seam confined to the chunk line usually signals stale halo data.
