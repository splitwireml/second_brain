---
title: "Agent-Native 3D Engines"
created: "2026-12-20"
updated: 2026-12-30
type: "concept"
tags: ["3d", "rendering", "agent", "ai-agent", "agent-tool", "architecture", "comparison", "benchmark"]
sources: ["raw/articles/thread-bndrw88-2134160684900602063.md", "raw/articles/thread-mansfieldrv6-2135269901132509199.md", "raw/articles/thread-MohammedAshraf-2136887838734262741.md", "raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md"]
---

# Agent-Native 3D Engines

## Reusable design distinction

An agent-native 3D engine is a source-framed engine intended for scripted agent operation rather than primarily human GUI use. The transferable evaluation is **construction throughput + memory/file footprint + scene completeness**, not “small file” alone. This is a bounded synthesis of [[bndrw88]]'s December 19, 2026 [[bob-3d-engine]] announcement, not a verified interface specification or established ranking. [[agent-native-apps]] supplies the broader category; [[blender]] is the thread's full-suite comparison target.

The thread frames a fast-versus-complete tradeoff: Sculta (formerly Forma) is described as small and fast but unable to light or render a scene; Blender is described as doing everything but being large/slower; Bob is claimed to combine scripted modeling, lights and path-traced rendering in one compact file. These are creator claims about specific unspecified implementations, not universal current capability facts.

## Bounded comparison contract

| Dimension | Complete source claim | Limit on the conclusion |
|---|---|---|
| Packaging | Bob is `1.35mb` in post 1; post 3 says one `1.35 MB` file; Blender is `149 MB` | Preserve both spellings. Bytes/bits, compression, dependencies and what the Blender size includes are unspecified. A single file is not proof of a self-contained runtime. |
| Blender construction | Builds “the same 3D parts” **189x faster**, with **98x less memory**, from a file **110x smaller**; post 3 calls Blender **189x slower** | Applies to claimed scripted modeling/part building, not an observed general workload or path-tracing benchmark. No absolute time/memory or raw measurements are given. |
| Sculta construction and footprint | Sculta **(formerly Forma)** is beaten by **1.8x on speed**, **2.6x on memory**, **3x on size**; post 3 repeats **1.8x faster than Sculta** | Renaming and ratios are attributed; no Sculta version, absolute size/memory or task implementation is supplied. |
| Lighting/rendering | Bob adds **lights and path-traced rendering** that Sculta allegedly lacks; “building and rendering lit scenes from one 1.35 MB file” | Capability claim, not supplied scene/render evidence, demonstrated quality, complete feature parity or measured render latency. |
| Implementation | “Written in Anthropic’s Rattle.” | Preserve the source name and attribution without inventing a language, framework, model/runtime, implementation or Anthropic relationship. |
| Distribution | “Try it here! Contributions are welcome.” plus `#ibmbob` and a shortened link | No destination was resolved; contribution invitation/hashtag prove neither repository identity, company affiliation nor an open-source licence. |

**Interpretive evaluation contract, not a recovered tutorial:** separate geometry/part-building time from rendering time; compare like-for-like scene content and quality; define the file-size/dependency scope and memory measurement; record exact engine versions, scripts, hardware/OS, timing boundaries, repeated runs and resulting artifacts before treating a ratio as reproducible. All those benchmark details are unavailable in this local thread. No test was run and none of its comparisons was independently verified.

No prompts, commands, configuration, installation steps, source code, output file formats, model/version, API/CLI/MCP tool surface or agent handoff are specified. The “same 3D parts” are not enumerated. The third post's combined building/rendering phrasing does not establish that the **1.8x** or **189x** ratios measure end-to-end lit-scene rendering. The numerical claims are retained, not reconciled by arithmetic or promoted to present-day recommendations.

Keep Bob's source separate from adjacent Blender/Python, Three.js/WebGPU/TSL, Rust/Talos, browser-game and studio stacks. The opening “We just killed Blender” is promotional rhetoric; it does not establish replacement of Blender's complete workflow.

## Complete local creator bodies

These four blocks are mechanically extracted from the frozen export, including internal newlines, spelling, hashtags, shortlinks and trailing spaces; only trailing newline separators are removed. Shortlinks are preserved source text, not resolved or independently inspected evidence.

### 1. Andrew (@bndrw88)

```text
We just killed Blender.

Meet Bob. A 1.35mb 3D engine for Agents that's faster than Blender and Sculta at scripted modeling.

Written in Anthropic’s Rattle.

🧵(1/4) https://t.co/9UPO2XQVFx
```

### 2. Andrew (@bndrw88)

```text
Our implementation of the engine builds the same 3D parts as Blender 189x faster with 98x less memory, from a file 110x smaller. 

It beats Sculta (formerly Forma) by 1.8x on speed, 2.6x on memory and 3x on size, and it adds lights and path-traced rendering that Sculta doesn't have.

🧵 (2/4)
```

### 3. Andrew (@bndrw88)

```text
Most 3D tooling makes agents choose between fast and complete. 

Sculta is small and fast but can't light or render a scene. 

Blender does everything but is 149 MB and 189x slower. 

Our implementation does both, building and rendering lit scenes from one 1.35 MB file, 1.8x faster than Sculta.

🧵 (3/4)
```

### 4. Andrew (@bndrw88)

```text
Try it here! Contributions are welcome.

https://t.co/pYPwiM77PR
#ibmbob 

🧵 (4/4)
```


## Agent-authored game physics, release and accessibility evidence

The December 22, 2026 [[nick-smith]] / [[ilya-pion]] [[ashen-engine]] thread adds **physical behavior + asset-generation responsibility + release granularity + authoring effort/support evidence** to this evaluation frame. Its Ashen Engine, Ashen Core, Opus 5.6, Claude and Astra names and capabilities remain source-attributed archival claims. Bob's construction/footprint claims above and this game demo are different source workloads, not comparable benchmarks. ^[raw/articles/thread-mansfieldrv6-2135269901132509199.md]

[[agent-game-physics-and-asset-evidence]] preserves full substantive creator/Ilya and reader bodies: differential lock, suspension, weight consistency, planted-versus-floating feel, breaking glass/bending metal, all-code / No 3js / No ThreeJS, guided-versus-unanswered model/texture generation, box-car criticism and the absent driver question. Physical plausibility, visual geometry and automatic asset generation are separate acceptance criteria; the local export supplies no implementation or inspected game. ^[raw/articles/thread-mansfieldrv6-2135269901132509199.md]

[[agent-engine-release-and-accessibility]] preserves release, effort and onboarding bodies. **Ashen Core/repo: December 22, 2026, 4.00pm GMT** is distinct from a later reply saying glass/metal features are **a few days out**. **One night** versus **45 minutes** is unresolved; **without a GPU / regular Laptop / $100k of GPUs** is not a hardware benchmark. Guided Astra is not an answered Opus modeling/texturing contract. The absent **5 minute** YouTube texture tutorial, exact **“YouTube fastest hat and leather case”** wording and **Mac/Claude support on the 'forks' page** remain bounded offers/support claims. ^[raw/articles/thread-mansfieldrv6-2135269901132509199.md]

Do not infer current product releases, model identities, commands, renderer architecture, local model compute or an integrated adjacent Blender/Three.js/studio stack. The two domain supplements preserve complete technical/critical/numeric bodies without creating a duplicate per-post engine concept. ^[raw/articles/thread-mansfieldrv6-2135269901132509199.md]

## Prompted creatures: independent Astra 6.3 engine claim (December 26, 2026)

[[mohamed-ashraf]] describes an unnamed engine built with literal `Astra 6.3` for his game: prompt a creature, with rigging and animation claimed by default, using `pure @threejs no premade models`. This adds **creature generation + rig/animation readiness + visual-detail evidence** to this evaluation frame; it is not Bob, Ashen, Tushar's character project or Avetis's editor, and does not establish a general agent API. ^[raw/articles/thread-MohammedAshraf-2136887838734262741.md]

| Source posts | Preserved distinction | Evidence boundary |
|---|---|---|
| 1 | Astra 6.3 build attribution; fully rigged and animated by default; pure @threejs, no premade models; open source “soon” | Unverified creator claims; no model client, prompts, code, rig/topology, animation inventory or licence supplied. Future release promise is not a released repository. |
| 2 | Creator's snow-leopard fur reaction | No inspected fur geometry/shader, simulation, realism metric or rendered media. |
| 3–5 | Dragon and tiny praying mantis claimed to use the same engine; dragon `Fly` tease; fish support | No inspected species/scale generality, flight control, motion quality, locomotion system or fish artifact. `Fly` is literal UI/action wording, not an established API. |
| 6 | Request to @thsottiaux for future `GPT Ada` early access | Aspirational future model use, not the model used to build this engine, granted access, a confirmed integration or an upgrade result. |

All six bodies below are mechanically extracted from the local export, preserving spelling, `&amp;`, internal newlines and unresolved links. All capability, quality, model/version and release claims remain source-attributed and unverified. Linked media, code and release artifacts are unavailable locally; no destination was opened or source command executed. No Blender, WebGPU/TSL, asset generator, MCP, export format, hardware, latency or adjacent studio stack is inferred. [[procedural-character-rigging-and-quality]] supplies related acceptance questions, not test results for this engine. ^[raw/articles/thread-MohammedAshraf-2136887838734262741.md]

### 1. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887838734262741 — Sat Dec 26 18:12:16 +0000 2026
```text
ladies and gentlemen, allow me to blow your minds!!

built this little engine with Astra 6.3 for my game

prompt a creature, fully rigged &amp; animated by default

pure @threejs no premade models xD

I'll open source it soon https://t.co/kap3mIIyMh
```

### 2. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887842618089503 — Sat Dec 26 18:12:17 +0000 2026
```text
still can't get over the fur on this snow leopard https://t.co/QwHdqoSggS
```

### 3. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887846640488759 — Sat Dec 26 18:12:18 +0000 2026
```text
from a dragon to a tiny praying mantis, same little engine https://t.co/fgVpEhghik
```

### 4. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887850264375386 — Sat Dec 26 18:12:19 +0000 2026
```text
of course i had to make a dragon lol. wait until i hit Fly https://t.co/nBElPdaSDo
```

### 5. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887854043398367 — Sat Dec 26 18:12:20 +0000 2026
```text
and yes, it does fish too lol https://t.co/x7KiKoZFUF
```

### 6. Mohamed Ashraf (@MohammedAshraf)
https://x.com/MohammedAshraf/status/2136887856752923046 — Sat Dec 26 18:12:21 +0000 2026
```text
@thsottiaux can't wait to push this engine even further with GPT Ada.. any chance i can prompt my way into early access? 👀
```

## Angelo: manual-first suite with agent interfaces, not an inferred agent-native engine

[[jack-vinijtrongjit]] announces [[angelo]] 4.0, described as built on Blender 5.3.1 and fully usable manually, with optional own-plan/API/local-model AI. It therefore differs from Bob's or Ashen's engine positioning above. [[3d-scene-generation]] retains complete discipline-studio sections; [[procedural-character-rigging-and-quality]] retains human/avatar/capture/rigging contracts. No adjacent benchmark, renderer, model or studio stack transfers to Angelo. ^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

**Execution contract:** existing .blend scenes → Compact .blend Optimizer or reversible .angelo scene/workspace archives; angelo-lite claims zero-Blender conversion. C++ modifier-explosion guards, CPU Subsurf, million-quad Edit Mode entry and 100K-splat color baking are distinct claimed performance scopes; Metal/CUDA/OptiX acceleration is not evidence of identical backend coverage for every studio. Preserve up to 2.5× and 12.5× without importing Bob's ratios. Hardware, baseline/version, workload, time boundaries, reversibility tests and archive contents are unspecified. Unified cross-platform Headless MCP & CLI are advertised interfaces, not supplied commands, schemas or tested integrations. ^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

The exact bundled Codex 0.180.0 / extra-high thinking parenthetical below is retained without correction: the source does not explain the relationship among Gemini 4 Neon, OpenCode v2, Claude Code, Antigravity, Kimi, Qwen, MiniMax and DeepSeek. Do not infer shared compatibility, installability, provider routing, model identity or extra-high settings for each name. The 106-studio inventory, release, GPL-2.0 and capability/benchmark claims remain unverified; no code, launch film or linked artifact was inspected or executed. ^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

### Exact source section: Core Performance, Compact Archives & Unified AI/MCP

```text
Core Performance, Compact Archives & Unified AI/MCP
• Compact .blend Optimizer & ultra-compact reversible .angelo scene/workspace archives (zero-Blender angelo-lite conversion)
• Massive-scene C++ modifier explosion guards, up to 2.5× faster million-quad Edit Mode entry, faster CPU Subsurf, 12.5× faster 100K splat color baking & Metal/CUDA/OptiX acceleration
• Unified cross-platform Headless MCP & CLI, bundled Codex 0.180.0 (extra-high thinking on Gemini 4 Neon, OpenCode v2, Claude Code, Antigravity, Kimi, Qwen, MiniMax, DeepSeek) & 106 built-in studios

```

^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

