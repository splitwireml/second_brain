---
title: 3D Studio Prompt Pack 5–12
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, prompting, rendering]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Prompt Pack 5–12

Full prompts 5–12 retain replay inputs/seeds, 120 Hz, exact 2,400-frame/60 fps/40-second 1920 × 1080 H.264/yuv420p/AAC/fast-start verification, five-place/150-word brainstorming, 45-second/three-hour deterministic scene, six-proof/top-five critique, 1.6 m camera, existing-Unity mystery and under-15 MB offline/static-site delivery. These are instructions, not proof the author ran them.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].

## Complete local prompt-pack fragment

5 · Replay-locked lighting test

```python
Build a playable Three.js scene where a zombie grabs my shoulder. Run the
simulation at 120 Hz. Save the initial state and seed. Log inputs, camera
pose and FOV per tick.

Replay from the same state in daylight and on a rainy night. Give rain its
own random stream. Find the first tick his hand touches my shoulder in
daylight. Pause both takes there and show them side by side.
```

6 · Game + trailer in one go

```python
Run the game and export the completed replay yourself. Capture exactly
2,400 frames at a fixed 60 fps for 40 seconds at 1920 × 1080. Include
original synchronized sound design. Keep the video free of menus, cursors
and browser chrome. Encode a high-quality H.264 MP4 with yuv420p, AAC audio
and fast start using FFmpeg. Check the duration, frame count and audio with
ffprobe. Watch the rail catch, shortcut and finish at full speed. Fix any
clipping, missed cues or unreadable action and render again if needed.
Report the verified MP4 path and how to play.
```

7 · The brief writer (Gemini 4 Neon, before you open Codex)

```python
I'm about to brief a 3D coding agent on a multi-hour scene. Brainstorm five
visually striking real places that play to procedural 3D: dense physical
texture, one strong light source, something that moves. When I pick one,
write a 150-word brief in the vocabulary of an architect, a cinematographer
and a naturalist who have stood there: materials, wear, light direction and
color temperature, where the camera person stands, what happens in front of
them. No shader names, no code, no polygon counts.
```

8 · The time-boxed scene template

```python
Build a 45-second native 4K continuous-shot 3D scene in Three.js + WebGPU +
TSL, pure procedural code, no imported models. [2–3 sentences: exact place,
time of day, where the camera person stands, the physical event and its
aftermath, in real domain vocabulary.] Everything lives in true meter-scale
3D driven by deterministic time t, with stereo sound synthesized from the
scene's motion. Research references, model, light, render multi-timestamp
stills, harshly critique anything that looks CG, fix it, repeat. You have 3
hours in Persistent mode. Share blockout stills as soon as the scene runs.
```

9 · The CG-tell hunt

```python
Pause new features. Render the 6 proof stills at 4K and list every CG
giveaway you can find: floating objects, repeating textures, perfect edges,
uniform roughness, light with no second bounce, scale errors. Rank them by
how much they break the illusion, fix the top five, re-render the same
frames and show me before and after side by side.
```

10 · Camera over shaders

```python
Keep every asset and light. Move the camera to where a real person would
stand: eye height 1.6 m, something dark and close in the foreground, the
subject in the middle distance. Pull back half a step and trace where light
lands on a second surface. Give me three framings as stills before you
change any material.
```

11 · Anime town with a skill (Amir's README brief)

```python
Use $anime-game-builder in my existing Unity project.
Make a five-minute mystery set at a hillside laundromat after a summer
storm. A school uniform in the dryer is still getting wetter.
Let me walk from a bus stop to the shop, investigate the dryer and
change something I can spot on the walk back.
Show me the first playable shot before expanding the neighborhood.
```

12 · Ship it (last turn of any browser build)

```python
Package the build as one offline HTML file under 15 MB plus a static-site
folder. Add a 20-second trailer rendered from a recorded run, a README with
controls, GPU requirements and how to rebuild, and a tests folder that
checks deterministic replay. Measure fps at 1080p on this machine and write
the number in the README. Don't claim anything you didn't measure.
```

---

