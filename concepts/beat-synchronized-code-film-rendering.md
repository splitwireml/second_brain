---
title: Beat-Synchronized Code Film Rendering
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [video, coding, rendering, workflow, audio, music, skills, mcp, evaluation]
sources: [raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]
---

# Beat-Synchronized Code Film Rendering

A code-authored film workflow: a brief becomes a beat sheet and block spec, audio supplies the measured beat grid, a web-page engine renders camera/type motion, and frame-level checks gate the final file. The October 29, 2026 [[scenario]] / [[kinetic-film]] article is one source-described implementation within [[code-first-launch-video-production]], not a reproduced quality or compatibility benchmark. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Ownership and handoffs

- **Brief → beat sheet:** one or two words per beat, one block per phrase, with the drop marking the film's turn. Time everything in beats so cuts land on the music.
- **Beat sheet → score and sound kit:** for a new film, the `scenario-kinetic-film` Claude skill uses Scenario MCP to generate music at an exact tempo, measures the resulting track's downbeats and drop, then generates one-shot sounds for cuts. No numeric tempo for a new brief is prescribed.
- **Beat grid → spec → code:** a short spec places blocks on the grid. The engine draws a moving camera, whip pans, colour grounds/flips, extruded 3D type, camera fly-through letters and real motion blur; a sound plays on every cut. Huge words hit every beat. Each film is one web page, rendered frame by frame through headless Chrome at 4K, not a timeline or generated motion.
- **Assets versus motion:** Scenario supplies the music and sound effects, not generated visual motion or footage. The shown film specifically reuses earlier Scenario music/effects plus recorded key clicks; do not relabel that existing score as a newly generated MCP run. The block thumbnails below are linked illustration assets, not evidence that Scenario generated the code-authored motion.
- **Render → acceptance:** measure stillness, longest hold, motion, cuts, size and phone playback frame by frame. A film that parks between hits fails. The article claims a brief-to-checked-4K workflow; it does not supply the installed engine/scripts or a render we executed. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Shown film and measured claims

| Dimension | Source-described value / boundary |
|---|---|
| Structure | Fourteen scenes on a 174 BPM phonk track, ending on the Scenario logo; the block library contains thirteen blocks, not fourteen block types. |
| Runtime | `51.8 s · 3,108 frames`; no explicit output-fps configuration is supplied, so do not borrow another source's 60fps settings. |
| Authorship | “one web page, no timeline, no plugins, rendered on a laptop”; code made every frame. These are the article's claims. |
| Stillness | `30%` still frames before the end card; the check asks for `40% or less`. |
| Longest holds | `0` holds longer than `0.6 s` before the end card. |
| Cut density | `8.5` hard cuts every `10 seconds`. |
| Master and playback | `< 1 GB` 4K master, checked on the hardware decoder phones and QuickTime use. Exact codec, profile, bitrate and pixel dimensions are not supplied. |

These figures are the published demonstration's reported checks, not local measurements or general guarantees. The end-card exclusion applies specifically to stillness and hold counts. A fourteen-scene film and thirteen-block library are separate quantities, not a source error to silently normalize. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Block mechanisms and exact illustration-asset handoffs

All thirteen source block entries, alt-text examples and literal `.webp` destinations are mechanically preserved below. `OPUS 5.5` is a Hero thumbnail's text, not a specified execution-model dependency. Variable-width Stretch type, Graph curves/numbers/fly-through, Notes preview response, Counters slot reels, Progress frame conveyor, Chain camera move and Rewind playback remain distinct mechanisms; do not compress them to generic animation. No images were fetched or visually inspected. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Thirteen blocks, _one beat grid._

- ![EVERY flying out of a burst of light](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/13acab56c3b0f1e1c8592a83f40c3a41716a95eb83475bd96b472bd17760a0e1/b-words.webp)**Words** one idea per beat: slams, stacks, splits, cuts
- ![NO TIMELINE. over a timeline split by a slash](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/39e6314340398b9e5d078d1c3e890d137c51c7e8b8989565e7abf1dcc4539859/b-strike.webp)**Strike** NO, then the old way dies
- ![A giant 0 next to the word KEYFRAMES](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/fb3acfc776e32a4ddbc47349a5b3e2a9e13194685702233837c3319f2d0e4357/b-graph.webp)**Graph** a curve, a number, a fly-through
- ![OPUS 5.5 in extruded 3D letters](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/60007c2284ab11f66ef74733bbbbd49661ae3357d77c22afeb72bb6ac9db827c/b-hero.webp)**Hero** the name in 3D, orbited and lit
- ![A brief typing itself with highlighted keywords](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/f13ddb94564ddae3e210a6d5aae7b98e8d0a850c1a08a1fb3ca994ba3e5bf077/b-prompt.webp)**Prompt** the brief types, Enter is the drop
- ![ELASTIC. stretched on an orange ground](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/5f886e2d5ecc6d30c9f8d180adaa0ed679b201c42e821e9871a258bf44446150/b-stretch.webp)**Stretch** type on the variable width axis
- ![The camera flying through the word FLIES](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/02b987b0cd3a7cebc43407b8bf190c742b4b048d5026acf5a9a89f330a36af59/b-fly.webp)**Fly** a camera through 3D words
- ![ELASTIC. punching over a starburst in a preview window](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/a4f3058fe14cde4cabe4f70230de90e61e83611d35a9275987264af0249315cb/b-notes.webp)**Notes** type a note, the preview answers
- ![A slot-reel number over a plane of code](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/9695440454d42b52f71c1536d08917a02d818e530176e8cdecc62814d3f116b0/b-counters.webp)**Counters** numbers on slot reels over the source
- ![RENDERED ON A LAPTOP. with frames on a conveyor](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/0a88235f2df834d4365d0533eb9fab7cc2b1b49958c9ae72c31375643659b9ed/b-progress.webp)**Progress** a claim that renders itself
- ![BRIEF, CODE and FILM. joined by a glowing line](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/cabc199521e807cac486ba1cfe09623ffce600c86e9468f1453f409e12eaa74c/b-chain.webp)**Chain** input to output, one long camera move
- ![The film rewinding inside a tilted playback window](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/5cfa40989822f4e5bf0234ae2445e90c3f9baa35363d1c48904f53878b5de803/b-rewind.webp)**Rewind** the film so far, backwards
- ![The end card with a line and a wordmark](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/564468efe9ed2fcfa58ca0094af90ae368eccb213b31e09c7786f89358ddfb5a/b-logo.webp)**Logo** the end card, on the last hit


## Skill package, connections and local runtime

The exact source package/link/setup block is mechanically retained below. The ZIP is advertised as the engine, blocks, this film's spec and mixing/rendering/checking scripts. Scenario MCP is the generation connection, not the renderer. Motion renders on the user's machine; Scenario music/sounds consume credits priced before each run. Node is specified as `Node 18`, not an inferred “18+”. No shell install command, skill invocation, parameter schema, script filename, code, exact long prompt or numeric credit price appears in this export. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Your brief, _your film._

[Claude skill · ZIP\\
**scenario-kinetic-film** \\
The engine, its blocks, this film's spec, and the scripts that mix, render and check.\\
**Download ↓**](https://iieqkinwjorxrzjp.public.blob.vercel-storage.com/explorations/2217ab5dbd452185a5c3c1509994da46b1ac20d2ebeaa888536244372ce73ebf/scenario-kinetic-film-skill.zip?download=1) [Scenario MCP\\
**Connect your agent** \\
The skill generates the music and the sound kit through it.\\
**Set it up ↗**](https://mcp.scenario.com/?referral=experiments-kinetic-film&utm_source=scenario.com&utm_medium=experiment&utm_campaign=kinetic-film&utm_content=scenario-mcp) [Scenario\\
**Make yours** \\
Start creating on Scenario.\\
**Start creating ↗**](https://app.scenario.com/login?referral=experiments-kinetic-film&utm_source=scenario.com&utm_medium=experiment&utm_campaign=kinetic-film&utm_content=create-yours)

**Needs** Claude Code with the [Scenario MCP ↗](https://mcp.scenario.com/?referral=experiments-kinetic-film&utm_source=scenario.com&utm_medium=experiment&utm_campaign=kinetic-film&utm_content=scenario-mcp) connected, Node 18 with Playwright, ffmpeg, and Python 3 with numpy and OpenCV. The motion renders on your machine; the music and sounds use Scenario credits, priced before each run.


## Complete citation post (mechanically preserved)

```text
R.I.P. Higgsfield Katana.

We reverse engineered it into a Claude skill you can feed your agent.

Download the skill: https://t.co/bS2hdjHh8v

> describe your product, game or brand in a few lines

> Claude writes, animates and cuts the whole film to the beat, 4K out

> Scenario makes the music and sound effects

Higgsfield influencers kept promising the Katana setup and never sent it, so here's the whole skill.
```

^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

The post's “R.I.P. Higgsfield Katana”, reverse-engineering and influencer-delivery allegations are Scenario's promotional framing, not an independently checked comparison, rights assessment or documented reverse-engineering procedure. Its three quoted instructions establish describe-product/game/brand → Claude writes/animates/cuts to the beat → Scenario audio → 4K out; they do not provide a fuller prompt or download contents. No ZIP, MCP endpoint, Scenario login, shortened link or film was opened; no source command or render was executed. The full external-article export is already local, but linked artifacts remain uninspected. ^[raw/articles/article-kinetic-film-launch-films-in-code-made-with-scenar-2115809258105115074.md]

## Related

- [[code-first-launch-video-production]] — mature hub; its Remotion, Fable, Mixkit and other HTML pipelines retain their own source-specific interfaces and settings.
- [[kinetic-film]] — named skill/engine demonstration.
- [[scenario]] — source publisher and music/sound generation platform in this workflow.
