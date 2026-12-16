---
source_url: https://x.com/teddyaisi/status/2132481408660623437
ingested: '2026-12-16'
sha256: 2b3cd8349fd9678742c0e9008fed60d21bcb4f00bdbbeb883ded2c5fff6d0797
tweet_id: '2132481408660623437'
---
---
title: "How to Make Realistic 3D Scenes with GPT-6.3 Astra (A Crash Course)"
source: "x-bookmarks"
tweet_id: "2132481408660623437"
tweet_url: "https://x.com/teddyaisi/status/2132481408660623437"
author_name: "Teddy"
author_handle: "@teddyaisi"
tweet_date: "Mon Dec 14 14:22:42 +0000 2026"
bookmark_date: "2026-12-14"
content_type: "x_article"
character_count: 15266
retweet_count: 55
like_count: 750
---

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

## Briefing Persistent Mode: Detail the World, Leave the Math Alone

Pressing the ∞ button in Codex puts GPT-6.3 Astra into Persistent Mode. Instead of stopping after one working response, it researches visual references, builds modular code, renders test frames, critiques its own mistakes, and iterates for hours.

Because one prompt kicks off a multi-hour run, a casual one-liner leaves too much to chance. Your opening brief needs to be ambitious and packed with detail. The part that matters most is what kind of detail you put on the page.

When writing a long prompt for a coding model, it's easy to slip into prescribing technical implementation: which shader setup, which noise functions, or how to fake reflections and fill lights. With a model as strong at graphics engineering as Astra, prescribing the technical recipe boxes it into your own assumptions.

You get much better results when every word of your detail goes toward making the physical target unmistakable, using the domain vocabulary an architect, cinematographer, botanist, or marine biologist would use on location. Describe limestone piers with chipped mortar joints where moss only grows on upward-facing ledges, rather than asking for normal maps. Describe red neon spilling across wet steel grating and breaking up differently across tire tracks and crosswalk paint six floors below, rather than asking for a bloom pass and planar reflections.

Here is the actual brief I used to start the forest cathedral:

> Build a 60-second 4K cinematic walkthrough of a colossal European Gothic cathedral abandoned for over a century deep inside an old-growth temperate forest, as a complete, believable 3D world filmable from any camera angle. Research medieval Gothic structural mechanics, stone carving craft, stained-glass leading, temperate forest plant succession, and architectural weathering patterns first. Reconstruct 40-meter ribbed vaults, carved Gothic piers, partially collapsed roof bays, and a massive ancient oak bursting out of the central nave floor as nature reclaims the building.

> Leave dense physical evidence of time: shattered stained glass, thick roots splitting floor tiles and wrapping stone shafts, erosion, moss and lichen on limestone, collapsed pews, rusted iron, and puddles mirroring the vaults above. Focus on volumetric light shafts, colored light through glass onto damp stone, drifting pollen, wind in the vines, and physical reflection, refraction, and subsurface scattering.

> Everything must exist in true 3D space with no single-camera forced perspective or flat 2D cutouts. Use sub-agents to research, build, render, and harshly critique each pass across architecture, botany, weathering patina, lighting, and cinematography until every CG giveaway is gone.

There isn't a single Blender node name or polygon budget in that prompt. Because the brief read like field notes from an architect and a botanist, Astra started by doing their homework, writing itself reference notes on Gothic load paths and how plants colonize roofless ruins before placing a single stone block.

The underwater sardine scene worked the same way in pure Three.js, WebGPU, and TSL. I never mentioned flocking algorithms. Partway through its run, Astra noticed on its own that the fish opened an overly neat, circular hole overhead against the sun. It staggered turn timing by water depth so stragglers cut late across the bright gap, then wrote a frame-by-frame brightness check across the sun disk to verify the school really blotted out the light before the sea lion broke through.

[Embedded Tweet: https://x.com/i/status/2132388048948404582]

## Giving GPT-6.3 Astra a Clock

A clear domain brief tells Astra where to aim. Adding one sentence that specifies how much wall-clock time it has is the breakthrough in GPT-6.3 Astra that still surprises me most.

Earlier models had no real sense of pacing across time. Whether you asked for ten minutes or three hours of polish, they ran a single pass and handed back a finished answer a few minutes later.

Astra adjusts how deeply it experiments, critiques, and refines to match the time window in your prompt. Tibo [@thsottiaux](https://x.com/thsottiaux), who leads Codex at OpenAI, shared a post explaining this behavior: give Astra a tight budget like "2 mins" and it prioritizes speed, whereas giving it "20 mins, very polished" tells it to slow down and refine thoroughly. Persistent Mode stretches that pacing across hours.

[Embedded Tweet: https://x.com/i/status/2131634402371518654]

Here is how the prompt for my rainy Kowloon catwalk ended:

> Critique every pass harshly for anything that gives away CG, and keep improving until it looks filmed on a modern cinema camera. Deliver the final 4K video in 3 hours, and push visual quality as high as you possibly can inside that window.

With three hours on the clock, Astra didn't stop at its first working catwalk. It paced itself through six full rounds of rendering test frames, spotting CG tells, and fixing them before starting the final 4K render. Those extra rounds produced the small details that sell the shot: rainwater breaking up along the worn path where people walk on the steel grating, one air-conditioner fan sitting dead beside a forgotten teacup while neighboring fans spin at slightly different speeds, and wet asphalt six floors down scattering neon reflections differently across tire tracks, puddles, and white crosswalk paint so cars don't look like they're gliding across a mirror.

When I gave the Bangkok canal scene five hours, Astra used the longer runway to run nearly twenty passes. It caught subtle shimmer on thin mooring ropes as the longtail boat crossed the lens, re-rendered that tricky slice at higher sample counts, and timed the camera's gentle roll to happen a couple of seconds after the boat leaves the frame, right when its wake reaches your hull.

[Embedded Tweet: https://x.com/i/status/2132291735397237064]

## Steering Live Mid-Run

Giving an agent three or five hours doesn't mean locking yourself out of the room until the timer finishes. What makes Persistent Mode so practical day to day is that you can check in whenever you want, open the local preview link or scan the latest test stills, and drop a message straight into the running thread to steer it.

In practice, two quick check-ins catch almost everything: once around 15 to 20 minutes in to verify the blockout framing before shaders get heavy, and once more on close-up stills right before the final 4K export begins. When you do step in, plain director notes work better than technical instructions. Hours into the forest cathedral run, the wide shots looked dramatic, yet scrubbing a 4K close-up showed stone columns that still felt smooth and artificial. While the session was active, I sent three sentences:

> Run one more pass. The stone columns still aren't good enough and the material feels fake. Do a dedicated refinement pass targeting every stone pier in the cathedral.

Without a single modeling hint from me, Astra kept the camera cut, lighting, wind, and sound untouched, replaced the smooth columns with individual chipped stone blocks and sunken mortar joints, and anchored moss along the upward-facing ledges.

[@Dimillian](https://x.com/Dimillian) shared a great thread walking through that full arc on his browser swimming-pool demo too, from his opening Persistent Mode brief to checking a walkable local link early and nudging lighting and lens feel in casual everyday English.

[Embedded Tweet: https://x.com/i/status/2132153155500626256]

Across all four projects, the biggest visual gains during review came from camera placement rather than micro-shader tweaks. Procedural 3D looks most convincing when the lens stands where a real person would stand and lets foreground depth frame a larger space:

- Kowloon: walking past a forgotten teacup and a dead AC fan along wet grating toward a six-floor drop.

- Bangkok: drifting at water level on a narrow canal while everyday routines continue on the wooden porches.

- Forest cathedral: using dark foreground stone columns to establish the height of the giant oak in the nave.

- Sardine eclipse: rising off a volcanic reef floor so two bait streams close naturally over the sun overhead.

Whenever an early test frame feels slightly artificial, pulling the camera back half a step and tracing where light lands on a second surface almost always fixes more than another hour of polishing a single prop up close.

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
