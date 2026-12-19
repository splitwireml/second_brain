---
title: 3D Studio Custom C++ Film Renderers
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Custom C++ Film Renderers

Offline code-authored film trades interactivity for per-frame rendering and reproducibility. Retain the source’s 630-style/15-film MIT claim, catalogue find/code/extract protocol, hardest-beat-first validation and independent picture/sound review requirement including incomplete-review flags. The custom Metal harbor/town numbers below are reported examples, not supplied renderer code, measured local performance or verified licensing.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 09. Skip the engine: write the renderer in C++ with Astra

Steps 06 to 09 lean on Blender and Unreal. There's a third path, and some of the most "that can't be code" clips of launch week came from it: no engine at all.

Astra writes the geometry, the lights, the camera and the renderer itself in C++. It renders every frame offline, looks at it and fixes it. Because the whole scene is code, you can change the timing of one movement and keep everything else in the shot exactly as it was.

Pick this path when:

- you're making a film or a cinematic, not something people play

- you want no asset licences to worry about: every mesh, texture and sound comes out of code

- you can afford minutes per frame, because nothing has to run at 60 fps

If people need to walk around in it, go back to Three.js or Unreal. Highwater below does both.

> Start from a style library, not a blank file

Peter Gostev published 630 reusable C++ styles for Astra. Each one is a six-second film, a short recipe for the look and the C++ that made it. The repo also ships a Code to Video (C++) skill and 15 longer films, all MIT.

[Embedded Tweet: https://x.com/i/status/2131482853779349679]

This is the film he calls his favourite: a 90-year-old woman goes back to Hong Kong with a map she drew at seven, and the sea has moved. Twenty shots, camera moves and score, all from C++.

[Embedded Tweet: https://x.com/i/status/2131526550495588660]

The repo's AGENTS.md gives Astra three commands, so it never loads the whole catalogue into context:

```python
git clone https://github.com/petergpt/cpp-3d-styles.git
cd cpp-3d-styles
python3 styles.py find "rain soaked neon reflections"   # up to 3 looks
python3 styles.py code 503                              # where the technique lives
python3 styles.py extract 503 ./study-503               # editable copy
```

Then the skill takes over: test the hardest beat in motion first, render, review, deliver the MP4 and the editable C++.

One rule in it is worth stealing for any studio: a finished film needs an independent picture and sound review by GPT-6.3 Astra with the Video Tool plugin, and any review it couldn't finish gets flagged.

> Peter's own starter prompt:

```python
Open https://github.com/petergpt/cpp-3d-styles
Read AGENTS.md and follow the Code to Video (C++) skill.

Make a 12-second film. The last ferry has just left. We see its
lights receding in a puddle on the pier. A bicycle wheel rolls
up and stops. Hold for a beat. The lights come back.

Suggest up to three styles and recommend one. Once I choose,
adapt its C++ to this story. Test the reflection in motion,
render and review the film, then give me the MP4 and editable C++.
```

Already know the look? Click Copy recipe on a clip in [the style viewer](https://cpp-3d-styles.petergostev.chatgpt.site/) and paste it in place of "suggest up to three styles".

> Go further: your own ray tracer on a Mac

@teddyaisi built a whole harbor in pure C++ with a custom Metal ray tracer, no game engine. Boats climb 20 metres to a canal on a lift bridge.

[Embedded Tweet: https://x.com/i/status/2133562241014509798]

From his replies under the post:

- 20.6 million triangles, no imported models, no imported textures

- ray-traced offline in Metal at 4K, 48 samples per pixel per frame

- each frame rendered on its own, then a 36-tap spatial filter guided by depth and normals cleans the indirect light, rough reflections and haze

- 14 sound layers synthesized in Python

A day later he walked the camera up into the hillside town of the same world: 36.6 million triangles, still no imported 3D models, about 8 hours in total.

[Embedded Tweet: https://x.com/i/status/2133866154024464851]

Note the order in his breakdown video: wireframe, then clay, then the final. That's the loop from step 03 with one more checkpoint.

Have Astra render the clay pass and sign off on shapes before it spends a single sample on materials.

> Prompt: a C++ film with no engine

```python
Build a [SECONDS]-second film of [SCENE] in plain C++17 with no game
engine and no imported models or textures. Everything is code.

- Write the renderer yourself: a path tracer with a BVH, [SPP] samples
  per pixel, a depth+normal-guided denoise on indirect light only.
- Render in three passes and stop after each to look at the frames:
  wireframe (layout and scale), clay (shapes and light), final.
- Keep every timing in one TIMELINE struct, every look parameter in
  one place, and seed all randomness so one t always gives one frame.
- Render [W]x[H] frames to /renders, encode with FFmpeg, then review
  picture and sound frame by frame as a separate critic. Fix and re-render
  only the shots that fail.
- Report: triangle count, seconds per frame, the 3 frames you're least
  sure about, and the build + render commands.
```

---


