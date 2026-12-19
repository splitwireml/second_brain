---
title: 3D Studio Scene Briefs and Agent Contracts
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Scene Briefs and Agent Contracts

Physical-domain briefs specify place, evidence of wear, light and camera rather than prematurely selecting shaders. File ownership is the concrete concurrency boundary: dimensions, material slots and pivot names are agreed before fan-out; meters, +Y up, +Z front, table y = 0 and deterministic pose(subject, seconds) are handoff contracts. The heading says 7 subagents, but the workshop lists six owners; these are not silently equated.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 04. Write the scene brief and split it across 7 subagents

The biggest mistake in long 3D prompts: prescribing the tech. "Use a bloom pass and planar reflections" boxes Astra into your assumptions.

Describe the place in the words an architect, cinematographer or botanist would use. Let Astra pick the math.

> A real brief, @teddyaisi's forest cathedral:

```python
Build a 60-second 4K cinematic walkthrough of a colossal European Gothic
cathedral abandoned for over a century deep inside an old-growth temperate
forest, as a complete, believable 3D world filmable from any camera angle.
Research medieval Gothic structural mechanics, stone carving craft,
stained-glass leading, temperate forest plant succession, and architectural
weathering patterns first. Reconstruct 40-meter ribbed vaults, carved Gothic
piers, partially collapsed roof bays, and a massive ancient oak bursting out
of the central nave floor as nature reclaims the building.

Leave dense physical evidence of time: shattered stained glass, thick roots
splitting floor tiles and wrapping stone shafts, erosion, moss and lichen on
limestone, collapsed pews, rusted iron, and puddles mirroring the vaults
above. Focus on volumetric light shafts, colored light through glass onto
damp stone, drifting pollen, wind in the vines, and physical reflection,
refraction, and subsurface scattering.

Everything must exist in true 3D space with no single-camera forced
perspective or flat 2D cutouts. Use sub-agents to research, build, render,
and harshly critique each pass across architecture, botany, weathering
patina, lighting, and cinematography until every CG giveaway is gone.
```

Not one Blender node name or polygon budget. Astra started by writing itself notes on Gothic load paths before placing a single stone.

[Embedded Tweet: https://x.com/i/status/2132481408660623437]

> @norio's structure, translated from Japanese:

His prompts get 30–40 minute one-shots on Astra (max). Four labeled blocks: setting, lighting and atmosphere, camera and experience, workflow and quality bar.

```python
Using Three.js, build the most photorealistic, striking 3D scene possible
that runs in real time in the browser, with HDR global illumination
(indirect and bounce light). Full code.

[SETTING] A narrow residential lane in Japan just after rain. Old two-storey
houses with tile roofs, mortar and board walls, block fences, house-number
plates, potted plants, AC units, gutters, U-shaped drains. Concrete poles
and tangled overhead wires. A car with headlights on at the far curve.
Cracked asphalt, rain streaks on walls, moss on fences. Stress the contrast
between mirror-like puddles and matte drying surfaces.

[LIGHT] Magic hour after rain, golden to blue. Sunlit cumulus in orange,
pink and violet. Cool sky light vs warm streetlamps and windows, all
stretched across the wet road.

[CAMERA] First-person walk like a body camera: eye height, subtle head bob,
wide-angle perspective, auto exposure, slight lens distortion, film grain.

[WORKFLOW]
- Fetch the reference images you need and use visual understanding tools.
- Don't stop at code. Launch the scene, walk it, screenshot several angles,
  and fix scale errors, blown or crushed lighting, floating objects and
  anything that looks CG. Iterate until it matches the references.
- Use as many sub-agents as you like: renderer + HDR/GI + sky shaders;
  houses, road and drains; poles, wires, lamps, props, car; original
  textures and roughness maps for wet asphalt and weathered walls.
```

@norio used the same brief shape with a reference photo for the Kamakura railway crossing: GPT-6.3 Astra on max, 38 minutes.

[Embedded Tweet: https://x.com/i/status/2132485780388073814]

> Read the last block of that brief again. It's an org chart.

"Use as many sub-agents as you like" plus a list of layers is how you turn one Astra into a team. The lead splits the scene, each subagent owns one layer, and nobody touches another agent's file.

@Dimillian's Afterlight run ended with 7 agents finished.

> How my own team is split:

In my Astra 3D Studio the split is by file, so parallel agents never edit the same thing. docs/brief.md gives every scene six owners:

- Lead: BRIEF.md, main.js, stage.js. Integrates the model, keeps camera, framing and capture working

- Model: geometry.js. One group, metres, +Y up, +Z front, table at y = 0

- Finish: materials.js. Material names agreed with the model owner before anyone starts

- Light: lighting.js. Returns the camera target, eye and field of view

- Motion: motion.js. pose(subject, seconds) gives the same transforms after a seek, a replay or a fresh load

- Review: qa.js, QA.md. Measures the object and inspects actual frames before sign-off

The handoff line I give the lead: "Agree on dimensions, material slots and pivot names before splitting the work. Check three passes and a narrow phone view. Record evidence in QA.md."

I run that team in T3 Code. Step 09 shows the whole log of a game built that way.

```python
You are the lead. Don't build anything yourself in the first 10 minutes.
Split [scene] into subagents, one per layer: renderer + light, architecture,
props, textures, camera. Add one QA agent that only walks the scene and
writes issues to /proof/qa.md, never fixes. Each subagent owns its own
files and must hand back a still from /proof/, not just code. Merge every
30 minutes, render the same five angles, and route fixes to the owner.
```

---


