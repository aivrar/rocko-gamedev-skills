---
name: threejs-atmosphere-exposure-and-bloom
description: "Implement Rayleigh and Mie sky scattering, aerial perspective, AgX and ACES tone mapping, eye adaptation, 3D LUT color grading, and physically grounded HDR bloom."
---

# Carry daylight through the camera pipeline

## Integrate the sky

Use metres throughout the atmosphere pass. Intersect a normalized camera ray with the atmosphere sphere and stop at the nearest ground or opaque surface. For altitude h above ground use molecular density exp(-h divided by 8000) and aerosol density exp(-h divided by 1200). Start with sea-level Rayleigh scattering RGB (5.8, 13.5, 33.1) times 10^-6 per metre and nearly neutral Mie scattering around 4 times 10^-6 per metre. Add absorption to scattering to obtain extinction.

Let mu be the dot of the view ray toward the sample and direction toward the sun. Rayleigh phase is 3 times (1 + mu squared) divided by 16 pi. Approximate forward Mie scattering with Henyey-Greenstein, (1 - g squared) divided by [4 pi times (1 + g squared - 2g mu)^1.5]. Start g at 0.76. If the halo appears opposite the disk, check direction signs.

At 16 midpoint samples accumulate optical depth as extinction times step length. Transmittance T is exp(-opticalDepth) per channel. At each midpoint integrate a second ray toward the sun or query a transmittance table indexed by height and sun zenith cosine. Set direct transmission to zero when ground blocks that ray. Sum view T times sun T times solar irradiance times the phase-weighted local scattering coefficients times step length. Increase sampling near tangents until horizon bands disappear.

For aerial perspective combine surface radiance times end T with accumulated in-scattering. Reconstruct distance along the ray from opaque depth, since view Z alone shortens paths toward screen corners. Use the same integral for sky and distant ridges. Disable duplicate scene fog. Cache expensive sky integrals by altitude and sun angle and compare against a higher sample reference at sunset.

## Meter before bloom

Build a histogram from finite positive linear luminance Y = dot(rgb, (0.2126, 0.7152, 0.0722)). Exclude HUD, trim the bottom and top two percent and average log2(max(Y, 0.0001)). Target exposure in stops is log2(0.18) minus that average. Clamp to authored limits around a reference shot. Undo any previous pre-exposure before metering.

For asymmetric eye adaptation advance stops by (target - current) times (1 - exp(-dt divided by tau)). Use seconds, tau 0.25 when reducing gain outdoors and 1.5 when raising it indoors. Multiply color by two raised to current stops. Reset on hard cuts. Replay a doorway crossing at 30 and 120 frames per second and compare gain at matching times. Mask muzzle flashes if they cause pumping.

## Scatter highlights safely

Before half-float storage replace NaN and infinity with zero and record an error mask. Clamp finite physical radiance to a safe working range such as 0 to 32000 with headroom for sums. Repeat checks after exposure. A clamp alone can propagate NaN through every bloom mip. Use float accumulation for large kernels.

For optical bloom downsample exposed linear HDR with normalized taps, blur at four scales and upsample with weights summing to one. Mix about 3 percent of this broad image into the sharp signal. A constant field should retain its brightness. For selective glow weight source RGB by smoothstep(0.8, 1.2, Yexposed) before filtering. Inspect moving subpixel sparks for flicker and test bright edges for wraparound.

## Choose one output transform

Compare AgX for gradual highlight desaturation, ACESFilmicToneMapping for a stronger filmic contrast curve, and NeutralToneMapping for preserving product hues in the midrange. Match gray exposure first. Check clipped channels on a neon ramp and skin under warm light. Let one final pass own tone mapping and sRGB encoding. Disable extra renderer exposure if already applied.

For a display-linear 3D LUT insert grading between the curve and encoding. For an N cubed texture sample clamped RGB times (N - 1) plus 0.5, all divided by N. Use linear filtering and data texture semantics. A log-authored LUT instead needs its specified shaper, gamut and inverse transform where applicable. Verify an identity cube, primary axes and a smooth grayscale ramp before enabling the look. Composite display UI outside bloom and adaptation.
