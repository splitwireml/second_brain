---
title: Blender
created: 2026-05-31
updated: 2026-12-24
type: entity
tags: [3d, computer-vision, open-source, rendering, software]
sources: ["raw/articles/thread-TokenGremlin-2132062028676112460.md", "raw/articles/xarticle-how-to-make-realistic-3d-scenes-with-gpt-63-astra--2132481408660623437.md", "raw/articles/thread-0xMovez-2133949526553567667.md", "raw/articles/thread-semichenkko-2134072345975513316.md", "raw/articles/thread-bndrw88-2134160684900602063.md", "raw/articles/thread-yukangchen_-2135055694537884013.md", "raw/articles/thread-yukangchen_-2135230289526083628.md", "raw/articles/thread-KevinVaghasiya5-2135227113561284694.md"]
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

## Movez’s separate 5.2/MCP studio and asset contracts

[[0xmovez]]’s December 18 course names Blender 5.2 LTS, bpy scripts/MCP, get_scene_info and execute_blender_code. Live Python execution carries save-before-long-run and BLENDER_MCP_SAFE_MODE=1 cautions; install routes remain archived/unexecuted in [[3d-studio-local-setup-and-skills]]. [[3d-studio-blender-and-generated-asset-handoffs]] preserves complete layer-script, three-view/960px Eevee, clay/wire/final, four-hour, GLB-to-Three.js and Cycles-film contracts, plus the loop-count/duration mismatch and paid supplier approvals. This does not amend the unspecified versions/formats in the earlier TokenGremlin or Teddy sources. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

[[astra-3d-studio]] describes a Cycles-to-GLB field-lens study and optional Blender support without requiring generated assets; its broader course separately describes fal reference → Tripo H3.5 168,518-triangle study → Blender 26 mesh objects → Unreal 5.9 flight, Seedream → Tripo props, and Higgsfield generate_3d/Scene Builder 3D/.blend cleanup. These are source claims, not inspected assets. [[3d-studio-custom-cpp-film-renderers]] keeps the engine-free C++ route separate; creator replies clarify Blender/C++ plus Unreal use, not a demonstrated all-in-one integration. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

## Semichenko’s separate walking-simulator prompt

[[semichenkko]]’s December 18, 2026 prompt explicitly requests Blender Python (`bpy`), Cycles rendering, detailed 3D models and high-resolution PBR materials from Poly Haven for a rainy nighttime Koenji-inspired Japanese street. [[procedural-3d-scene-direction-prompts]] mechanically preserves the complete brief: first-person movement, a camera-reactive black cat, vending-machine selection/collection/can inspection/opening, wet-surface lighting, physics-based interactions, spatial audio, no visible hands and no HUD. These are requested features, not inspected Blender files or verified interactive output. ^[raw/articles/thread-semichenkko-2134072345975513316.md]

The substantive prompt survived a 120-second thread-expansion timeout; the full thread is unavailable. No Blender version, script, project path, asset identifier/download, Cycles settings, runtime/physics implementation or export contract is supplied. Do not import Movez’s 5.2/MCP/GLB workflow, TokenGremlin’s browser delivery or Teddy’s procedural-only constraint into this asset-backed brief. ^[raw/articles/thread-semichenkko-2134072345975513316.md]

## Andrew’s separate Bob comparison claim

[[bndrw88]]’s December 19, 2026 [[bob-3d-engine]] thread claims its implementation builds the same 3D parts as Blender **189x faster**, with **98x less memory**, from a file **110x smaller**. It describes Blender as **149 MB** and **189x slower**, while Bob is introduced as **1.35mb** and later one **1.35 MB** file that builds and renders lit scenes. Those spellings, size scopes and ratios are source claims, not verified Blender distribution sizes, a tested end-to-end render benchmark or proof that Bob replaces Blender’s full suite. ^[raw/articles/thread-bndrw88-2134160684900602063.md]

The same source claims Bob beats Sculta (formerly Forma) by **1.8x on speed**, **2.6x on memory**, **3x on size**, adding lights and path-traced rendering that Sculta allegedly lacks. “Written in Anthropic’s Rattle” remains unverified source attribution, not an inferred Blender integration. [[agent-native-3d-engines]] holds all four literal bodies and the comparison/evidence contract; linked artifacts, product identity, implementation, versions, hardware, scene scripts, memory/timing methods and render outputs are unavailable. No adjacent Blender bpy/Cycles/MCP, Three.js/WebGPU or Rust stack is imported. ^[raw/articles/thread-bndrw88-2134160684900602063.md]

## Yukang Chen's separate Blender 4.5 code-to-video demonstration

[[yukang-chen]] identifies Blender Cycles (Blender 4.5), fully procedural, for an unnamed [[nanolize]]/[[nano-skill]] agent harness; [[ai-animation-factory]] preserves the complete root and film-crew pipeline. The author specifies 3 shots, 360 frames, 3840 × 2160 at 24 fps with sound and 15 seconds, about 12.5 GPU-hours on one H100, and GPT-6.3-Astra. A reader's requested roughly five-minute loop is an idea, not a delivered long film. ^[raw/articles/thread-yukangchen_-2135055694537884013.md]

Keep the root's “bill stays small” tool rationale separate from the author's later “not pocket change” admission of hundreds of model sessions plus rendering. Another reply calls path-traced 4K expensive, chooses quality over speed, says rendering splits across GPUs with shorter wall clock, and proposes lower-resolution/fewer-sample drafts. Aggregate GPU-hours, one-H100 wording and multi-GPU wall-clock claims are retained, not silently reconciled into a measured deployment. No actual invoice, currency amount, sample count, GPU parallelism, elapsed timing, commands, project files, script language or render configuration is supplied. ^[raw/articles/thread-yukangchen_-2135055694537884013.md]

The film-code link, main-branch Christmas plan and reader cost/usage questions remain unverified. No video or repository content is available; do not import Blender 5.2/MCP, other sources' Python/GLB handoffs, or the author's separate later source. ^[raw/articles/thread-yukangchen_-2135055694537884013.md]

## Literal technical, duration and cost replies

The creator's statements and reader paraphrases below have different authorship and evidence status. ^[raw/articles/thread-yukangchen_-2135055694537884013.md]

### Post 19 — Kien Vo (@KienVowo)
```text
@yukangchen_ khá tốt, làm loop dài tầm 5 phút là đẹp
```

### Post 26 — Yukang Chen (@yukangchen_)
```text
@KienVowo Cảm ơn! This one is 15 seconds. A longer loop is a nice idea, we'll try it.
```

### Post 28 — Yukang Chen (@yukangchen_)
```text
A few answers to common questions:
• Renderer: Blender Cycles (Blender 4.5), fully procedural
• Length: 3 shots, 360 frames, 3840 × 2160 at 24 fps, with sound
• Render time: about 12.5 GPU-hours on one H100
• Model: GPT-6.3-Astra
• Code (for this video): https://t.co/OnXZxRPpkl

The full code-to-video agent harness lands on the main branch of https://t.co/qSeYqzU2Jz at Christmas. 🎄
```

### Post 51 — Levinson (@StephenMarkLevi)
```text
@yukangchen_ &gt;Dozens to hundreds of agents work together like a film crew.

Mucho expensive?
```

### Post 52 — Yukang Chen (@yukangchen_)
```text
@StephenMarkLevi Fair question. It's not pocket change: hundreds of model sessions, plus about 12.5 GPU-hours to render this film.
```

### Post 53 — Rahul Dahre (@RahulDahre)
```text
@yukangchen_ Wild that 100+ agents can ship a 360 frame 4K Cycles shot from one prompt with zero human edits, yet 12.5 H100 hours shows render compute is still the real wall.
```

### Post 55 — Yukang Chen (@yukangchen_)
```text
@RahulDahre Fair point. Path-traced 4K is expensive, and we chose quality over speed here. It does split across GPUs, so the wall-clock time is much shorter than 12.5 hours, and a draft at lower resolution or fewer samples would cost far less.
```

### Post 58 — KilladaManaFold (@Kilada_ManaFold)
```text
@yukangchen_ 😀✌️ can us tell us how much usasge?
```

## Separate December 22 Python-generated film and audio claim

[[yukang-chen]]’s later standalone post explicitly says everything seen and heard is generated by Python and rendered with Blender Cycles, with no outside textures, models or audio. The author claims the film code is up and the whole film can be rebuilt; [[ai-animation-factory]] mechanically preserves the complete post. This source does not specify Blender version, Python version, bpy/API, script/project paths, audio algorithm, render settings, commands or dependency/asset packaging. The earlier 4.5/H100/frame/cost statements remain solely attributed to the earlier thread, not new measurements here. ^[raw/articles/thread-yukangchen_-2135230289526083628.md]

The full code-to-video agent harness is still a promised main-branch release at Christmas (December 25, 2026), future on December 23; film-code availability is not full-harness availability. Thread expansion timed out after 120 seconds; continuation, linked repository, code, license, media, sound and rebuildability were not inspected or reproduced. This procedural no-outside-assets claim stays distinct from Semichenko’s Poly Haven prompt and Movez’s supplier/MCP contracts. ^[raw/articles/thread-yukangchen_-2135230289526083628.md]

## Kevin's separate architectural-design guide offer

[[kevin-vaghasiya5]]'s December 22, 2026 promotion assigns Blender only “photorealistic rendering”, with [[pascal-architectural-design]] for architectural design and Codex for automation. The advertised bundle is a free 18-page guide, 12 ready-to-use ChatGPT & Claude prompts and starter files. [[3d-scene-generation]] retains the complete literal post. ^[raw/articles/thread-KevinVaghasiya5-2135227113561284694.md]

Thread expansion timed out after 120 seconds; the guide, prompt texts, starter files, implementation, media and continuation are unavailable locally. No Blender version, Cycles/Eevee choice, bpy/MCP interface, command, project path, export format, render setting or Pascal-to-Blender handoff is supplied. These roles do not establish an executable pipeline or import another source's procedural, browser, agent or asset constraints. ^[raw/articles/thread-KevinVaghasiya5-2135227113561284694.md]
