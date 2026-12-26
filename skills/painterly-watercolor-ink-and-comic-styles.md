---
name: painterly-watercolor-ink-and-comic-styles
description: "Create painterly oil, watercolor, ink-wash, comic halftone, and cross-hatching rendering styles that stay temporally stable during camera motion."
---

# Paint and print that follow the subject

Build the look on a moving test card with a curved vase, a flat wall and an actor crossing in front. Save surface coordinates, linear depth, normals and object identity beside lit color. These buffers let pigment follow a surface and stop a foreground brush from picking up the wall. Composite legible interface text after the paint pass.

## Oil strokes and broken highlights

For an anisotropic Kuwahara filter, take horizontal and vertical luminance derivatives and smooth their outer products into a two by two structure tensor. Its large eigenvalue identifies the strong gradient direction. Extend the brush along the perpendicular direction, tangent to the contour. Scale ellipse eccentricity by eigenvalue difference divided by their sum plus epsilon. A flat region then receives a round footprint even if the computed eigenvector flips.

Divide the ellipse into overlapping sectors. Accumulate weighted color and squared color in each sector. Clamp the resulting variance to zero from below and blend sector means with weights that decrease smoothly as variance grows. A hard choice of the least variable sector can flip between frames. Reject taps that cross an object boundary or exceed a depth tolerance scaled to the sample footprint. Renormalize after rejection and retain the center sample if a thin feature has no neighbors. On limited hardware, do the broad wash at half size and restore silhouettes using full-size depth.

Lay sparse ridges over the wash using a tangent direction painted into the mesh. Perturb brushstroke normals across each ridge and light them with a broad highlight. Anchor stroke seeds to rest-pose coordinates on skinned meshes. World projection works for the stationary wall but slides over a moving sleeve. Fade ridge normals as their spacing falls below two pixels to keep distant glaze from sparkling.

## Watercolor and ink wash

Start from a paper reflectance swatch and layer transparent pigment in optical density. For each channel multiply paper color by exp of negative pigment density. Make a soft wet region from an authored mask. To pool color just inside its drying edge, subtract an eroded copy from the original mask, clamp positive, and add that band to pigment density. Control width in the same coordinates as the wash. Stop diffusion across separate object IDs so a dark coat passing the vase leaves no residue.

Use fine paper grain to vary deposition where pigment is present. Leave the light paper exposed in dry highlights. Choose a fixed sheet coordinate system for a page illustration or bind grain to surface UVs for a painted prop. Ink-wash shadows can share the density pass with one neutral pigment, broad diluted midtones and a second dry-brush mask that skips raised paper fibers. Check black density after compositing successive washes. A saturated black middle value leaves no room for the final pen marks.

## Printed dots and hatching

For Ben-Day halftone, place dot centers on a regular print lattice. Within one square cell a disk radius equal to sqrt of coverage divided by pi, with the division inside the square root, gives the requested area while the disk fits inside the cell. Use a calibrated threshold tile for the full tonal range. Antialias the threshold with screen derivatives and blend to mean coverage where cells become subpixel. Fix the lattice orientation for each ink plate. Inspect reduced resolution for beats between dot spacing and the output grid.

Build tonal art maps (TAMs) from sparse single-direction strokes through denser cross-hatching. Each darker tone retains the lighter tone's marks. Keep coarse strokes identifiable in finer mip levels and add small strokes only when resolvable. Blend adjacent tone levels from diffuse luminance and use continuous footprint-based mip selection. Rotate the vase while holding the light still, then rotate only the light. Strokes should track the vase in the first test and accumulate in place in the second. If using reprojected history, invalidate mismatched depths and newly visible IDs at the moving actor's edge. Compare against a history-disabled capture to locate any persistent trails.
