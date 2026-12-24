---
title: "Hybrid Native and Browser Rendering"
created: 2026-12-24
updated: 2026-12-24
type: concept
tags: ["3d", "rendering", "architecture", "gpu", "web-development", "agent"]
sources: [raw/articles/thread-ThreeRT3D-2134642529807303011.md]
---

# Hybrid Native and Browser Rendering

## Reusable distinction

Separate scene authoring, scene drawing, lighting computation and delivery runtime. In [[threert]]’s December 20–22, 2026 [[threert-hybridrenderer]] announcement, standard-material Three.js scenes and existing game code are the intended authoring contract; WebGPURenderer still draws the scene, while native GPU ray-tracing hardware is claimed to supply lighting. This is a source-derived evaluation frame, not a tested graphics recipe or current WebGPU standards statement. ^[raw/articles/thread-ThreeRT3D-2134642529807303011.md]

| Layer | Source-described contract | Evidence boundary |
|---|---|---|
| Scene authoring | Standard materials; keep game code as is; avoid relying on a frontier model for custom shaders. | No API, package, code, scene/material compatibility list or install steps supplied. |
| Scene drawing | Three.js r187’s WebGPURenderer still draws the scene. | Version and add-on compatibility are unverified source claims. |
| Hybrid lighting | Rasterization plus hardware ray tracing for dynamic global illumination, reflections and shadows. | UE5 Lumen/GTA6 is only a broad analogy; no algorithm, measured quality, cost or parity claim is verified. |
| Browser preview | Standard three.js rasterization. | Not evidence of browser hybrid ray tracing or hardware ray queries. |
| Native preview | Standalone ThreeRT client, “Open in ThreeRT”, supported device. | No device/OS/GPU matrix, build or reproduced runtime is available. |
| Native game shipping | Start with game template → enable HybridRenderer for native desktop build → standalone game under your own name. | No template, build command, packaging format or shipping result is supplied. |
| Demo | EdinburghRT: Edinburgh’s Royal Mile / Old Town; walking, weather changes, afternoon to night. | No media or runnable artifact inspected. |
| Distribution | Fully open source under MIT, including client and renderer; GitHub and Integration FAQ shortlinks. | Availability and licence text unverified; destinations not resolved. |
| Native extension | Hardware ray queries already exposed through native WebGPU runtime, says creator. | Does not establish browser-standard support. WebGPU bindless proposal prototyping is only a suggestion. |

All table entries are source-described and unverified. Renderer-level lighting can be evaluated for consistency after environmental changes, separately from per-scene custom-shader art direction. Jeffrey Castellano’s challenge remains relevant: the creator expressly says custom shaders are great and acknowledges Three.js/WebView custom shaders, post-processing and careful color grading. The “6.3 Astra” hand-tuned-color claim is an anecdote, not a verified model identity, capability comparison or blanket shader limitation. ^[raw/articles/thread-ThreeRT3D-2134642529807303011.md]

## Evidence boundary

The frozen export contains eleven posts; the selected complete bodies below preserve all six creator posts, the custom-shader critic and the bindless technical reply. Generic praise posts 5, 7 and 9 remain in immutable raw. Metadata counts are source snapshot labels, not recalculated measurements. No code, prompts, shader source, parameters, asset formats, timing/FPS/memory/quality tests, supported-device list or independently verified release is supplied. Links are literal evidence tokens, not inspected destinations. ^[raw/articles/thread-ThreeRT3D-2134642529807303011.md]

The account/client and renderer warrant separate central entities; EdinburghRT is a named demo recorded within those entities and this concept, not evidence for an independently described product. [[web-photorealism-camera-and-lighting]] is related quality context only. Do not import another source’s SDF, Blender, TSL, Node.js, Playwright, agent harness or generated-asset stack.

## Complete local creator, technical and critical bodies

Each block is mechanically extracted from the local source, excluding only trailing newline separators; post numbers, authors and source metadata resolve to the raw export. Claims and URLs inside quotations remain unverified. ^[raw/articles/thread-ThreeRT3D-2134642529807303011.md]

### Post 1 — ThreeRT (@ThreeRT3D)

```text
Introducing ThreeRT HybridRenderer for @threejs.

We wanted cinematic lighting from scenes most AI models can build with standard materials, without relying on a frontier model for custom shaders.

It’s an add-on for WebGPURenderer. Keep your game code as is! Try demo now 👇 https://t.co/eJXitZr3wi
```

### Post 2 — ThreeRT (@ThreeRT3D)

```text
How does it work?

HybridRenderer combines rasterization with hardware ray tracing, following the same broad rendering approach used in UE5 Lumen and GTA6.

Three.js r187’s WebGPURenderer still draws the scene, while ThreeRT uses the GPU’s ray-tracing hardware to compute dynamic global illumination, reflections and shadows.

Three.js can already produce incredible results in a WebView with custom shaders, post-processing and careful color grading. But we deliberately kept our setup simple because we wanted that quality to come from the renderer itself, across different scenes.

As a playable demo, EdinburghRT is an interactive recreation of Edinburgh’s Royal Mile. Walk through the Old Town, change the weather and watch the lighting evolve from afternoon to night:

https://t.co/dZXCt28EKE
```

### Post 3 — ThreeRT (@ThreeRT3D)

```text
The browser preview uses standard three.js rasterization. To experience hybrid ray tracing, download our standalone ThreeRT client and select “Open in ThreeRT” on a supported device.

You can also build your own native game entirely in three.js.

Start with our game template, enable HybridRenderer for your native desktop build, and ship a standalone game with cinematic lighting under your own name.

ThreeRT is fully open source under the MIT license, including the client and renderer.

GitHub:

https://t.co/fh6OuLS6jZ

Integration FAQ

https://t.co/1unacHdAcS
```

### Post 4 — Jeffrey Castellano (@CastellanoWorks)

```text
@ThreeRT3D @threejs How are custom shaders worse than what you’re suggesting?
```

### Post 6 — ThreeRT (@ThreeRT3D)

```text
@VeeraTechinfo Thanks! Feedback welcome!
```

### Post 8 — ThreeRT (@ThreeRT3D)

```text
Custom shaders are great! But we often see 6.3 Astra hand-tuning colors to fake lighting in individual shaders. It can look amazing until you change the environment. Game engines have spent decades solving this problem for human artists, and we think agents deserve the same tools.
```

### Post 10 — Brandyn Johnson (@BrandynShips)

```text
@ThreeRT3D @threejs Now if we can get bindless through web standards we can really cook 🔥🔥🔥🔥
```

### Post 11 — ThreeRT (@ThreeRT3D)

```text
@BrandynShips @threejs Absolutely 🔥 We already expose hardware ray queries through our native WebGPU runtime. Maybe we should prototype the WebGPU bindless proposal there too while we wait for browser support 👀
```

## Related

- [[threert]] — account, client/runtime and demo attribution.
- [[threert-hybridrenderer]] — named renderer add-on.
- [[web-photorealism-camera-and-lighting]] — adjacent quality evidence, not a shared implementation.
