---
title: 3D Studio Prompt Pack 1–4
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, prompting, rendering]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Prompt Pack 1–4

Full prompts 1–4 preserve racing/polish, the clean-room custom renderer and walkable pool. Prompt 3 literally uses Three.js r185/WebGL 2 plus optional WebGPU, unlike the overview’s r187/WebGPU/TSL. Its 768 samples per texel, 5 diffuse bounces, native 4K/60 FPS-at-1080p Apple Silicon requirements and twenty-second trailer are requested targets, not measured outputs.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].

## Complete local prompt-pack fragment

# 12 prompts for Blender, Unreal and Three.js scenes

The first six are real, from the builders above. The rest are mine, built from what worked for them.

1 · Open-world racing, prompt one of two

```python
Build a photorealistic AAA open-world racing game inspired by Forza
Horizon, using Blender, Three.js and WebGPU. Create a densely detailed
Japanese metropolis with realistic architecture, animated crowds, dynamic
traffic, Japanese storefronts, and fully modeled, drivable sports cars.
Implement realistic vehicle physics, drifting, suspension, collisions,
engine audio, racing AI, dynamic weather, wet asphalt, physically accurate
reflections, volumetric clouds, cinematic lighting, and rain particles.
Include a smooth third-person chase camera, minimap, speedometer, racing
objectives, and free-roam exploration. Prioritize breathtaking visual
fidelity, immersive environmental detail, responsive controls, and smooth
60+ FPS performance. Build everything from scratch without external assets,
and continuously test and refine until it looks and feels like a genuine
AAA racing game.
```

2 · The polish pass, prompt two of two

```python
Perform an extensive AAA-quality polishing pass. Replace every placeholder
with highly detailed, custom-built Blender models, including vehicles,
animated characters, buildings, and environmental props.

Transform the world into a breathtaking dystopian cyberpunk metropolis where
advanced technology merges seamlessly with lush nature. Introduce massive
robotic dragons flying above the city, autonomous robots, wildlife,
waterfalls, rivers, dense vegetation, and spectacular natural landscapes.

Leverage the most sophisticated capabilities of Blender, Three.js, WebGPU,
procedural generation, PBR materials, volumetric effects, advanced lighting,
reflections, physics, and animation.

Build everything from scratch without external assets. Take as much time as
necessary, even several hours, continuously testing, iterating, and refining
every detail. Prioritize photorealism, environmental density, immersion,
cinematic visual fidelity, and smooth performance. Do not settle for
shortcuts or unfinished placeholders.
```

3 · Custom engine with a C++ path tracer

```python
Build a photorealistic, playable first-person browser experience from
scratch in an empty repository. Work entirely clean-room, without inspecting
other projects.

## Art Direction
Create a hauntingly beautiful, abandoned railway terminal reclaimed by
nature years after humanity disappeared. Capture the loneliness of I Am
Legend. Golden morning sunlight through broken glass, overgrown vegetation,
rusted trains, wet surfaces, suspended dust and subtle traces of former
human life. Prioritize photographic realism, environmental storytelling and
cinematic composition from every walkable angle.

## Technical Architecture
- Three.js r185 and WebGL 2 as the foundation for a custom rendering engine.
- Seeded procedural geometry, spatial batching, collision and worker-based
  debris distribution.
- Original image-generated photorealistic textures, custom GLSL materials,
  micro-normals, roughness, weathering and wetness.
- Implement a custom offline C++ path tracer with BVH acceleration, 768
  samples per texel and 5 diffuse bounces. Generate irradiance lightmaps and
  directional volumetric probes from the same scene definition used by the
  renderer.
- Combine baked GI with real-time sunlight, filtered soft shadows, SSAO,
  ray-marched volumetric lighting and planar reflections.
- Temporal accumulation, adaptive exposure, bloom, cinematic color grading
  and optional WebGPU HDR output.
- Physically grounded first-person movement with subtle bodycam inertia,
  head motion and lens distortion.

## Production
Generate an original visual target first. Build the environment in modular
layers, capture actual gameplay at eye height, compare against the target
and iterate aggressively. Target native 4K rendering and 60 FPS at 1080p on
Apple Silicon. Measure real performance. Deliver a clean, documented
repository with reproducible lighting and asset pipelines, offline tests and
a 20-second cinematic 4K gameplay trailer. No pre-rendered backgrounds, fake
gameplay or flashlight-dependent lighting. Let the world itself be the
spectacle.
```

[Embedded Tweet: https://x.com/i/status/2131820088084906209]

4 · The walkable pool that started it

```python
Build me the most photorealistic first-person experience you can get
running in a browser. I want to see how far we can push a custom global
illumination system with HDR in a custom made engine that run in the
browser.

I'm imagining an abandoned municipal swimming pool. It's been empty for
years. Broken tiles, graffiti, a little water left in the deep end, traces
of people who've been living there. It's filthy. But outside it's a
beautiful sunny day, late in the afternoon. Low sunlight comes through the
broken windows and holes in the roof. I want to see it hit the wet tiles
and light up a wall the sun never touches.

I want to feel like I'm walking through this place with a body camera. Let
me walk right up to things, look down at my feet and turn around. The view
back into the room should be just as convincing as the opening shot.

Study real photos for scale, materials and light. Build the scene in code.
Work out what you can bake ahead of time and what needs to react as I move.

Start with one room. Give me a local link as soon as I can walk around.
```

