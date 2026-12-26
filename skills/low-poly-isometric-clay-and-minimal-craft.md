---
name: low-poly-isometric-clay-and-minimal-craft
description: "Craft sculpted low-poly silhouettes, isometric orthographic scenes, tactile stop-motion clay shaders, and high-contrast neon or noir lighting hierarchies."
---

# Shape, scale and surface in a miniature scene

Block out a small stair landing with a figure, a pot and a doorway. At the smallest intended view, the stair needs a readable rise, the figure needs space between its limbs and the doorway needs a clean opening. Judge the silhouette as a single black shape before allocating polygons to surface detail.

## Sculpt the planes that catch light

Spend edges on changes of profile such as a pot lip or a bent elbow. Let broad planes carry the quieter sides. Choose bevel width by projected size at play distance. A bevel that catches one or two pixels of key light can separate lid and pot without a painted stripe. Share normals across rounded bevel segments and split them at deliberate plane breaks. Check the grazing-light view for long streaks caused by averaging across a large face and a tiny bevel. Weighted face normals or a separate normal island can restore the intended plane.

Bake ambient occlusion into a vertex channel with a sampling radius tied to the local form. Preview just this channel on the underside of the lip and inside the handle. Add vertices if a broad triangle interpolates darkness clear across an open face. Apply vertex AO to diffuse fill and keep the direct key responsive as the pot turns. Match duplicate vertex values along welded visual seams. Preserve the channel when simplifying distant meshes or the whole object may brighten at its first detail transition.

## Lay out an isometric set

Use an orthographic lens with a yaw of 45 degrees and a downward elevation near 35.264 degrees for equal foreshortening of three equal axes. A shallower elevation gives taller fronts and less visible floor. Size the vertical span against a doorway at the actual play resolution. Light the roof, front and side to three distinct values with one broad key and a soft environment fill. Drop a contact shadow beneath the figure to communicate its height above the stair.

Let opaque geometry write and test depth. For upright billboard actors, use a foot anchor for back-to-front sort distance along the view direction. Break ties with a stable ID. Split a tall arch sprite into near and far occluders, or use a depth-writing cutout mesh if characters can walk beneath it. A single sprite sort key cannot represent both sides of an arch. Walk the figure around every side, including diagonally across the stair, and check its feet and head independently.

## Model an impression in clay

Combine low-frequency dents in object space with fine fingerprint ridges in local UVs. Attenuate the ridge normal in distant mips and keep roughness high enough for a broad thumb-sized highlight. A shallow wrap diffuse term is saturate of (dot of normal and light plus wrap) divided by (1 plus wrap). Start wrap near 0.25 and compare a lit sphere to a pinched rim. Excess wrap flattens the pinch. Preserve contact shade where two pieces press together and tint narrow rims slightly warmer under backlight.

Sample visible pose time as floor of time multiplied by cadence, divided by cadence, using selectable 12 or 24 FPS. Sample skeleton, shape keys and attached props at the same pose time. Keep physics, cursor and camera updates continuous. Seed small handmade shape variations by object and pose index, with amplitude below the smallest intentional feature. Check a held pose for buzzing and a grounded pose for sliding. If feet slip, lock the contact pose to the continuous root or revise its planted interval.

## Reduce a scene to neon or noir

Reserve the largest dark mass for the quiet backdrop and keep small bright accents at the next interaction. In neon lighting, shape an emissive tube with a bright core and a restrained bloom radius. Inspect the tube with bloom disabled first. Its silhouette and the adjacent lit plane should still explain the source. In noir, place a hard key across the face or hand and use flagged shadows to group background props. Lift the darkest playable floor just enough to see its boundary on a dim display. Inspect a grayscale thumbnail with the figure at both extremes of the set. If a distant sign takes attention from the doorway, reduce its area or lower its value before increasing the figure's brightness.
