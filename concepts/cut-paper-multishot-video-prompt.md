---
title: Cut-Paper Multi-Shot Video Prompt
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: [ai-video, video-generation, prompting, workflow, audio, image-to-video]
sources: [raw/articles/xarticle-a-one-shot-45-second-clip-generated-from-a-single--2132440401092997335.md]
---

# Cut-Paper Multi-Shot Video Prompt

A bounded technical supplement to [[ai-video-director-workflow]]: [[techhalla]]'s source-described single-starting-frame video direction contract combines a material/world specification, locked cast/props, a complete timed shot list, event-cued diegetic sound and repeated global consistency constraints. The full prompt cannot fit the already mature director page's 200-line limit, so its literal detail lives here rather than in a competing umbrella concept. ^[raw/articles/xarticle-a-one-shot-45-second-clip-generated-from-a-single--2132440401092997335.md]

## Contract and evidence boundaries

- **Input claim:** one reference image used as a starting frame plus the prompt; the image itself is unavailable locally. Opening composition is an instruction in the text, not an inspected image description.
- **Generation claim versus shot structure:** the introduction calls the result a “one-shot 45-second clip”; the prompt instead specifies a multi-shot sequence with hard cuts between 13 numbered shots, with the written intervals running from 0–3s through 41–45s. Preserve both statements: do not silently rewrite the claim as an unbroken take or assert a measured duration, shot count or cut count for an unseen render.
- **Timing contract:** 12 frames per second / 12 fps is a requested stop-motion style/timing value, not a verified output frame rate. The audio's avalanche stop at 26s and the visual stop in Shot 9 (25-29s) are retained as separate source timing values, not rounded into one timestamp. The source's other sound cues remain exact below.
- **Continuity contract:** material, character and prop locks repeat globally, while individual shots stage their own visibility and actions. These are instructions, not proof that the rendered clip follows them; no image contents, implementation, model, interface, resolution, output format, editing pass or success measurement is supplied.
- **Source separation:** this example does not name the Seedance, Grok Imagine or HappyWan routes described by other director sources. [[character-consistent-ai-video-workflow]] supplies adjacent identity/accepted-state context, not a missing toolchain for this post.

## Complete source introduction and prompt — verbatim

The following entire local body is mechanically extracted, including the source's intro, enthusiasm, `prompt` label, every shot, both frame-rate spellings, sound constraints and final consistency exclusions. It is archival text, not an executed generation. ^[raw/articles/xarticle-a-one-shot-45-second-clip-generated-from-a-single--2132440401092997335.md]

```text
A one-shot 45-second clip, generated from a single reference image as starting frame + a good prompt.

This is absolutely insane 😯

prompt

[WORLD]
A cut-paper stop-motion animation: every element is layered hand-cut paper and card in a deep diorama with real shadows between the layers, visible paper fibres and torn edges, soft backlight glowing through thin tissue layers, snowflakes of tiny paper dots hanging on threads, stop-motion timing at 12 frames per second, miniature depth of field. A steep snowy mountain slope with paper pine forests, a frozen river, and a paper village with warm lit windows in the valley. Inventive handmade camera: layers sliding past at different speeds for parallax, low shots along the snow surface, a big overhead of the whole diorama. Multi-shot sequence with hard cuts between 13 shots. Everything is already moving in the very first second.
[CAST + PROPS - LOCKED]
- The girl: about ten, a red paper coat, a white knitted hat, two dark braids, mittens. Same girl in every shot.
- Her wooden sled with a rope.
- The avalanche: a huge rolling wave of torn white tissue paper and cotton wool.
- Her shaggy grey paper dog waiting at the bottom near the village.
[SHOT LIST]
Multi-shot sequence with hard cuts between 13 shots.
Shot 1 (0-3s) exactly the opening composition: the girl races her sled down the steep slope while the tissue-paper avalanche crashes down the mountain behind her, paper pines bending.
Shot 2 (3-6s) close on her face, braids flying, eyes wide; she looks back over her shoulder.
Shot 3 (6-9s) low shot along the snow: the avalanche rolling toward the lens, layers of paper tumbling over each other, trees snapping and flipping into the wave.
Shot 4 (9-12s) she leans hard and steers the sled between two paper pines, missing one by a hair.
Shot 5 (12-15s) a paper rock ledge ahead; the sled launches off it and flies through the air over the layers.
Shot 6 (15-18s) she lands hard, nearly tips, digs one mitten into the snow and rights the sled.
Shot 7 (18-22s) big overhead of the diorama: the tiny red figure, the white wave spreading behind her, the village and the frozen river below.
Shot 8 (22-25s) the frozen river: she shoots across the ice, the paper ice cracking into pieces behind her runners.
Shot 9 (25-29s) the avalanche hits the river and stops, piling up in a great white wall of torn paper at the bank, snowflakes swirling.
Shot 10 (29-33s) she rolls off the sled in the snow at the edge of the village, breathing hard, and turns to look.
Shot 11 (33-37s) the grey paper dog bounds up and knocks her over, licking her face; she laughs.
Shot 12 (37-41s) the village doors open, little paper villagers with lanterns step out, staring up at the mountain.
Shot 13 (41-45s) wide, almost still: the girl and the dog sitting on the sled in front of the warm windows, the white wall of paper snow stopped at the river, snowflakes drifting.
[AUDIO]
Only diegetic sound. Wind, the hiss of the sled runners, a deep rumbling roar of the avalanche growing from 0s, paper rustling and tearing, trees cracking at 6s, the sled thumping down at 15s, ice cracking at 22s, the avalanche booming to a stop at 26s then silence, panting, the dog barking at 33s and the girl laughing, villagers murmuring at 37s. No music. No on-screen text, no subtitles.
[CONSISTENCY]
Same girl, same red coat, same sled and dog in every shot. Everything stays cut-paper stop-motion from start to finish: paper layers, real shadows between them, torn edges, 12 fps stop-motion timing. No live action, no CGI smoothness, no logos.
```

## Related

- [[ai-video-director-workflow]] — parent direction hub.
- [[techhalla]] — source author; outcome claims are attributed.
- [[character-consistent-ai-video-workflow]] — adjacent reference and continuity discipline.
