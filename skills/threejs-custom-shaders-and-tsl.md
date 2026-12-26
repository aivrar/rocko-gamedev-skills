---
name: threejs-custom-shaders-and-tsl
description: "Author custom GLSL extensions via onBeforeCompile and modern WebGPU TSL NodeMaterial shaders with triplanar mapping, derivative normals, and NaN-safe math."
---

# Extend a lit material without losing its lighting

## WebGLRenderer patch

Pin the Three.js revision. Start with MeshStandardMaterial so the renderer still supplies skinning, light loops, environment filtering, fog and output transforms. For a worn stone test, vary base color with a local height band. Pass the original position through a varying so the band follows the object. Assert each include occurs exactly once to catch chunk changes on upgrade.

```js
const wear = { value: 0.35 }
const stone = new THREE.MeshStandardMaterial({ color: 0xbcb6ae, roughness: 0.8 })
function inject(source, anchor, extra) {
  const parts = source.split(anchor)
  if (parts.length !== 2) throw Error(anchor)
  return `${parts[0]}${anchor}
${extra}
${parts[1]}`
}
stone.onBeforeCompile = shader => {
  shader.uniforms.uWear = wear
  shader.vertexShader = inject(
    `varying float vHeight;
${shader.vertexShader}`,
    '#include <begin_vertex>', 'vHeight = position.y;')
  shader.fragmentShader = inject(
    `varying float vHeight; uniform float uWear;
${shader.fragmentShader}`,
    '#include <map_fragment>',
    'diffuseColor.rgb *= 1.0 - uWear * smoothstep(0.2, 0.6, vHeight);')
}
stone.customProgramCacheKey = () => 'stone-height-v1'
```

Animate wear.value between zero and one. Keep the uniform object alive across recompiles. Include structural options in the cache key and set needsUpdate after changing code. Reinstall callbacks when cloning. For displacement repeat the position change in customDepthMaterial and customDistanceMaterial as applicable and expand bounds by peak motion.

## WebGPU graph

Use the matching WebGPU build for MeshStandardNodeMaterial and the TSL exports for the following named node functions. Build the graph once before first render. The NodeMaterial colorNode replaces the built-in color calculation, so include any desired base map explicitly.

```js
const amount = uniform(0.35)
const base = uniform(new THREE.Color(0xbcb6ae))
const band = smoothstep(float(0.2), float(0.6), positionGeometry.y)
const mat = new THREE.MeshStandardNodeMaterial()
mat.colorNode = base.mul(float(1).sub(amount.mul(band)))
mat.roughnessNode = float(0.8)
```

Change amount.value each frame. Compare against the GLSL material with identical roughness, transforms and output settings. Use positionLocal for deformed local geometry when desired. Keep lighting enabled through standard slots. A custom fragmentNode takes responsibility for any standard fragment work it bypasses.

## Project cliff texture across seams

For static cliffs use world position P in metres divided by tile size. Transform normals with the inverse transpose into the same space. Raise abs(N) componentwise to power four and divide by max(sum, 0.00001). Use these weights for samples on YZ, ZX and XY respectively. Sample all three before divergent branches to preserve mip derivatives. Use local coordinates for moving props to prevent sliding.

For normal maps decode linear texels into signed vectors. For the X projection take tangent along Y, bitangent along Z times sign of Nx and outward axis along signed X. Mirror the corresponding texture coordinate too. Cycle the axes for Y and Z. Rotate each reconstructed vector from its outward axis toward the geometric normal before weighted blending and normalization. A flat normal map must recover N even on a diagonal. Convert to view space for a standard normalNode input.

## Derivatives and finite checks

In a fragment stage cross dFdx(Pview) with dFdy(Pview) for a face normal, flipping to match the intended orientation. For bump height H solve for the tangent gradient G using dot(G, dPdx) = dHdx and dot(G, dPdy) = dHdy with dot(G, N) = 0. Reject nearly singular bases and normalize N minus strength times G. Compute derivatives before discard.

Guard length squared before inverse square root and fall back to a known unit normal for collapsed triangles. Clamp acos inputs to the unit interval from -1 to 1 and bound fractional power bases above zero. Inspect finite values before HDR writes with a magenta debug mask. Exercise mirrored UVs, zero bump strength, grazing views and instancing on each backend. Time the extra texture reads with a full-screen cliff and drop distant normal layers first.
