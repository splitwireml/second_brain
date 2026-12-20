---
title: "Bob (source-described 3D engine for agents)"
created: "2026-12-20"
updated: "2026-12-20"
type: "entity"
tags: ["product", "tools", "3d", "rendering", "agent-tool", "performance"]
sources: ["raw/articles/thread-bndrw88-2134160684900602063.md"]
---

# Bob (3D engine for agents)

## Local product identity

[[bndrw88]] introduces **Bob** on December 19, 2026 as a compact 3D engine for agents focused on scripted modeling and lit-scene construction/rendering. This entity names the product as described in that thread only: no resolved product site, repository, package, owner, licence, release/version or runnable implementation is available. Do not conflate it with another product named Bob or infer IBM affiliation from `#ibmbob`.

The source says **“Written in Anthropic’s Rattle.”** That spelling and affiliation remain attributed; no language, framework, runtime, compiler, model identity or Anthropic endorsement was verified or inferred.

## Source-claimed comparisons

| Dimension | Bob versus Blender | Bob versus Sculta (formerly Forma) |
|---|---|---|
| Scripted modeling/building the same 3D parts | **189x faster**; the later post says Blender is **189x slower** | **1.8x** speed advantage; later repeated as **1.8x faster than Sculta** |
| Memory | **98x less memory** | **2.6x** memory advantage |
| File size | Bob **1.35mb** / one **1.35 MB** file, **110x smaller**; Blender described as **149 MB** | **3x** size advantage; no absolute Sculta size given |
| Scene completeness | Blender “does everything”; Bob claims building and rendering lit scenes from its single file | Bob claims lights and **path-traced rendering** that Sculta lacks; Sculta described as small/fast but unable to light or render a scene |

Ratios are Andrew's claims, not measured results. Preserve **1.35mb** and **1.35 MB** as distinct literal source spellings; the thread does not define bytes versus bits, compressed/uncompressed packaging or what the **149 MB** Blender figure includes. No recomputed ratio is substituted for the claimed **110x**. Speed claims do not establish path-tracing speed, output quality or full-suite feature parity.

## Access and evidence boundary

The fourth post says “Try it here! Contributions are welcome.” and includes `#ibmbob`; its complete literal body, both shortened links and all three earlier bodies are in [[agent-native-3d-engines]]. No link was resolved and no repository, download, source code, usage prompt/command, API/CLI/MCP integration, OS/hardware support, scene/asset format or benchmark procedure was supplied locally. Contributions welcome does not prove an open-source licence.

[[blender]] is the existing comparison-target entity, not a demonstrated integration. [[agent-native-apps]] gives broader agent-facing product context, not evidence of Bob's interface. Do not import Three.js/WebGPU/TSL, Blender bpy/Cycles/MCP, Rust, Talos, a browser runtime or adjacent studio toolchains into Bob.
