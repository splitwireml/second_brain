---
title: 3D Studio Engine Selection and First Evening
created: '2026-12-19'
updated: 2026-12-20
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md, raw/articles/thread-Jackmudr-2134188507887173799.md]
contradictions: [browser-racing-game-build-prompts, 3d-studio-scene-briefs-and-agent-contracts]
---

# 3D Studio Engine Selection and First Evening

Engine choice is a delivery decision: browser interaction, heavy geometry/film, human locomotion or an offline custom renderer. The full introductory promises and five-stack comparison remain below alongside the complete first-evening plan and conclusion. These examples are heterogeneous anecdotes, not a controlled comparison. The advertised Highwater build log and systematic cost guide are absent.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

GPT-6.3 Astra: how to build a realistic 3D Studio ( full prompting course)

GPT-6.3 Astra can model in Blender,  build worlds in Unreal Engine 5.9 on its own, but 99% of people are still prompting it like a landing-page builder

- half typed "make me a 3D game", got a grey box with a capsule character and went back to scrolling

- the other half saw the 13M-view Unreal clip and decided it had to be stock assets

OpenAI shipped the model on Dec 11:

[Embedded Tweet: https://x.com/i/status/2131466959531442389]

> Before the alpha, follow my Substack for more: [substack.com/@0xmovez](https://substack.com/@0xmovez)

If you think Astra makes 3D because it "knows Three.js", you're not alone. I thought the same.

But it wasn't built to type shader code. It was built to run a loop: build the scene, render frames, look at its own pixels, fix what looks fake, render again. For hours.

That loop is why one builder got a 9.99 MB playable city from two prompts in 1 hour 2 minutes using 3.6% of a $100 plan. Another shipped a game that hit 70,000 players after 68 prompts over 23 hours.

In this article, I'll show you exactly how:

- the full studio: Codex + Persistent mode, Blender 5.2 over MCP, Unreal Engine 5.9's new Unreal MCP, Three.js r187 with WebGPU, fal, Higgsfield and Tripo for assets

- how to run it as an agent team: one lead Astra, a subagent per engine, a critic model

- which engine to pick for which shot, based on 30+ real builds from the last 5 days

- the render-look-fix harness every good result on the timeline is quietly using

- how to write a brief like a location scout, plus the real prompts behind the viral scenes

- how to give Astra a clock, steer it mid-run and bring in a second model as a critic

- what it really costs, from 0.25% of a weekly limit to "almost all of it"

- the full build log of my game Highwater: 36 agent tasks, one night, a public site

- how to skip the engine and have Astra write the renderer in C++, from a 630-style library to a custom Metal ray tracer

- 12 copy-paste prompts

One evening of setup. So bookmark this, you'll come back to it.

---


## The map: one lead agent and its 3D team

A realistic 3D studio with Astra is not one app. It's four desks, and Astra sits at the first one and walks between the other three.

- GPT-6.3 Astra (Codex, Persistent ∞) - writes the scene, the scripts and the harness, renders test frames, critiques them, iterates

- Three.js r187 + WebGPU + TSL - real-time scenes that ship as one HTML file or a static site

- Blender 5.2 (bpy scripts, MCP) - heavy geometry, rigs, path-traced bakes and Cycles film renders

- Unreal Engine 5.9 (Unreal MCP) - open worlds, MetaHumans, Nanite, Lumen-class lighting

- fal, Tripo, Imagegen - reference images, textures, hero meshes, rigged characters, sound

- Gemini 4 Neon - brainstorms briefs and plays the build as a second pair of eyes

---


# 02. Choose Three.js, Blender, Unreal or a custom engine per shot

Almost every viral build from launch week falls into one of five stacks. Pick wrong and you burn hours fighting the tool instead of the scene.

> Stack 1 · Pure Three.js, one HTML file:

Best for browser games and walkable scenes you want anyone to open. @TokenGremlin's racing city is 9.99 MB, @Avenoxai's hoverboard game took 19 minutes, @ish_creative's photoreal pool walk is 124 KB.

[Embedded Tweet: https://x.com/i/status/2132062028676112460]

His first launch-day build was 1 hour 11 minutes for a whole world in one HTML file under 15 MB, no external assets. That one did 10K likes.

[Embedded Tweet: https://x.com/i/status/2131553197080576035]

And it's not just toys. @norio's Tokyo street is live at [norio.github.io/tokyo-platform](https://norio.github.io/tokyo-platform/), and @diegocabezas01 made a fighter-jet takeoff in Three.js on Persistent mode where the engine sound drives the camera shake.

[Embedded Tweet: https://x.com/i/status/2131837319884013804]

> Stack 2 · Three.js as plumbing, a custom engine on top:

This is where the "is that real?" scenes come from. @Dimillian's Afterlight uses Three.js only for camera and GPU buffers, then C++ for multi-bounce GI, GLSL for materials, custom HDR and volumetrics.

[Embedded Tweet: https://x.com/i/status/2131676819099361417]

@ish_creative noticed the same pattern: once Astra leans on C++, quality jumps, and the walkable photoreal scene still ships as 124 KB of HTML.

@pradeepXkapoor skipped the browser entirely: C# and Direct3D shaders, a dragon-riding game at about 54 fps at 1080p on Windows.

[Embedded Tweet: https://x.com/i/status/2132774197252464838]

> Stack 3 · Blender, rendered as film:

When you need a shot, not a game. @mizugame_22 rebuilt Kowloon Walled City 1987 in Cycles: 50 seconds, 14 cuts, 102 people, all made by script

> Stack 4 · Unreal Engine 5.9:

Open worlds with real characters. @xikhar (12 hours), @kevin_t_ngo (18 hours) and @echtzeittokyo (about 4 days) all mixed Unreal, Blender and generated assets.

> Stack 5 · An engine built for agents:

@SeanPinnock launched Talos, a Rust engine with deterministic simulation and sub-second launches. His head-to-head claim.

Agents finish the same tasks 2–3× faster on half to a third of the tokens.

[Embedded Tweet: https://x.com/i/status/2132888284900606079]

Rule of thumb: start in Three.js. Move to Blender when geometry gets heavy, and to Unreal when you need humans that move like humans.

---


# Your first evening: one Persistent scene in 2 hours

1. Install the kit from step 01 and turn on Persistent mode (20 min)

2. Run the harness prompt from step 03 on a test cube, check you get 6 stills and an MP4 (15 min)

3. Ask Gemini 4 Neon for five places with prompt 7, pick one (10 min)

4. Paste the time-boxed template, prompt 8, with "2 hours" in Codex and press ∞ (5 min)

5. At minute 20, open the local link and send one director note about framing (5 min)

6. Go eat. Come back, run prompt 9 once, then let it finish

7. Next weekend: move the hero props to Blender (step 06) or the whole thing into Unreal (step 08)

---


# Conclusion:

The bottleneck moved from hands to eyes.

A week ago a realistic scene meant months of modeling and paid asset packs. Now it's a folder of text files, a harness that takes screenshots, and a model that won't stop until the screenshots look real.

The people winning on the timeline didn't write better shader code. They wrote better location notes, set a clock, and checked in like directors.

Astra builds the world. Blender and Unreal carry the weight. You decide what's real.

## Secondary Chinese routing guide and unresolved claims

[[jackmudr]]’s December 19 summary is a derivative account of [[0xmovez]]’s December 18 course; the complete Chinese root is retained in [[3d-studio-timeboxes-director-notes-and-critic]], with literal technical/critical replies in [[3d-studio-creator-clarifications-and-critical-replies]]. Its requested deliverables span 3D games, digital humans and cinematic animation; its proposed accessibility step is to ask AI for a Chinese breakdown adapted to the reader’s hardware/project, then delegate environment setup, installs and initialization to Codex. None was performed here. ^[raw/articles/thread-Jackmudr-2134188507887173799.md]

| Secondary-source claim | Provenance and boundary |
|---|---|
| Three.js + WebGPU for web games/interaction; Blender 5.2 + MCP for complex models/rigs/realistic light; Unreal Engine 5.9 + MCP for open worlds/high-quality games; C++ / Metal for custom cinematic renderers | Source-described routing, not a validated release, capability or tool-quality ranking. |
| Movez tested 30+ projects; five hours/nearly 20 self-review rounds | The primary course aggregates 30+ builds and attributes the Bangkok five-hour anecdote via Teddy; not independent measurements by Jack, or evidence all builds belonged to Movez. |
| Two prompt rounds, 62 minutes, 9.99MB racing city, 3.6% of a $100 subscription | Repeats Movez’s $100 claim, but [[browser-racing-game-build-prompts]] preserves Token Gremlin’s earlier December 13 first-person $200 Pro claim for that case; price/quota denominator remains unresolved. Two user prompts do not establish two internal model calls. |
| Four days on an Unreal project, almost all the $200 plan’s weekly quota | A different anecdote, attributed in the primary course to @echtzeittokyo; do not merge its weekly denominator with the racing-city quota or infer a dollar-per-render bill. |
| Nine practical steps, twelve prompts, seven subagents, two-hour starter workflow | These are course-summary claims, not twelve prompts newly supplied by Jack. The course heading’s seven subagents and the workshop’s six file owners remain distinct; the two-hour plan is a timebox, not measured completion. |

The “你那12套提示词” reader question and Jack’s lighting reply do not establish authorship or ownership of Movez’s prompt pack, nor repository ownership under 0xCodez. See [[3d-studio-scene-briefs-and-agent-contracts]] for the six named owners and [[astra-3d-studio]] for the repository attribution boundary. All summary claims above remain unverified secondary evidence. ^[raw/articles/thread-Jackmudr-2134188507887173799.md] ^[raw/articles/thread-0xMovez-2133949526553567667.md] ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]
