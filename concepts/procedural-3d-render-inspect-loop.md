---
title: "Procedural 3D Render\u2013Inspect Loop"
created: '2026-12-16'
updated: 2026-12-29
type: concept
tags: [3d, 3d-scene-generation, rendering, workflow, coding, video]
sources: [raw/articles/xarticle-how-to-make-realistic-3d-scenes-with-gpt-63-astra--2132481408660623437.md, raw/articles/thread-0xMovez-2133949526553567667.md, raw/articles/thread-thtbee_-2134001205936590962.md, raw/articles/thread-gznnk_-2136648780338618635.md, raw/articles/thread-Che0dan-2137065298943766818.md]
contradictions: [browser-racing-game-build-prompts]
---

# Procedural 3D Render–Inspect Loop

## Execution contract

A text-authored world lets the agent write, render across deterministic time `t`, inspect pixels, critique, fix and rerender; snapshot regression rollback precedes offline final export. Three pure Three.js/WebGPU/TSL scenes are distinct from the cathedral’s Blender Python masonry/indirect-light bake → Three.js 4K camera pass. This is not an imported-model, Gaussian-splatting or generative-footage workflow.

The reported harness is Node.js + Playwright (Chromium with WebGPU enabled) + FFmpeg, optionally Blender CLI. Ask the agent to create five or six timeline snapshots and an offline 4K frame-stepper; exact harness code is absent. On the author’s Apple Silicon Mac, export/audio mux reportedly occupies the final 30–45 minutes of a three-hour window. Dozens of shutter/aperture samples, deterministic object coordinates and scene-motion stereo/Doppler audio are claims, not measured implementation here.

The December 14, 2026 local article is the only evidence for this addition. Its `GPT-6.3 Astra`, `Gemini 4 Neon`, Codex ∞ / Persistent Mode, timing, availability and quality statements remain source-described, not independently verified current facts. No linked tweet, demo, local preview, artifact or model was fetched or tested. The source supplies setup prose, not install commands, CLI invocations, version pins, file paths, source code, exact sample counts, FPS, codec or export-container settings. No missing literals are invented.

## Related

- [[3d-scene-generation]] — existing scene-generation hub.
- [[procedural-3d-scene-direction-prompts]] — full physical briefs, time budgets, review and four camera examples.
- [[teddyaisi]] — attributed creator.
- [[blender]] — source-separated geometry/bake role.

## Complete source sections (mechanically preserved)

The following original introductory block and three production sections are copied from local source bytes without normalization. Embedded links are attribution only; the future eight/twelve-hour interactive-world statement is speculation, not a demonstrated result.


# How to Make Realistic 3D Scenes with GPT-6.3 Astra (A Crash Course)

How to Make Realistic 3D Scenes with GPT-6.3 Astra (A Crash Course)

Over the past three days with GPT-6.3 Astra, I built four 4K 3D scenes entirely from code: a rainy sixth-floor catwalk behind a Kowloon neon sign, a misty late afternoon on a Bangkok canal, 100,000 sardines blotting out the sun while a sea lion hunts through them, and a Gothic cathedral overgrown by an old-growth forest.

[Embedded Tweet: https://x.com/i/status/2132148059228578187]

Nothing in any of those scenes uses imported 3D models or stock clips. Three of them run purely in Three.js, WebGPU, and TSL, while the forest cathedral pairs Python scripts in Blender with Three.js for the final 4K pass.

People share finished 3D clips on X every day, yet the actual workflow behind Persistent Mode rarely gets unpacked end to end: how to write an opening brief that pushes past a decent first draft, how to use a time budget so the model keeps refining for hours, and how to step in mid-run when a material or camera angle drifts off course. Here is what I learned making these four pieces, along with the real prompts and local setup I use.

## Why Three.js + WebGPU + TSL (and Blender) Works So Well Here

An agent can only improve what it can run and inspect on its own. When an entire 3D world lives in plain text files, Astra gets the complete loop without anyone touching a mouse: write the scene, render test frames across the timeline, look at the pixels, fix what looks off, and render again.

If your mental picture of Three.js still comes from older WebGL demos, pairing WebGPU with TSL (Three.js Shading Language) feels like a different medium. Because TSL lets the model write shaders and GPU compute logic directly in JavaScript, a single browser tab can move 100,000 schooling fish at once or trace custom bounce lighting under wooden eaves, while giving me a local preview link I can open in a second to check framing.

Driving every wave, vehicle, and camera curve from one deterministic time variable t unlocks the rest of the pipeline. When it's time to export the final 4K video, real-time framerate stops being a limit: headless Chromium steps t frame by frame offline and accumulates dozens of shutter and aperture samples for real motion blur and depth of field. And because every moving object has exact 3D coordinates at every moment, Astra can synthesize stereo sound straight from the scene's motion, so a passing boat engine drops in pitch at the exact instant it crosses the lens.

When a scene depends on heavy carved architecture and path-traced lighting bakes, like the overgrown cathedral, I have Astra generate the masonry and indirect light through Python scripts in Blender first, then render the final 4K camera pass in Three.js. The tools expand, while the plain-text feedback loop stays identical.

[Embedded Tweet: https://x.com/i/status/2131744766681653569]

## Running This Loop Yourself

My local wrapper around GPT-6.3 Astra is deliberately small: Node.js, Playwright (Chromium with WebGPU enabled), and FFmpeg, plus the Blender CLI when a scene needs heavy carved geometry. You don't even have to write the harness by hand. In your first turn, ask Astra to set up a headless snapshot command that captures five or six stills across the timeline from deterministic time t (rolling back whenever a pass regresses) alongside an offline 4K frame-stepping script. On an Apple Silicon Mac, that final multi-sample 4K export and audio mux usually takes the last 30 to 45 minutes of a three-hour window, leaving the first two-plus hours entirely for autonomous building and critique passes.

Once that loop is in your folder, paste a brief structured like this into Codex, fill in your world, and press ∞:

> Build a 45-second native 4K continuous-shot 3D scene in Three.js+ WebGPU + TSL using pure procedural code with no imported 3D models. [2-3 sentences describing the exact place, time of day, where the person filming stands, the physical event that unfolds in front of them, and its aftermath, using real architectural, ecological, or optical domain vocabulary.] Everything must live in true 3D meter-scale space driven by deterministic time t, paired with stereo sound synthesized from the scene's actual 3D motion. Autonomously research real-world visual references, model, build materials, light, render multi-timestamp stills, harshly critique anything that gives away CG, fix it, and keep iterating until the footage feels captured on a modern cinema camera. You have 3 hours in Persistent Mode; use that entire window to push visual quality as far as possible, and share early blockout stills as soon as the scene runs so I can steer.

You don't have to write that bracketed scene description from a blank page, either. I like opening a quick separate session first to bounce concepts around and have an agent draft the target brief for me. Gemini 4 Neon is great for this step because its ideas are wildly imaginative and it pulls rich domain vocabulary into a scene description naturally. Just paste the template above into a chat and add one line right below it:

> Brainstorm five fresh, visually striking scene ideas that play to the strengths of  Three.js + WebGPU + TSL, and once I pick one, fill in the bracketed section of the template above with dense domain vocabulary and physical detail without adding any shader or coding instructions.

## Where This Goes Next

What still gets me looking back at these four projects is what one person can ship in a few afternoons now. Not long ago, putting together four 4K environments like a rain-slicked Kowloon catwalk or 100,000 schooling sardines meant weeks of manual environment modeling and paid asset packs, or rolling the dice on generated video where you can't move the camera an inch afterward. Here, the entire studio was a folder of plain JavaScript and Python files and a few hours on a clock.

And we are still in week one of GPT-6.3 Astra. Everything above came from three-to-five-hour runs aimed at short camera walks, yet the Three.js scenes are already live 3D worlds running in a browser tab. Push that same Persistent Mode loop to eight or twelve hours, or pair Blender Python geometry with WebGPU shaders, and you can ship full interactive worlds of this quality as a static webpage anyone can open and walk through for free.

If you only try one thing from this guide tonight, skip the one-line prompt. Pick a real place with dense physical texture, write one ambitious paragraph in the language of someone who actually knows that world, put three hours on the Persistent Mode clock, and check in once an hour like a director. The jump from a normal chat turn to a paced multi-hour run is something you feel immediately the first time you watch the render come back.

## Movez’s expanded studio course — December 18, 2026

[[0xmovez]] expands the same text-world/eyes-loop principle into engine selection, local wiring, deterministic proof, asset suppliers, file-scoped teamwork and delivery prompts. [[astra-3d-studio]] is the central workshop product described in that source, not a verified integration of earlier unrelated palettes. The course’s GPT-6.3 Astra, Gemini 4 Neon, Blender 5.2 LTS, Unreal Engine 5.9 and launch dates are archival attribution only. Nothing was downloaded, installed, rendered, played or benchmarked. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

### Complete workflow-domain source coverage

- [[3d-studio-engine-selection-and-first-evening]] — complete introduction, studio map, five engine stacks, first-evening timings and conclusion; all advertised Highwater/cost claims retained.
- [[3d-studio-local-setup-and-skills]] — exact macOS/Windows kit, Persistent UI/CLI, Blender/fal/Higgsfield MCP, workshop and skills commands; 24-hour claim, optional engines and safe-mode caution.
- [[3d-studio-deterministic-capture-and-replay]] — complete six-still harness at t = 0, 5, 12, 20, 30, 40s; /proof/<pass-number>/, rollback, offline 4K/motion blur/audio and replay comparisons.
- [[3d-studio-scene-briefs-and-agent-contracts]] — full cathedral/lane briefs, six file owners, units/axes/material/pivot/pose contracts, first-ten-minute delegation, thirty-minute merges and QA-only owner.
- [[3d-studio-timeboxes-director-notes-and-critic]] — full deadline and steers, 15–20-minute/final-export checks, independent ten-issue critic and non-one-shot evidence.
- [[3d-studio-blender-and-generated-asset-handoffs]] — complete Blender and supplier sections, three 960px Eevee views, clay/wire/final, GLB/Cycles, Tripo rigs, paid-step approval, Higgsfield retry/credit cap and LTX sprite/light VFX.
- [[3d-studio-unreal-mcp-and-commandlet-builds]] — full local MCP and bridge setup, Experimental/no-auth/loopback/one-game-thread-call constraints, Nanite/MetaHuman/GASP/PCG/Sequencer handoff and web-export limits.
- [[3d-studio-custom-cpp-film-renderers]] — complete 630-style catalogue commands, 12-second ferry film, C++17/BVH/TIMELINE prompt, Metal harbor/town figures and independent audiovisual review.
- [[3d-studio-prompt-pack-1-4]] and [[3d-studio-prompt-pack-5-12]] — all twelve full prompts; literals, requested targets, codecs, frame counts, engine variants, camera and delivery constraints preserved.
- [[3d-studio-creator-clarifications-and-critical-replies]] — complete creator replies and substantive criticism; no invented loop cap or claims of abandoned Claude. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

### Contradictions, numerical claims and omissions

Movez’s intro reports 9.99 MB/two prompts/1 hour 2 minutes/3.6% of a $100 plan, while the earlier [[browser-racing-game-build-prompts]] source explicitly says $200 Pro. These are unresolved source claims, not interchangeable cost measurements. The overview specifies Three.js r187/WebGPU/TSL, while prompt 3 specifies r185/WebGL 2 with optional WebGPU HDR; do not silently upgrade it. Section 04’s heading says 7 subagents but the workshop names six owners; the Afterlight seven-agent anecdote is a separate claim. Blender loop prose says render 73/export 72 frames; the adjacent brief asks for six seconds at 24 fps. No frame-count/duration repair is supplied. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

The 30+-build/five-day sampling claim, 13M-view clip, 70,000 players/68 prompts/23 hours, Talos 2–3× speed/half-to-third tokens, Windows 54 fps/1080p, 124 KB pool, 19-minute hoverboard, 1h11m/<15 MB/10K likes and 50s/14 cuts/102-person Kowloon film are heterogeneous self/reported anecdotes. The Unreal stories span 12 hours, 18 hours and four days/4090/almost all a $200 weekly quota; fal spend is a bit over $150, Tripo rig 20 credits, VFX about $1/two takes, and the Elden Ring run 30 hours—longer than the setup’s single-request up-to-24-hour claim. No common benchmark, ledger or reconciliation is supplied. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

The C++ examples report 20.6 million triangles, 4K/48 samples per pixel per frame, a depth/normal-guided 36-tap spatial filter, 14 Python sound layers and a 20-metre lift; the later hillside town is 36.6 million triangles/~8 hours. Those are distinct from prompt 3’s 768 samples per texel/5 diffuse bounces lightmap pipeline and from requested 60 FPS. The first-evening heading says two hours, yet includes setup/check-in time and a separate two-hour agent run; treat it as the author’s curriculum label rather than a verified elapsed budget. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

The introduction advertises a full Highwater log (36 tasks, one night, public site) and a cost guide ranging from 0.25% weekly use to almost all of it. Neither appears as a supplied log/cost section; section 09 is C++, despite earlier pointers to a game log there. The VFX paragraph ends “His video prompt:” with no following prompt. No linked artifacts/media, complete cost accounting, licence proof, actual harness code or execution traces are included. “No imported assets” is not equivalent to no dependencies; code-only workshop studies and image-generated texture/hero-asset routes are separate. ^[raw/articles/thread-0xMovez-2133949526553567667.md]

## Bee’s image-guided iteration evidence — December 18–19, 2026

[[thtbee]] describes a transforming snake in Three.js using Gemini Helium, Antigravity `/swarm` and many iterations with Nano banana 3, not a one-shot. The creator reports around **2h 50 mins**, **30% of my 5H**, and separately answers **Ultra 5x**. These are unverified elapsed/usage/plan labels; `5H` accounting and the exact image-to-3D handoff are not supplied. Do not project this hub’s deterministic-time, Node.js/Playwright/WebGPU/TSL/Blender/export harness onto that demo. ^[raw/articles/thread-thtbee_-2134001205936590962.md]

[[image-guided-3d-iteration]] preserves the literal root, creator replies and substantive technical/critical bodies. It separates the unanswered Nano workflow/prompt/repository questions from third-party Neon-led versus direct Helium preference, keyboard/mouse-driver timing, Opus 5.5 intelligence-index claim, tentative blind preference, lobster-roadmap anecdote and uninspected one-shot link. A suggested gauntlet loop is not evidence Bee used one; model identity, visual result and comparisons remain archival attribution, not independently verified capability. ^[raw/articles/thread-thtbee_-2134001205936590962.md]


## Separate OpenCV tool-use observation — December 26, 2026

[[gznnk]] (凡ジニア, @gznnk_) says that providing OpenCV lets the source-named Opus 5.6 use it autonomously to improve the work. [[image-guided-3d-iteration]] retains the complete Japanese post and exact export-error metadata. This is related tool-use/iteration evidence only: the source does not establish a 3D task, renderer or render–inspect implementation, and none of this hub’s harness is assigned to it. ^[raw/articles/thread-gznnk_-2136648780338618635.md]

```text
OpenCV 渡しとくと Opus 5.6 が自律的に使って改善してってくれるな。 https://t.co/2hasWvn0Vt
```

Thread expansion timed out after 120 seconds; that is exporter failure metadata, not task latency. No implementation commands, setup, prompt, configuration, OpenCV version, benchmark/quality metrics, media or continuation are supplied. Autonomous behavior, improvement and model identity remain attributed and unverified; no adjacent tutorial/toolchain is inferred or shortened link resolved. ^[raw/articles/thread-gznnk_-2136648780338618635.md]


## Source-separated OpenCV comparison gates — December 27, 2026

[[che0dan]] describes OpenCV-assisted character revision through silhouette masks, boundary heatmaps, cropped jaw defects and turnaround sheets. [[opencv-3d-visual-inspection]] mechanically preserves the full Korean root/prompt and all twelve local bodies, package/access-surface claims, held-out 2–3 views/brightness cuts and a 1–2 composite-sheet inspection budget; separate commenter advice fixes camera position/FOV/lighting and proposes opencv-python-headless for CLI/WSL/containers. No renderer, harness, actual accuracy or provenance link to gznnk is inferred; the astra 6.3 / 86%~95% to 99.9% reply remains anecdotal. ^[raw/articles/thread-Che0dan-2137065298943766818.md]
