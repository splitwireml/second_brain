---
title: Blender
created: 2026-05-31
updated: 2026-12-16
type: entity
tags: [3d, computer-vision, open-source, rendering, software]
sources: [raw/articles/thread-TokenGremlin-2132062028676112460.md, raw/articles/xarticle-how-to-make-realistic-3d-scenes-with-gpt-63-astra--2132481408660623437.md]
---

# Blender

Open-source 3D creation suite — modeling, animation, rendering, compositing. Used in AI image→3D pipelines like [[3dgs]] and [[3d-vision]].

## Related Concepts

- [[3dgs]] — 3D Gaussian splatting
- [[3d-vision]] — 3D computer vision
- [[computer-vision]] — CV more broadly
- open-source — Blender as OSS software

## Source-claimed procedural game-asset generation

[[tokengremlin]] claims GPT-6.3 Astra wrote Python scripts generating 10 original Blender projects for a Forza Horizon-inspired racer, followed by a cyberpunk/nature polish pass. Claimed playable cars exceed 112,000 triangles, with interiors, working mirrors and steering-following driver-arm inverse kinematics. The prompts name custom Blender vehicles, animated characters, buildings and environmental props, then Three.js/WebGPU browser delivery with zero external assets. These are creator claims, not inspected Blender files or tested capabilities. [[browser-racing-game-build-prompts]] retains exact prompts and the claimed 9.99 MB HTML/120 Hz handoff; scripts, Blender/Python versions, asset/export formats and packaging details are unprovided. [[playable-web-game-brief]] links the full concept; [[browser-game-effort-and-reproduction]] separates unanswered real-Blender/interface/skills questions and third-party geometry/cost anecdotes. Sculta suggestions and unrelated repository palettes are not part of the established implementation. ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]

## Source-described cathedral geometry and lighting bakes

In [[teddyaisi]]’s separate cinematic-scene article, Blender Python scripts generate the overgrown Gothic cathedral’s heavy carved masonry and path-traced indirect-light bakes, followed by Three.js for the final 4K camera pass. Blender CLI is optional in a Node.js + Playwright (Chromium with WebGPU enabled) + FFmpeg wrapper; the other three scenes are described as pure Three.js/WebGPU/TSL without Blender. [[procedural-3d-render-inspect-loop]] retains the original handoff and complete setup prose; [[procedural-3d-scene-direction-prompts]] keeps the full 60-second/40-meter-vault cathedral brief and stone-pier refinement prompt. No Blender commands, version, project path, asset format, bake settings or runnable code are provided. This is not the racing source’s ten-project asset pipeline and no export contract is inferred between them. Model identity, footage quality and availability remain source claims. ^[raw/articles/xarticle-how-to-make-realistic-3d-scenes-with-gpt-63-astra--2132481408660623437.md]
