---
title: Playable Web-Game Brief
created: 2026-07-30
updated: 2026-12-23
type: concept
tags: [workflow, web-development, ui-design, creative]
sources: ["raw/articles/thread-zeuuss_01-2081837342726214087.md", "raw/articles/thread-TokenGremlin-2132062028676112460.md", "raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md", "raw/articles/thread-guilippert_v4-2135185341304762722.md"]
related_entity: [[zeuuss-01]]
---

# Playable Web-Game Brief

A constraint-dense game-design and build brief for an instantly playable browser game. The source asks to “Build a playable web game” titled **Sands of the Lost Carpet**, explicitly original with no existing IP. It is a fast, stylized third-person / 2.5D endless flying-runner: the player rides a magic carpet, dodges obstacles, collects gold coins and gems, and races to escape a collapsing cavern and soar out over a desert oasis. Score = distance + coins; one run ends on 3 hits or a crash. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Controls and platform boundary

The controls are intended to stay simple on desktop + mobile:

- Left / Right (A-D or arrow keys, or tilt/drag on touch) — steer the carpet.
- Up / Down (W-S or swipe) — climb / dive.
- Space / tap — BOOST, a short speed burst limited by an energy meter.

The source does not specify the browser API, input library, framework, engine, renderer, or mobile-device test matrix. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Gameplay loop

- Auto-forward flight at steady speed.
- Inside the cavern, weave around falling rocks, stone pillars, and molten bursts.
- Collect floating gold coins for score and rare blue gems for a bonus + boost refill.
- After ~30 seconds, burst through a giant beast-mouth cave into a bright oasis.
- In the oasis, obstacles change to palm trees, waterfalls, and city spires.
- Difficulty ramps through faster speed and denser obstacles over time.

The requested run boundary is 3 hits or a crash; the brief does not specify collision tolerances, spawn algorithms, level-seed behavior, pause handling, checkpointing, or a scoring-balance procedure. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Visual and character direction

The visual style is vibrant stylized-cartoon (“Pixar-meets-Fortnite”), with a saturated gold-teal-magenta palette, warm sunset light, glowing bloom, and particle sparkles. The two environments are (1) a collapsing golden treasure cavern and (2) a lush oasis valley with a turquoise river, waterfalls, and a domed palace-city at sunset. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

The character is fully original: a young acrobat hero with a teal hood and vest, red sash, and tan trousers, riding an ornate patterned carpet with a small original critter companion clinging on. The source explicitly says “No Disney designs.” It does not specify a modeling, illustration, animation, asset-generation, or copyright-review toolchain. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## HUD, UI, and feedback

The HUD must show score top-right, a coin counter, a BOOST energy bar, 3 hit-point hearts top-left, and a distance meter. The UI must include a simple start screen with the title + “Tap to Fly,” a game-over screen with score + “Retry” button, rising difficulty, a coin pickup sound, and a boost whoosh. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Delivery constraints and evidence boundary

The requested outcome is “smooth, juicy, and instantly playable in the browser,” with original assets and characters only—no logos, no brand marks, and no real game titles. This is a source-provided design/build brief, not evidence that an implementation exists, runs, or passed QA. The source names no command, configuration, parameter beyond the gameplay/UI values above, file format, path, deployment host, audio pipeline, accessibility behavior, performance target, browser compatibility matrix, or testing/evaluation procedure; none is inferred here. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Racing/cyberpunk brief: richer artifact claims, still source-bounded

The December 13–14, 2026 [[tokengremlin]] thread extends this concept from the earlier magic-carpet design request to a claimed playable artifact. GPT-6.3 Astra is the source's model label, not a verified current product fact. Prompt 1 asks for a photorealistic AAA Forza Horizon-inspired Japanese open-world racer with architecture/storefronts/crowds/traffic, sports cars, drifting/suspension/collisions, engine audio/racing AI, wet asphalt/weather/reflections/clouds/rain, chase camera/minimap/speedometer/objectives/free roam and smooth 60+ FPS. Prompt 2 asks to replace placeholders with Blender assets and transform it into a cyberpunk/nature world with robotic dragons, autonomous robots, wildlife, waterfalls/rivers/vegetation/landscapes; it specifies PBR/procedural generation/volumetrics/lighting/physics/animation and permits several hours of iterative polish. Both prohibit external assets. This does not change the earlier source's separate no-existing-IP/no-real-game-title constraint. ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]

The creator claims two user prompts, 1 hour and 2 minutes, 3.6% of a $200 Pro quota; Python-generated 10 Blender projects; over 112,000 triangles per playable sports car with interiors/mirrors/driver-arm inverse kinematics; 120 Hz physics; procedural engine/rain/waterfall/train audio; J cinematic tour; one 9.99 MB HTML file using Three.js/WebGPU. The reusable distinction is brief → generated asset projects → browser artifact → runtime/gameplay evaluation: two user messages do not imply no agent iteration, and 60+ FPS is a request, not a measurement. [[browser-racing-game-build-prompts]] preserves complete creator prompts and all creator bodies. No source scripts/commands/file paths/version pins/export or packaging method are available. ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]

A third party claims exact counts of 112,946 and 112,498 triangles for two cars including 4 wheels and 1/120-second physics, yet questions whether the local-0:08 second prompt falls within a December-13-00:00-UTC quota screenshot; unresolved in the export. No conversion of quota share to API spend is justified. [[browser-game-effort-and-reproduction]] retains quota/reproduction/model/interface/effort/skills questions and contrary anecdotes; [[browser-game-interface-and-handoff-questions]] preserves complete setup, engine, release and multiplayer questions. [[browser-racing-game-runtime-and-gameplay]] retains laptop/mobile play reports, access failure, handling/audio/AI/objective criticisms and requested mechanics; [[browser-game-art-direction-and-comparisons]] keeps art-direction/template allegations, engine alternatives and speculative ports separate. Neither a source-claimed playable demo nor favorable anecdotes establish AAA completeness, compatibility or production readiness. No game, links or code were fetched/executed, and no Carrera/anstap toolchain is inferred. ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]

## Related

- [[zeuuss-01]] — source author and adjacent AI-assisted production workflows.
- [[ui-design]] — HUD, controls, interaction, and visual-direction context.
- [[website]] — broader browser/web presence concept.
- [[ai-website-production-loop]] — adjacent constraint-first web-production loop; this source does not specify that its tools or stages were used.

## Vocabulary-driven polish: Meta Alchemist, December 14, 2026

[[meta-alchemist]] argues that naming one specific game-development system, describing the player-visible change, protecting unrelated speed/score/art and comparing via an off toggle improves game-polish prompts. Claude, Cursor, Codex and Lovable are named as adjacent prompting tools, not an established implementation stack. These definitions are simplified source explanations, not verified engine documentation. ^[raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md]

The advertised 95 terms match the numbered glossary: 95 unique entries, #1–#95, each with one Don't prompt / Prompt instead pair. There is also one introductory worked pair, making 96 pairs across the complete body versus the advertised 95 pairs; the numbered-entry and whole-body scopes are kept separate. All 6 prompt stacks are present. The generic “Putting five together” description coexists with 6 bullet instructions in each of stacks 1 and 2, and 5 in each of stacks 3–6; nothing is silently repaired. The 24 clips/labs and free interactive Gaming Dictionary are advertised, not embedded or tested in this export. The 48-minute demo, 6,595 players, 26,649 hours, 56,767 matches and 280 Battle Passes are creator-reported history/results, not independently established metrics. ^[raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md]

### Domain supplements: complete definitions and prompts

- [[game-glossary-movement-and-input]] — Movement vocabulary for ledge forgiveness, buffered inputs, asymmetric jumping, kinematic control, wall sliding, frame-independent damping and diagonal normalization; retains the complete Crisp Platformer stack.
- [[game-glossary-combat-and-feedback]] — Combat and feedback vocabulary retaining exact hitbox, state, invulnerability, anticipation, projectile, sound and impact definitions plus complete Juice and Fair Combat prompt stacks.
- [[game-glossary-world-ai-and-progression]] — World-building, enemy decision/pathing and progression definitions with complete prompts for grayboxing, terrain, navigation, procedural seeds, config tables, ECS/events, patrols, loot and XP.
- [[game-glossary-rendering-and-materials]] — Exact rendering/material/animation definitions and prompts for atlases, instancing, LOD, filtering, blending, fog, PBR, shadows, shaders, UVs and depth, plus the Instant-Beauty stack.
- [[game-glossary-camera-ui-and-space]] — Camera, interface and coordinate-space glossary preserving complete prompts for billboards, follow/look-ahead, easing/FOV, HUD, orthographic view, safe areas, axes, rotation and draw order.
- [[game-glossary-runtime-and-performance]] — Complete timing, collision and runtime-allocation definitions and prompts, retaining frame-pacing thresholds, pooling/spatial partitioning, CCD and the Smooth 60 FPS stack.
- [[game-glossary-multiplayer-and-netcode]] — Online-game glossary with complete authority, prediction, interpolation, rewind, rollback, rubber-banding, tick/compression and transport prompts plus the Smooth Multiplayer stack.

### Source introduction and three-step use instructions (verbatim)

# 95 Essential Game Dev Words Every Vibe Coder Should Know For  Better Prompting [FULL GUIDE]

95 Essential Game Dev Words Every Vibe Coder Should Know For  Better Prompting [FULL GUIDE]

If you wanna vibe code better games, you just gotta learn more words. 

So that you can more specifically direct your LLMs, and get better results.

This guide will help you with that.

[Embedded Tweet: https://x.com/i/status/2132279637657235527]

I vibe coded Vibe Vibers Battlegrounds (https://bg.vibevibe.fun) on a livestream. We had a playable demo in 48 minutes. Getting it to feel polished took much longer of course, and these words will help you especially when you wanna make your game better.

In season one of Vibe Vibers Battlegrounds, 6,595 players logged 26,649 hours across 56,767 matches. Players bought 280 Battle Passes.

[Embedded Tweet: https://x.com/i/status/2128090734196850787]

You only get there when a game feels right.

Most people who vibe code a game quickly find out that it's not polished and smooth enough.

Here is the trick: AI does not make stiff/unpolished games because it cannot code. But it skips the key nuances in many parts. What's missing after prompt is playing your game a lot, and the right keywords to polish it.

That is why I put this A to Z list together. They will help you a ton.

Also the 6 simple prompt stacks will combine certain game dev pipeline loops together, to take your game to the next level.

Make sure to save this article, as it will help you in every single game you vibe code pretty much.

Here is what's inside this guide:

- All 95 key game words (#1 to #95) from A to Z, in plain English.

- 95 simple Don't prompt / Prompt instead pairs you can copy for any game, any genre, and any AI tool.

- 24 short visual clips so you can see the before and after right away.

- 6 simple prompt stacks at the end to fix feel, combat, speed, and looks in one go.

## How to Use This Guide in 3 Simple Steps

You do not need to memorize all 95 words. Keep this page open next to Claude, Cursor, Codex, or Lovable.

When something feels off in your game, follow these 3 steps:

1. Name the one word. Pick the exact game word for the fix you want, like Coyote Time or Hitstop.

2. Say what the player sees or feels. Use plain words, like "a brief freeze on big hits" or "let me jump a split second late."

3. Keep the rest safe. Tell the AI not to change your speed, score, or art, and let you toggle the change off to compare.

Here is how that looks in practice:

> Don't prompt: "Make sword hits feel way better."

> Prompt instead: "Add a short Hitstop pause when a hit lands, plus a bright flash and sparks so each blow feels heavy."

Short. Clear. No math or engine jargon. It works in 2D, 3D, mobile, or browser games.

Now let us walk through all 95 words from A to Z.

### Source prompt-stack framing (verbatim)

## 6 Copy-Paste Prompt Stacks (Use in Any Game)

One keyword fixes one thing. Putting five together in one clear prompt makes an AI build feel like a real game on the first try.

Pick the stack that fits your game. Paste it in, play the result, and tweak from there.

### Source interactive-lab and live-game offer (verbatim)

## Play All 24 Interactive Labs Free

Reading a keyword is a great start. Playing with it makes it stick for good.

You can toggle Hitstop on and off yourself. You can race a slow screen against a fast screen with Delta Time. You can drag characters behind walls and watch Raycasts snap in real time.

We put the full 95-term interactive Gaming Dictionary online for free. It has an instant A to Z sidebar, category filters, all 24 live browser labs, and one-click Copy Prompt buttons on every card.

- Feel These Systems in a Live Game: Jump into a match of Vibe Vibers Battlegrounds at https://bg.vibevibe.fun. Play with the vibe vibers crew and feel every hitbox, camera, rim light, and netcode trick live in your browser.

Don't forget to bookmark this guide before your next builds.

Hope you build really dope games, good luck!

The live-game body destination is retained literally as source text; it was not opened. Embedded tweets, game/lab media, linked dictionary behavior, backend/security/latency claims and business metrics were not verified. No renderer, model version, engine, Blender/Python, Three.js/WebGPU or adjacent creator toolchain is inferred from this vocabulary guide. ^[raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md]


## Artifact-hosted game reactions: December 22, 2026

[[guilippert-v4]] reacts to an unnamed object running in a Claude artifact. [[artifact-game-runtime-and-hosting]] preserves the complete root, browser/HTML/CDN interpretations, no-stack mechanics/performance opinion, unspecified error, rough-demo criticism and Rafael’s separate future astra 6.3/opus 5.6 own-engine plan. Media, quoted context, game identity, framework and implementation remain unavailable; hosting is raised without an answer, and multiplayer/game-server behavior is unknown rather than established. This is not identified with any named game above. ^[raw/articles/thread-guilippert_v4-2135185341304762722.md]
