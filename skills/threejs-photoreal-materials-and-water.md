---
name: threejs-photoreal-materials-and-water
description: "Craft authored PBR materials with specular antialiasing, weather wetness, snow, glass dispersion, and photoreal water optics with FFT waves, Fresnel, absorption, and caustics."
---

# Author a shoreline from dry stone to deep water

## Calibrate the surface

Inspect a one metre patch under a moving area light and a fixed HDR environment. Tag base color and emissive art as sRGB. Keep normal, roughness, metalness, displacement and AO linear. For glTF packed data read occlusion from red, roughness from green and metalness from blue. Validate green normal orientation with a raised rivet. Reserve metallic response for exposed conductor. Paint and oxidation cover it with a dielectric layer.

Separate metre-scale mineral bands, centimetre chips and grain by frequency. Bevel silhouettes and let cavity masks collect dirt away from polished walking paths. Remove baked directional shadows from albedo. For specular AA estimate normal variance v from half the sum of squared lengths of screen derivatives of the unit shading normal. For perceptual roughness r and GGX alpha = r squared, try effective alpha = sqrt(min(1, alpha squared + min(v, 0.2))). Feed its square root back to a perceptual roughness slot. Check existing geometry roughness compensation before adding this heuristic. Preserve subpixel variance in normal mips using the length lost by averaging before renormalization. Verify with a distant glancing camera pan.

## Layer weather and glass

Accumulate rainfall minus evaporation and drainage per world cell. Multiply wetness by sky exposure, route runoff downhill and fill shallow depressions on upward faces. Darken porous diffuse and lower roughness as pores fill. Blend toward a level water normal only under standing puddles. Seed rain impacts in world cells. For radius d and age t use a ring envelope exp(-((d - speed*t) divided by width)^2) times exp(-decay*t). Sum height slopes before normalization and fade rings smaller than a pixel.

For snow combine smoothstep(0.45, 0.85, dot(N, up)) with overhead visibility and wind shelter. Displace thick deposits along up, soften edges by depth and compress footprint masks into darker, smoother tracks. Test under bridges for unwanted deposits. For glass use closed geometry with MeshPhysicalMaterial, transmission near one, opacity one, IOR 1.5 and measured thickness. Set attenuationDistance in scene units. Add small dispersion on supported revisions and inspect a white edge for excessive spectral separation. Budget transmission captures separately and check what remains visible behind stacked panes.

## Choose wave scale

For a small lake sum Gerstner components with unit horizontal direction D, k = two pi divided by wavelength and omega = sqrt(9.81 k) in deep water. Phase p = k dot(D, X) - omega t + seed. Add A sin(p) vertically and Q A D cos(p) horizontally. Keep the sum of absolute Q A k below one to avoid folds. Differentiate both displacements along the original grid axes, cross the tangents upward and reuse the same phase clock for floating props. Invert horizontal displacement iteratively for accurate water height at a fixed world point.

For ocean FFT waves seed complex Gaussian modes h0 scaled by sqrt(spectrum times frequency cell area divided by two). Suppress the zero mode. Evolve h(k) as h0(k) exp(i omega t) plus conjugate(h0(-k)) exp(-i omega t). Preserve Hermitian symmetry at self-paired bins. Inverse FFT height and slopes i k h with consistent normalization. Use separate periodic patches with complementary frequency bands. Move wavelengths shorter than two grid cells into filtered shading detail. Accumulate foam where horizontal displacement compresses area and decay it in seconds.

## Resolve the underwater path

Use Schlick Fresnel F = F0 + (1 - F0)(1 - clamp(dot(N,V),0,1))^5. Air to water gives F0 about 0.0204 from the squared IOR difference divided by the squared sum. Mix reflection by F with transmission by 1 - F. Handle total internal reflection below water. Fade screen reflections to a filtered environment at missing hits.

Read a separate opaque color and depth capture. Reject refracted offsets hitting foreground geometry. Reconstruct the underwater ray length L to the bottom and apply Beer-Lambert T = exp(-sigma * L) with trial RGB absorption (0.35, 0.09, 0.04) per metre. Add water scatter color times (1 - T). For RGB caustics refract sunlight through neighboring wave samples with slightly different channel indices, project onto the bed and estimate focusing by source area divided by bounded projected area. Normalize mean flux, blur singular peaks and mask by sun visibility and depth attenuation. Check a flat surface for uniform illumination before enabling waves.
