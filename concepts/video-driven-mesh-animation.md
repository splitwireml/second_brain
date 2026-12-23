---
title: "Video-driven mesh animation"
created: 2026-12-23
updated: 2026-12-23
type: concept
tags: [3d, 3d-animation, video, computer-vision]
sources: [raw/articles/thread-victormustar-2134961438733005021.md]
---

# Video-driven mesh animation

## Scope and input contracts

This bounded concept records video as the motion/reference input for an animated 3D mesh, distinct from generating only a rendered video. The current evidence is [[victormustar]]'s December 21, 2026 [[actionmeshv2]] announcement, not a tested implementation or a general guarantee. The author attributes the release to Meta on [[huggingface]]; that release claim remains unverified. ^[raw/articles/thread-victormustar-2134961438733005021.md]

| Source-described route | Input | Claimed output or invariant | Evidence boundary |
|---|---|---|---|
| Video to animated mesh | Video | Animated 3D mesh that opens directly in Blender | No mesh file, format, importer, Blender version or inspected result |
| Animate an existing model | User's own 3D model plus reference video | Animation retaining original topology, UVs and textures | No retargeting/deformation method, rig requirement, correspondence contract or preservation test |

The first route claims an animated-mesh output; the second starts from an existing asset and adds an explicit preservation claim. The post does not establish whether the first route reconstructs source geometry, how either route represents motion, or whether either needs a skeleton. [[3d-vision]] supplies the wider representation/reconstruction context, while [[blender]] is only the named downstream opening target here. No bpy/Cycles/MCP, generated-asset, pose-correction or multi-agent pipeline from neighboring sources is imported. ^[raw/articles/thread-victormustar-2134961438733005021.md]

## Complete local source post

The following post body is mechanically extracted from the frozen local export and retained without rewriting; its claims and shortened URL are evidence, not a verified release or followed destination. ^[raw/articles/thread-victormustar-2134961438733005021.md]

```text
Meta just released ActionMeshV2 on Hugging Face 🔥

It turns videos into animated 3D meshes you can open directly in Blender.

(You can also bring your own 3D model and animate it using a reference video, keeping its original topology, UVs and textures 🔥) https://t.co/xy4chdDX3M

```

## Open verification questions

The local post supplies no release artifact, model card, repository, installation or API/CLI instructions, architecture, licence, runtime constraints, supported input/output formats, measured quality or latency, Blender compatibility matrix, or test of unchanged topology/UVs/textures. The shortened link was not resolved and media was not inspected; none of those missing details is inferred from other wiki sources. ^[raw/articles/thread-victormustar-2134961438733005021.md]
