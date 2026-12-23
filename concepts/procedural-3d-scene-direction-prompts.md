---
title: Procedural 3D Scene Direction Prompts
created: '2026-12-16'
updated: 2026-12-23
type: concept
tags: [3d, 3d-scene-generation, prompting, workflow, codex]
sources: [raw/articles/xarticle-how-to-make-realistic-3d-scenes-with-gpt-63-astra--2132481408660623437.md, raw/articles/thread-semichenkko-2134072345975513316.md, raw/articles/thread-u9nisp-2134974024380002536.md]
---

# Procedural 3D Scene Direction Prompts

## Direction and acceptance contract

Describe physical targets in architectural, botanical, cinematic or ecological language instead of prescribing shaders or noise functions. Keep true meter-scale 3D, deterministic time, no forced perspective/cutouts, no imported 3D models, motion-grounded stereo and early blockout stills explicit where the original brief requires them. The full cathedral brief, Kowloon deadline, stone-pier refinement, 45-second template and five-idea brainstorming prompt below are original exact text.

Source outcomes: three hours reportedly yielded six Kowloon critique rounds; five hours nearly twenty Bangkok passes with rope-shimmer resampling and wake-delayed camera roll. Sardines receive a sun-disk brightness check and depth-staggered late turns. Review around 15–20 minutes checks blockout, then close-ups before final export; the closing article also says once an hour, a distinct heuristic rather than an identical schedule. Director-only stone-pier refinement reportedly preserves cut, lighting, wind and sound. Four camera examples are retained intact.

The December 14, 2026 local article is the only evidence for this addition. Its `GPT-6.3 Astra`, `Gemini 4 Neon`, Codex ∞ / Persistent Mode, timing, availability and quality statements remain source-described, not independently verified current facts. No linked tweet, demo, local preview, artifact or model was fetched or tested. The source supplies setup prose, not install commands, CLI invocations, version pins, file paths, source code, exact sample counts, FPS, codec or export-container settings. No missing literals are invented.

## Related

- [[3d-scene-generation]] — scene-generation hub.
- [[procedural-3d-render-inspect-loop]] — complete harness/render/export sections and scene introduction.
- [[teddyaisi]] — creator attribution.

## Complete source sections (mechanically preserved)

These three sections retain every full original prompt, named reference, reported refinement and camera example. No mathematical recipe, shader choice or code is supplied by inference.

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

## Semichenko: asset-backed first-person walking brief

[[semichenkko]]’s December 18, 2026 surviving post requests a photorealistic first-person walking simulator in a narrow Japanese street at night, inspired by Tokyo’s Koenji district after rain. This is a separate Blender Python (`bpy`) / Cycles brief using detailed models and high-resolution PBR materials from Poly Haven; it does **not** inherit Teddy’s no-imported-models constraint, Codex/Persistent Mode, Three.js/WebGPU/TSL renderer, time budgets or render-inspect harness. [[blender]] records this separate requested tool role. ^[raw/articles/thread-semichenkko-2134072345975513316.md]

The execution contract combines scene dressing (traditional storefronts, illuminated signs, overhead cables, AC units, bicycles, vending machines and a passing train), wet-asphalt microdetail and cold-fluorescent/warm-lantern lighting with natural first-person movement, cat head-tracking and a select → button press → collect → rotate/inspect → open can interaction. Aluminum, condensation, carbonation particles, physics, spatial audio and the explicit no-hands/no-HUD constraints are part of the brief, not demonstrated implementation. The full literal prompt below retains every requirement. ^[raw/articles/thread-semichenkko-2134072345975513316.md]

### Complete surviving prompt (mechanically preserved)

```text
PROMPT

Create a photorealistic first-person 3D walking simulator in a narrow Japanese street at night, inspired by Tokyo's Koenji district after rain.

Use Blender Python (bpy), Cycles rendering, detailed 3D models and high-resolution PBR materials from Poly Haven.

Build traditional Japanese storefronts, illuminated signs, overhead cables, air conditioners, parked bicycles, vending machines and a passing train.

Add wet asphalt with realistic reflections, irregular puddles, cracks, scattered leaves and falling raindrops. Contrast cold fluorescent lighting with warm Japanese lanterns, subtle light flickering, soft shadows and cinematic color grading.

Walk naturally through the street, look around and approach a realistic black cat sitting beside a bicycle. The cat turns its head toward the camera.

Approach a vending machine, select a drink, press a button, collect a can, rotate it, inspect its aluminum surface and condensation, then open it with realistic carbonation particles.

Add natural camera movement, physics-based interactions, spatial audio, footsteps, distant trains and vending machine humming.

No visible hands, no HUD. Prioritize photorealism, realistic materials, environmental details and immersive AAA-quality graphics.
```

### Export and implementation boundary

The local export preserves this complete surviving prompt, not a recovered full thread or runnable tutorial. Expansion timed out after 120 seconds. The exact exporter note below is provenance only; its command was not run. No continuation, code, scene/project files, models/material downloads, asset IDs, Blender/Python versions, Cycles device/samples, physics engine, input mappings, runtime/browser/engine delivery, export format, FPS, resolution, latency or achieved AAA-quality output is available locally. Naming Blender/Cycles alongside requested interactivity does not establish a working real-time walking simulator or a particular handoff. No model/agent is named in this prompt, and no adjacent source’s toolchain is supplied by inference. ^[raw/articles/thread-semichenkko-2134072345975513316.md]

```text
> Export note: expand failure: Command '['npx', '--no-install', '@steipete/bird', 'thread', 'https://x.com/semichenkko/status/2134072345975513316', '--all', '--json']' timed out after 120 seconds
```

## Emre Tilki: four Turkish mountain-giant prompts — December 21, 2026

[[u9nisp]] provides a separate four-prompt scene-direction progression: a generic cool 3D canoe/giant action; low-poly story beats and root beard; weathered granite, moss/ferns/pines, amber eyes, waterfalls, canoe waves and water-level camera; then an uninterrupted 10-second live-action-style 1:1 shot with explicit physical causality and second-by-second staging. This is a prompting example, not evidence of procedural implementation. ^[raw/articles/thread-u9nisp-2134974024380002536.md]

The final brief locates a handheld camera in a second canoe and times finger contact at second 1, eyelids at 3, a lean and waterline-to-upward reveal at 6, smile and reciprocal bow touch at 8, then backward canoe motion and a lens-covering wave at 9/final frame. The complete Turkish text retains all materials, hundreds of mature pines, displaced-water buoyancy, mass/inertia, anatomy, atmospheric haze, diffuse daylight, realistic rock/tree/water sounds and no cuts/text/dialogue/music. ^[raw/articles/thread-u9nisp-2134974024380002536.md]

The creator names **GPT-6.3 Astra**, says the same giant was tried four times and compares prompt 1 to a children’s mobile game and prompt 4 to a **200.000 dolarlık** film shoot. Those are source-attributed model/output claims and a $200,000 quality analogy, not a verified model, controlled benchmark, actual production budget, measured savings or achieved simulation. The local text contains all four prompts but no inspectable output, code, renderer, interface, settings, FPS, resolution or project/export artifact; the shortened media link was not followed. No Blender, Three.js/WebGPU/TSL, Codex/Persistent Mode, imported-asset or render-loop stack is inherited from the adjacent sources. ^[raw/articles/thread-u9nisp-2134974024380002536.md]

### Post 1: root comparison claim ^[raw/articles/thread-u9nisp-2134974024380002536.md]

```text
GPT-6.3 Astra'yı yanlış kullanıyorsun. Kanıtı burada: aynı dağ devi, 4 deneme. Sadece kamera, su fiziği ve zamanlamalı sahneleri ekledim. 1. prompt çocuk mobil oyunu gibi, 4. prompt 200.000 dolarlık bir film çekimi gibi görünüyor. 4 promptun tamamı aşağıda: https://t.co/CR9TeokK8r
```

### Post 2: complete prompt 1 ^[raw/articles/thread-u9nisp-2134974024380002536.md]

```text
1. prompt
Sarı yağmurluklu bir adam küçük bir kanoda oturup küreğiyle kayalar ve ağaçlardan oluşan bir devi uyandırıyor; bunu anlatan havalı bir 3D video oluştur.
```

### Post 3: complete prompt 2 ^[raw/articles/thread-u9nisp-2134974024380002536.md]

```text
2. prompt
Sarı yağmurluklu bir adam dağ gölünde kürek çekerek uyuyan bir taş devine doğru ilerliyor. Devin başında bir orman, köklerden oluşan uzun bir sakalı var. Adam küreğiyle devin parmağına dokunuyor. Dev gözlerini açıyor ve yavaşça sudan yükseliyor. Low-poly 3D animasyon.
```

### Post 4: complete prompt 3 ^[raw/articles/thread-u9nisp-2134974024380002536.md]

```text
3. prompt
Sarı yağmurluklu yalnız bir gezgin, devasa uyuyan bir dağ devinin önünde ahşap bir kanoda oturuyor. Devin yüzü yıpranmış granitten oyulmuş, yosunlar, eğrelti otları ve kadim çam ağaçlarıyla kaplı. Gezgin tahta kürekle devin dışarı çıkmış parmağına nazikçe dokunuyor. Dev amber rengi gözlerini açıp başını kaldırıyor. Devin sakalından şelaleler boşalırken dalgalar küçük kanoyu sallıyor. Gerçekçi su fiziği, detaylı bitki örtüsü ve yumuşak bulutlu gün ışığı. Kamerayı su seviyesinin hemen üzerinde tut.
```

### Post 5: complete prompt 4 ^[raw/articles/thread-u9nisp-2134974024380002536.md]

```text
4. prompt
Tek parça, kesintisiz 10 saniyelik canlı aksiyon fantastik film çekimi oluştur. Soğuk bir dağ gölünde, hardal sarısı yağmurluk giymiş yalnız bir gezgin küçük bir ahşap kanoda oturuyor. Tam önünde, tüm bedeni çevredeki dağ manzarasının bir parçası olan devasa, kadim bir dev uyuyor. Derisi kırık granitten, ıslak yosundan, dışarı uzanan köklerden ve minik eğrelti otlarından oluşuyor. Başıyla omuzları boyunca yüzlerce olgun çam ağacı büyüyor. Dev parmakları göl yüzeyinin altında kısmen suya gömülmüş durumda. Karşılaşmanın tamamı ikinci bir kanodan çekiliyor; kamerada suya doğal tepki veren hafif el kamerası hareketleri var.

1. saniyede gezgin tahta küreğiyle devin parmak ucuna nazikçe dokunuyor. Devasa parmak aniden yukarı kıvrılıyor; su yüzeyini yararak suların göle boşalmasına yol açıyor. 3. saniyede iki dev taş göz kapağı açılıyor ve koyu amber renkli gözler ortaya çıkıyor. Gözbebekleri yavaşça minik gezgine odaklanıyor. Devin başındaki ormandan bir kuş sürüsü havalanıyor. Dev başını kaldırmaya başlıyor, kadim çamlar kendi ağırlığı altında sallanıyor. Sakalının köklerinden şelaleler akıyor; yer değiştiren su kanoyu yükseltirken gezgin dengesini korumaya çalışıyor.

6. saniyede dev daha yakına eğiliyor. Kamera su hattına doğru inip ardından yukarı kalkarak devin yüzünün ezici büyüklüğünü gösteriyor. 8. saniyede hafif bir gülümseme beliriyor. Dev devasa parmağını uzatıp kanonun pruvasına karşılık vererek nazikçe dokunuyor. 9. saniyede kano geriye doğru kayarken bir dalga kameraya doğru hızla ilerliyor ve son karede merceği tamamen suyla kaplıyor.

Fotogerçekçi jeolojik dokular, fiziksel olarak doğru su simülasyonu, gerçekçi kütle ve atalet, doğal atmosferik pus, hafif el kamerası hareketi, tutarlı anatomi ve yumuşak difüz gün ışığı. Kayaların yer değiştirdiği, ağaçların gıcırdadığı ve suyun hışırdadığı gerçekçi sesler. Kare 1:1 format. Kesme yok, metin yok, diyalog yok, müzik yok.
```

