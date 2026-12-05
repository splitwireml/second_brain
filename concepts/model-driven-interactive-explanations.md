---
title: Model-Driven Interactive Explanations
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [education, learning, html, simulation, claude-code, skills, testing, video]
sources: [raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
---

# Model-Driven Interactive Explanations

A technical supplement to [[html-as-agent-output-format]]: answer a causal question with a runnable machine, not a static diagram. [[elvar-official]]'s October 18, 2026 [[anatomy]] article supplies the ten complete prompts below. They are **mechanically extracted archival instructions, not executed builds**. Source licence, dependency, timing, physics, audience, output-quality and popularity claims remain attributed; no unavailable screenshot, implementation, repository or linked-site content is inferred. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Artifact and causal contract

The figure is **one standalone HTML page**, opened in a browser on a laptop or tablet. Its six parts are: (1) recognisable object built from small parts, including bolts, gauges, drip tray and scale under the cup; (2) ordered step buttons, only the next live, with **Manual** waiting for each press and **Auto** looping; (3) a cutaway showing the working piston, spring and water inside the group head; (4) gauges, built-in displays and chips all reading **one small model** for dose, boiler, brew pressure, cup grams, shot time and milk temperature; (5) one top hint per step plus action sound words **grrrr, tok, psssh, knock**; (6) one sentence: **a spring makes the pressure**. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

The demo sequence is **grind → tamp → lock → pull lever → release**, then milk/pour/new cup as specified below. Elvar reports **10 minutes** for an espresso build with a spring pushing water through coffee at **9 bar**, claiming every displayed number comes from the real machine. Coffee machine, car engine, fridge and one's own product are example subjects. Kids are the claimed strongest audience: a pump filling a tyre reportedly drew **122,818 views**, a load-and-start washing machine **110,691**; these are not learning-outcome measurements. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Stages 1–2: setup and question selection

See [[anatomy]] for the exact installer/clone commands, `/anatomy` invocation, **Node.js 22.20 or newer**, Claude-plan eligibility, Google Chrome headless checking, and video-only **ffmpeg/Python 3** prerequisites. Nothing was installed. Prefer a question with **a moving part and a number**, especially one the author/operator cannot answer. The five unbuilt suggestions are preserved literally: ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

1. How does a toilet refill after a flush?

2. How do bike gears make pedalling easier?

3. How does a key open a lock?

4. How does a lift stop at the right floor?

5. How does compound interest grow $100 a month?

## Prompt 1 — Stage 3: build the machine

```text
/anatomy Someone asked me: "[How does an espresso machine make coffee?]"

Answer with a machine, not a diagram. Build a real, recognisable [lever espresso machine with a burr grinder beside it, a portafilter, a tamper, a milk jug and a cup on a scale], made of many small parts, in isometric view, as one standalone HTML page.

The steps are buttons in a column on the left: [Grind 18 g] [Tamp] [Lock it in] [Pull the lever] [Let go] [Steam the milk] [Pour] [New cup]. Only the next step is clickable. Each button plays that step on the machine itself.

Cut a window into the part where the real work happens [the group head: the piston, the spring and the water inside]. The viewer sees the cause and the result together.

Write one small model of the real thing as a pure function before you draw anything. Drive every number on screen from it: [18 g of coffee in, 36 g of espresso out in 27 s, brew pressure 9 bar falling to 6 as the spring opens, boiler at 1.1 bar, milk from 4 °C to 62 °C in 36 s]. Show them live on gauges, on displays built into the machine and as small chips under the figure. If you are not sure a number is real, say so and tell me where it comes from.

Under the figure, one line: "The big idea: [a spring makes the pressure]."
```

Swap everything in **[brackets]**. Build the **pure function before drawing**, so gauge, scale and shot clock cannot disagree; ask for uncertainty and number provenance rather than guessing. Elvar reports a build self-check of **shot 27.0 s, first drops at 5.4 s, yield 36 g**, not output reproduced here. One big idea is mandatory: an explanation requiring two is judged unfocused. All later machines reportedly reuse this prompt with new brackets. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 2 — Stage 4: glance-readable interactions

```text
Make it readable at a glance without dumbing down the numbers:
- one short hint at the top for each step, simple enough for a 7-year-old: what is happening and why
- big pill buttons with a number in a circle; the running step lights up, finished steps fade
- a small handwritten sound word on each action: grrrr at the grinder, tok when the basket locks, psssh at the steam wand, knock when the puck comes out
- a speed badge whenever a step runs faster or slower than real time (×4, ×1/20), computed from the real seconds
- a switch with 2 modes above the steps: Manual by default, where nothing moves until someone presses a step and the next button pulses; Auto, where the machine runs every step by itself on a loop. Remember the choice between visits
- a "Start over" link that puts the machine back at step 1
- [optional] 3 numbered step cards under the figure, a small robot mascot and a "Show me" button that plays the whole thing
```

The **7-year-old** hint test is for readability, not permission to simplify away numbers. Manual is default; the next button pulses, mode choice persists between visits, running/finished steps differ, and Start over resets to step 1; step cards/robot/Show me remain optional. Elvar reports **27 real seconds** playing in **6.5** with badge **×4** while the clock reads **27 s**; the car-engine contrast is **800 rpm** idle played at **×1/20**. These are source examples, not recalculated or corrected values. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 3 — Stage 5: visual style

```text
Style: a hand-inked children's book, not a technical drawing.
- dark navy ink outlines, 1.2 px, flat colour fills with 3 tones per colour (top lightest, sides darker)
- cream paper background (#f5f0e5), one bold colour per object, chrome and brass for the metal parts
- colour swatches under the figure that recolour the machine
- short, hard-edged, warm grey shadows (#ddd4c3) falling just behind each object; never blue or purple
- every dial, display and label sits on a face that nothing else hides
```

The initial implementation reportedly had a **long purple shadow** and a **gauge hidden behind the group head**; this prompt encodes those fixes. Preserve **1.2 px**, three-tone face lighting, the exact cream/warm-grey colours and visible-face constraints rather than generic “children’s illustration” styling. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 4 — Stage 6: critic checks

```text
Before you show me anything, check it like a critic:
1. Capture a still in the middle of every step and read each one: a part hidden behind another part, text that overflows its box, a number that disagrees with the model.
2. Scrub every move longer than 1 second at 0.1 s steps and count how many pixels change per frame. A frame that changes 3x more than its neighbours is a jump: find it and fix it.
3. Slow moves must be continuous. Never step through pre-drawn poses on a move that takes longer than a second.
Tell me what you checked and what you fixed. Show me the stills.
```

The requested report is **what was checked, what was fixed, and the stills**. Elvar says one lever frame at one angle became a giant black disc: normal rising frames changed **900 to 1,400 pixels**, the bad frame **95,245**; after fixing it, **all 612 frames** of the rise reportedly showed no jump. These are narrated self-check results, not inspected frame evidence; the source does not supply the pixel-diff script or pure-function implementation. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 5 — Stage 7a: make the tour seekable

```text
Make the tour recordable:
- add window.seek(t) that replays the whole tour from zero to time t. Any frame can then be drawn in any order
- with ?render in the URL, the page stops its own clock
- draw a cursor that walks to each button and presses it a moment before the step starts
- cut the whole tour to 36 seconds: 0.7 s between steps, the first click at 0.9 s; the main moment [the shot] stays the slowest step
```

Run the next **three prompts in this order**: recordable tour → recording → score. `window.seek(t)` replays from zero so arbitrary frames are deterministic; `?render` halts the page clock. The synthetic cursor leads each action, with a **36-second** tour, **0.7 s** gaps and first click **0.9 s**; the main shot remains slowest. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 6 — Stage 7b: record every frame

```text
Record it: open the page with ?render in headless Chrome, call window.seek() for every frame at 60 fps at 1500×1320, screenshot each frame and pipe them into ffmpeg as H.264, yuv420p, faststart. Then make a contact sheet with one frame every 3 seconds and show it to me.
```

The handoff is **HTML in headless Chrome → `window.seek()` per frame → screenshots → ffmpeg H.264/yuv420p/faststart → contact sheet every 3 seconds**. Elvar contrasts this with screen-recorder frame drops and reports **2,160 frames, 36 seconds, 4.5 MB**, with a claimed **60 fps** result. No actual page, video, contact sheet or recording script is supplied or produced by this ingest. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 7 — Stage 7c: synthesize and mux the score

```text
Score it in code, no samples and nothing to license: a 36-second lo-fi bed at 84 BPM with soft electric piano on Fmaj7, Em7, Dm7, Cmaj7, a round bass, brushed drums after the first bar and faint vinyl crackle. On top, quiet sounds at the exact seconds of the picture: a click on every button press, the grinder's hum, the steam hiss, a thin trickle while the espresso runs. Master to -14 LUFS with the true peak under -1 dB and mux it into the video with ffmpeg.
```

Audio is **generated in code**, without samples; the prompt claims nothing to license, not a legal/licensing audit. Preserve exact chords, **84 BPM**, brushed-drums entry, vinyl texture, synchronized button/grinder/steam/espresso sounds, **-14 LUFS** and true peak **under -1 dB**, then ffmpeg muxing. No soundtrack, loudness measurement or codec pipeline was executed. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 8 — Stage 8: isolated parallel machines

```text
Build these machines in parallel, one agent per machine: [vending machine, washing machine, toaster, microwave, pencil sharpener, smoke alarm, fridge, capsule toy machine, photo booth].
Every agent follows the rules of my espresso machine: the same look, the step buttons, the window into the mechanism, one model that drives every number, one big idea.
Give each one its own fact to prove, with the real number behind it: [the microwave measures the speed of light off a chocolate bar, 6.12 cm between the melted spots].
Each agent works in its own folder, never edits the shared files and checks its own stills before it reports back.
```

Only **after one figure works**, fan out **one agent per machine**; each has its **own folder**, **never edits shared files**, and **checks its own stills before reporting**. Carry the espresso look, step buttons, cutaway, common-model numbers and one big idea into every build. The **6.12 cm** melted-spot example makes the microwave prove the speed of light by drawing a **standing wave**, not merely a box/plate; source physics is not independently validated. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Prompt 9 — Stage 9: one published site

```text
Put my figures on one small site:
- a front page with one card per figure: a still from its best moment, the name and one line about what it answers
- each figure on its own page with a nav on top: a menu with a thumbnail of every machine, and the ← → keys switch machines
- Space or Enter runs the next step
- a 1200×630 preview card for every page, made from a still in the middle of a step, with absolute image URLs so the card shows up when the link is shared on X
- links to other sites open in a new tab, so the machine stays where the viewer left it
- deploy it to Vercel and point my domain at it
```

After **2 or 3 figures**, publish one address: front-page cards, best-moment stills, individual pages, thumbnail menu, keyboard navigation/step activation, **1200×630** social cards with **absolute image URLs**, external-new-tab state preservation, **Vercel** and domain handoff. Source card lines are preserved below; no hosting or DNS action occurred. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

The one line under each card does the selling. Mine are: "Where 9 bar comes from, and why a spring is enough to make it." "Why the bunny slips 17 times, and who decides the 18th." "Measure the speed of light with a chocolate bar."

## Prompt 10 — Bonus: parameter perturbation

```text
Add one slider for [the dose, 9 g to 22 g] and run the model again when it moves: [a light dose runs fast and thin, a heavy one chokes]. Show the result in the same gauges and numbers.
```

The **9 g to 22 g** dose slider reruns the **same model** and updates the **same gauges and numbers**: light dose fast/thin, heavy dose chokes. This turns interaction into parameter exploration rather than a separate decorative animation. Elvar closes by claiming **12** built examples, all free at **visual-learning.app**. No figure or educational effect was tested. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Related

- [[skill-based-agent-architecture]] — explicit authoring, browser validation and isolated-agent contracts.
- [[anatomy]] — runtime/setup boundary; not an OpenUI, AG-UI, A2UI, HyperFrames or MCP implementation claim.
