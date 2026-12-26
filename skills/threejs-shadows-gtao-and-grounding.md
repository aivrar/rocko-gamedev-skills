---
name: threejs-shadows-gtao-and-grounding
description: "Build stable cascaded shadow maps, texel-snapped frustums, tight bias tuning, and half-resolution GTAO contact grounding without halos or horizon artifacts."
---

# Keep feet planted from close-up to skyline

## Allocate shadow coverage

Mark the closest weapon, typical foot contact and last readable tree in metres. Keep the main camera far plane for the vista but stop dynamic shadows at the tree line. Start with three 2048 square maps spanning 0.3 to 100 metres. With WebGPURenderer use the matching addon CSMShadowNode on the directional light's shadow.shadowNode in revisions supporting that hook. Enable renderer shadows, light casting and mesh castShadow and receiveShadow flags. For WebGLRenderer use the CSM addon and register receiver materials with setupMaterial. Check the installed split callback convention before passing distances.

For cascade boundary i of count C use t = i divided by C. Blend a uniform split u = n + (f - n)t with logarithmic split g = n times (f divided by n) raised to t. Choose d = 0.35u + 0.65g. Here the first interior boundary is about 13.1 metres. Convert to normalized fractions if required. Visualize bands by positive view depth, overlap by five percent and smoothstep between shadow visibility samples. Fade the last band to unshadowed before coverage ends.

## Stabilize the light camera

For a custom fit reconstruct eight unjittered world corners per slice. Enclose them in a sphere and hold its radius fixed during camera rotation. Pad for the filter footprint and snapping. Project the centre onto fixed light right and up axes relative to a stable origin. For width W and N texels compute pitch = W divided by N. Replace each coordinate x with round(x divided by pitch) times pitch. Translate light and target together to preserve direction. A 32 metre extent at 2048 gives 15.625 mm steps. Avoid snapping twice if the addon already stabilizes its matrices.

Include upstream casters outside the camera frustum when fitting light depth. Tighten near and far around their bounds and receivers, leaving motion margin. Refresh projections after field of view changes. Test with a slow sideways dolly past a railing and then rotate in place. A breathing pattern points to changing extents. Missing shadows near screen edges suggest caster culling.

## Separate acne from contact loss

Disable AO and reduce PCF radius. Start bias and normalBias at zero. For conventional Three.js depth try bias of -0.00005 and inspect grazing slopes. Verify sign with the actual depth convention. Raise normalBias in small world steps such as a quarter of the local texel pitch. Stop when acne clears. If peter-panning opens a bright gap under boots, reduce normalBias and absolute bias, tighten depth range and increase near density. Inspect thin double-sided leaves separately. Match alphaTest and vertex wind in the shadow pass before tuning softness.

## Resolve half-resolution GTAO

Feed GTAONode the opaque depth, matching camera and correctly decoded view normals. Use resolutionScale of 0.5 where available or allocate a half-size AO pass. Keep a full-resolution depth and normal guide. For each two by two block select the closest valid positive view distance and its corresponding normal. Reconstruct positions with the matching inverse projection and backend depth convention. Begin with a 0.4 metre radius and cap projected search at 48 working pixels. Rotate sample directions with stable blue noise.

Mask sky via clear depth and finite distance checks. Use a material mask for water and transparent effects, returning visibility one. Exclude invalid neighbors from horizon searches too. Reject offscreen taps before fetching and fade the effect with distance as the search footprint becomes subpixel. Clamping taps onto the last row or reconstructing infinity from clear depth can create horizon barcodes.

For bilateral upsample gather nearby half-size visibility values. Multiply bilinear weights by exp(-abs(depthDelta) divided by 0.05 metres) and max(0, dot(N, Ni)) raised to 16. Reject mask mismatches. Divide the weighted sum by total weight, falling back to one for negligible support. Apply visibility once to indirect diffuse. Inspect a thin pole against sky for halos and a boot against bright paving for contact. If history trails moving feet, reject reprojected depth discontinuities and clear history on cuts and resize.
