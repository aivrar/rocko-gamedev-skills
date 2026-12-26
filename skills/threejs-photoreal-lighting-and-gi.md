---
name: threejs-photoreal-lighting-and-gi
description: "Author physically coherent Three.js lighting, HDRI fill, single-sun ratios, baked irradiance probe grids, practical fixtures, and real-time reflections."
---

# Light a courtyard and its adjoining room

## Establish a measurable key

Work in metres with linear HDR buffers. Lock exposure, disable bloom and ambient occlusion, then place a rough 18 percent gray card, chrome ball and matte sphere on either side of the threshold. Use linear 0.18 for each card channel. Sample a diffuse-only debug pass before tone mapping. For Lambertian reflectance rho, outgoing radiance is rho times irradiance divided by pi. The same card makes ratios measurable even with an uncalibrated panorama.

For a clear-sky starting point take direct normal sunlight at 90,000 lux and diffuse horizontal sky at 15,000 lux. With the sun overhead this is 6:1 direct to sky and 7:1 total to open shade. At 30 degrees elevation the horizontal direct term drops to 45,000 lux by the sine law. Expect 4:1 total to shade if sky stays constant and the blocker covers only the disk. Compare by toggling the directional light on a fixed card. A deep porch loses sky solid angle too. For scaled rendering divide all light contributions by the same reference and compensate exposure once.

## Give the sun one owner

Locate the disk in the original linear HDRI by inspecting high luminance connected pixels. Keep an untouched background for the camera. In a lighting copy replace the disk and clipped fringe with a smooth fit to the surrounding sky annulus, retaining broad atmospheric glow. Wrap longitude across the seam. Do this before PMREM generation or a bright lobe survives in rough mips. Assign the filtered result to scene.environment and align background and environment rotations.

Place a DirectionalLight from the target toward that disk, add its target to the scene and enable shadows. Check the chrome sphere for a single tight highlight and a post for one shadow direction. With the key off, adjust environmentIntensity to match the sky card. A persistent hard glint suggests a material envMap override or a stale prefilter. Rebuild after changing source pixels. Avoid a constant AmbientLight that lifts sealed rooms.

## Bake directional bounce

For a LightProbeGrid implementation, check the installed Three.js revision for addon and renderer support. A portable fallback stores nine RGB spherical harmonic coefficients per cell in floating point textures. Begin at one metre spacing and halve it around doorways. Reject cells inside walls with collision queries. Bake static diffuse bounce with moving actors hidden and direct terms isolated in separate passes. Exclude any sky contribution already applied at runtime. Indoors, attenuate outdoor environment diffuse by visibility or replace it with a complete local bake.

For each cubemap texel accumulate radiance times each real SH basis function times texel solid angle. Verify the weights sum to four pi. For radiance coefficients convolve bands zero through two with pi, two pi over three and pi over four respectively, exactly once. At a moving object's world point blend eight neighboring sets with trilinear weights, reject samples across walls and renormalize. Evaluate against the world normal and clamp negative reconstructed irradiance. Fall back to the nearest visible room probe if all weights vanish. Walk a white sphere past a closed door to catch leaks. Blend two matched bakes for dusk.

## Fixtures and reflections

Pair an emissive shade with a point source. An isotropic 800 lumen bulb gives about 64 candela and 16 lux at two metres by inverse square falloff. Use decay 2 and check range cutoff outside the hero area. For a luminous panel use RectAreaLight with the backend's required setup and bake its static occlusion. Reserve dynamic shadow cost for the key.

Use a box-projected local cubemap for a room by intersecting the reflected world ray with the room box and sampling along hit minus capture centre. Blend to the adjacent room across the doorway. For a moving mirror use a reflected camera with an oblique clip plane, exclude the mirror and restore render state after capture. Update only visible mirrors. For CubeCamera hide its owner and publish complete captures before filtering. Compare GPU time with captures disabled, reduce capture resolution first and dispose replaced targets and PMREM resources on scene unload.
