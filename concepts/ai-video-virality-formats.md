---
title: ai-video-virality-formats
created: 2026-04-20
updated: 2026-12-29
type: concept
tags: [content-marketing, seedance-2-0, tiktok, virality, ai-video, ai-ugc]
sources: [raw/articles/frederikfeldt-ai-video-formats-2026-04-20.md, raw/articles/xarticle-every-viral-ai-video-format-explained-in-1-article-2074886930479620587.md, raw/articles/xarticle-how-i-predict-viral-videos-before-they-explode-2074798903124259223.md, raw/articles/xarticle-weve-generated-5b-views-heres-how-to-go-viral-ever-2082122676580098492.md, raw/articles/thread-Deserclaude-2131088324253344150.md, raw/articles/thread-finnardley-2131019245681050075.md, raw/articles/thread-SmeshTalk-2136932537268060216.md]
---

# ai-video-virality-formats

Reusable short-form AI video structures that consistently generate viral reach. Earlier notes captured three familiarity-based formats from @FrederikFeldt; John Virality expands the map into 11 formats organized by neurological interrupt, completion-rate mechanic, product fit, and model recommendation.

## Format 1: Before & After Transition

**Performance:** 4.4M likes (record)

**Structure:**
- First half: Old version of character (struggle era, messy hair, tired eyes, cheap apartment)
- Second half: Present day (put together, happy, kids, nice place)
- Trending transition sound (the sound does 80% of the work)
- Match transition timing exactly to the sound's beat drop

**Why it works:** Everyone romanticizes their own glow-up. Viewers project their own journey onto it. People share because it says something about *them*.

**Execution requirements:**
- Two distinct visual identities (not just different outfit — different everything)
- Clean transition matching sound timing exactly
- Generate each half separately in Seedance, stitch in CapCut

## Format 2: Slideshow Story Arc

**Performance:** 1.7M likes, 27 slides, 80% swipe-through rate

**Structure:**
- Snapchat text banner hook ("omg you guys are so cute" or similar)
- Story with emotional arc (pregnancy journey, building something from nothing)
- 20-30 slides (under 15 doesn't build enough momentum)
- Every slide must contain at least one recognizable brand

**Why it works:** Dwell time is the algorithmic signal. Someone swiping through 27 slides = >1 minute on the post = TikTok pushes it harder.

**Key detail:** AI images without brands feel sterile. Real life has logos everywhere. Content needs to too (Starbucks, Target, Nike, Amazon, etc.).

## Format 3: Viral Copy with Product Twist

**Performance:** Copies of viral videos outperforming originals (one copy got 3M likes vs original's 1M)

**Structure:**
1. Find a video already going viral (millions of views, still climbing)
2. Copy it exactly (same sound, format, clip timing, transitions)
3. Use AI to generate your character in the same structure
4. Weave your product naturally into the character's story

**Why it works:** You're leveraging a format the audience already proved they like. Familiarity = trust = engagement.

**Critical requirement:** Must have a persona bible — a 600+ line backstory for your AI character. Random AI girl holding random product = ad. Fully developed character with backstory = content people care about.

## John Virality's 11 AI Video Formats

The 2026 John Virality map shifts this page from a three-format Seedance playbook into a broader format taxonomy for TikTok, Instagram Reels, and YouTube Shorts. Each format specifies the attention mechanism, best-fit product category, and suggested Higgsfield/model route:

| Format | Mechanism | Best fit | Model note |
|---|---|---|---|
| Surreal physics hook | Physical-impossibility interrupt before conscious evaluation | supplements, wellness, beauty, food, luxury | Kling 3.0 or Cinema Studio |
| Freeze-to-motion | Still image becomes animated, creating completion-rate curiosity | ecommerce, fashion, food, strong product photography | Seedance 2.0 |
| Self-insert viral loop / AI dance | Identity expression: the viewer or sharer is literally inside the content | consumer apps, entertainment, lifestyle challenges | Soul |
| Cakeify, squish, melt, inflate | Tactile/physics violations that trigger “is this real?” ambiguity and ASMR-like satisfaction | food, novelty, DTC product, beauty/fashion transitions | Kling 3.0, Seedance 2.0, Cinema Studio |
| Lore fabrication spectacle | Escalating origin/evolution story where each stage implies a bigger next stage | mobile games, entertainment apps, story-led products | Cinema Studio or Veo 3.1 |
| Cellular spectacle | Documentary-style biological visualization that lowers ad skepticism | supplements, wellness, health, skincare | Cinema Studio |
| Ambiguity clip | Footage sits between real and fake, driving epistemic-uncertainty sharing | launches, pre-launch hype, entertainment marketing | Seedance 2.0 or Veo 3.1 |

The practical selection rule is product-fit first: invisible value propositions need cellular spectacle and physics hooks; visual products can use freeze-to-motion and melt transitions; identity-driven apps use self-insert loops and dance templates; games use lore fabrication and ambiguity; broad-awareness products can use cakeify/squish/inflate; pre-launch campaigns lean on ambiguity. ^[raw/articles/xarticle-every-viral-ai-video-format-explained-in-1-article-2074886930479620587.md]


## Format Discovery Loop

Fokki's July 2026 article adds a research layer before format selection: build a swipe feed of roughly 40 faceless channels in one lane, log breakouts daily, and score each candidate by `video views / channel median views` rather than raw view count. In this framing, an outlier score above 10 is signal and above 30 is a format to adapt during the current two-week window; the topic is disposable, while the repeatable shape is the asset.^[raw/articles/xarticle-how-i-predict-viral-videos-before-they-explode-2074798903124259223.md]

The operational loop is `Research → Claude → CapCut → Make → Views`: Claude groups outlier hooks into reusable formats and generates new concepts, CapCut turns shot lists into 9:16 shorts, and Make publishes to TikTok, Shorts, and Reels before writing 48-hour performance back to the same sheet. This makes the format library self-improving instead of a static prompt pack.^[raw/articles/xarticle-how-i-predict-viral-videos-before-they-explode-2074798903124259223.md]

## Why These Three Work

All three trigger the same psychological response: **familiarity**.

- Before/after: familiar structure, new character, instant trust
- Slideshow: familiar context (something a friend shared), emotional investment
- Viral copy: literally a format already validated by the audience

Familiarity → trust → engagement → algorithmic distribution. The algorithm pushes what people engage with, and engagement comes from trust, which comes from familiarity.
## Three-vector execution variant

Sleep's TikTok article does not add a new individual video format to this page's format taxonomy; it adds an operating layer for testing formats at volume. Each of 8 daily clips must vary the hook, opening visual, and sound, while all 8 are clustered inside a 2-hour regional traffic window. The source's concrete cadence is 6:00, 6:15, 6:30, 6:45, 7:00, 7:15, 7:30, and 7:45pm local time, repeated for 14 days without reducing output after a hit. ^[raw/articles/xarticle-weve-generated-5b-views-heres-how-to-go-viral-ever-2082122676580098492.md]

The named production stack is Claude (56 hook variations/week, $20), ElevenLabs (AI narration, $22), Arcads (avatar variation over the same script, $200), CapCut (edit, hook overlay, caption, free), Metricool (2-hour-window clustering, $22), and TikTok analytics (identify the cluster that hits, free). The source gives no model/version, hook prompt, API/interface, file format/path, scheduler configuration, or handoff schema; these named roles and costs are source-described. ^[raw/articles/xarticle-weve-generated-5b-views-heres-how-to-go-viral-ever-2082122676580098492.md]

The source claims the system produces 112 clips over 14 days and can move from 2K views to 50M+ cumulative views by combining volume, velocity, and signal density. Those reach figures, the 5M post-hit rule, the claimed 72-hour baseline reweighting, and the $264 four-platform total remain unverified promotional/operational claims rather than evidence that any particular format or model generalizes. ^[raw/articles/xarticle-weve-generated-5b-views-heres-how-to-go-viral-ever-2082122676580098492.md]


## Deser apps: contested skill-to-views promotion (2026-12-10)

[[deserclaude]] (@Deserclaude) claims “not 1 single video under 4.8M views” and calls the Zack D Films-style format a “money glitch”. The advertised process is only **grab the free skill → send it to Claude → print millions of views**. The capture contains one creator post and 35 replies, not an author-written tutorial or a demonstrated production pipeline. The 4.8M floor, authorship, quality, revenue and repeatability are unverified promotional claims; no channel, video sample count, analytics export, monetization data or production run establishes them. ^[raw/articles/thread-Deserclaude-2131088324253344150.md]

### Complete root post (mechanically extracted)

```text
I just killed Zack D Films
not 1 single video under 4.8M views.

this format is literally a money glitch 

1. Grab the free skill at https://t.co/d5NBZspSMv
2. Send it to claude
3. Print millions of views

thank me later. https://t.co/rB9lMiCqZU
```

^[raw/articles/thread-Deserclaude-2131088324253344150.md]

### Reply evidence is not creator clarification

| Reply author | Visible claim/question and boundary |
|---|---|
| a s (@48djds4mrtj) | Says the post appears coded with Claude while the linked material appears to use a video model; supplies `https://t.co/YvCUakQw8w`. This is a viewer's unresolved mechanism question, not evidence for code rendering or a named video model. |
| jalen erso (@elvendor31) | Asks whether Claude was connected to Higgsfield and asserts Claude cannot make such 3D characters. This question does not establish a Higgsfield integration or a capability limit. |
| MAILLUM (@AilenBoyy) | Asks for the skill name for rapidly escalating camera movement; no name or camera-control implementation is supplied. |
| Luke (@lukeforstrategy) | Alleges the video is not the creator's and the creator is selling a skill that did not make it. This conflicts with the root's free-skill framing but establishes neither ownership nor actual payment terms. |
| MD Shakib Hasan (@WestonShakib) | Says they grabbed the free skill and are still waiting for millions; an anecdotal reply, not a reproducibility test. |
| Yash (@DalviYashraj) | Contrasts “Printing millions of views” with “Wasting millions/billions of tokens”; rhetorical cost criticism, not measured token use. |
| Berry Belfout (@BerryBelfout), not fidelio (@fideliowastaken), Gabe (@Gabeeyiw) | Respectively question earnings, ask why a profitable operator is promoting it, and allege viewbotting; none supplies revenue or fraud evidence. |
| Krish Bhakta (@KrishBhakta05), kaanumay (@kaanumay) | Criticize animation quality and excessive camera movement; these are viewer reactions, not inspected-media findings or objective benchmarks. |

^[raw/articles/thread-Deserclaude-2131088324253344150.md]

Other replies mix thanks/praise, Zack D Films defenses, objections to AI/slop and dead-internet-style content saturation, attribution complaints, and jokes; they do not supply missing implementation evidence. Omar (@kouhxp) mentions @atmoio and asks about “enjoy content studio”; this does not establish a tool relationship. Wordz (@crassusclay) posts only `https://t.co/KwctBuGzJR` after the mention. All reply bodies and authors remain verbatim in the raw source. No additional @Deserclaude post appears in this capture, so no creator clarification resolves the mechanism, ownership, free-versus-selling or outcome questions. ^[raw/articles/thread-Deserclaude-2131088324253344150.md]

### Unavailable skill/media and workflow boundary

The free-skill destination `https://t.co/d5NBZspSMv`, the root media/link `https://t.co/rB9lMiCqZU`, and the reply links are preserved literally but were not expanded, fetched or inspected. No skill name/file/content, installation interface, prompt, model/version, renderer, video-generation model, API/MCP connection, code, asset provenance, camera parameters, editing/render/export settings, execution cost or payment amount is available. Claude is named, not Claude Code. A skill promotion does not establish the [[skill-based-agent-architecture]] implementation or any code-first renderer; neither Remotion/HTML/Playwright/ffmpeg nor a Higgsfield pipeline should be imported from adjacent sources. This is a contested format/offer example, not an executable tutorial or independent validation. ^[raw/articles/thread-Deserclaude-2131088324253344150.md]

## Finn: Vox/Kurzgesagt style-replication promotion (2026-12-10)

[[finnardley]] claims “1 month ago i killed kurzgesagt with 1 prompt” and now replaced Vox's animator team with a free self-built Claude skill (`https://t.co/TlpzlaZog2`); the root describes Vox as **12.7M subs, 4B+ views**. The source contains 202 posts, including 10 by Finn, not a recovered workflow or evidence of channel replacement. His “$0 in ai generations” claim is explicitly qualified: an existing **Claude subscription**, with **nothing extra** paid. Free skill, no incremental generation spend and zero total production cost are different claims. ^[raw/articles/thread-finnardley-2131019245681050075.md]

Finn says he built the skill himself, denies the suggested extra tweaks beyond one prompt plus skill, says it works on **antigravity**, and separately mentions **gemini**. The actual prompt, skill implementation, renderer, demo model/version/effort and voice tool remain unavailable. [[explainer-video-skill-workflows]] preserves complete literal posts and attributed technical questions; a question naming `opus 5.5`, `claude code`, higgsfield or `11labs` does not establish those as the stack, while `opus 6` is a viewer's speculation. Do not merge this mechanism with the separate Deser claim or import adjacent code-first/AI-generation pipelines. ^[raw/articles/thread-finnardley-2131019245681050075.md]

Third-party feedback is mixed: @OftenWrong reports one-shotting from a topic in **10 minutes**, and @max4scale says they tried it; neither provides an inspected result or controlled reproduction. @PiotrUr90378992 alleges a Maryland/Taiwan size error; @animiotics and @Itsyopahadiboy criticize jiggly graphics/shaky motion tracking; @MalpaniSaket praises smooth easing. @PhillipsCarter_ contrasts visual replication with **25M subs**, **8M views per long-form video**, thousands of patrons and audience trust; these are the reply's figures, not verified analytics. Other replies criticize writing, deliberate animation, originality and video quality. This is audience-response evidence, not an independently viewed-media benchmark. ^[raw/articles/thread-finnardley-2131019245681050075.md]

The free-skill website is also described by viewers as a funnel requiring a link to an X post, with several reports of broken links, already-following gates and failed downloads. No linked destination or interface was inspected, so the actual gate, download format, access terms, YouTube monetization eligibility and any channel outcome remain unverified. Complete source-specific access, quality and model/cost distinctions are in [[explainer-video-skill-workflows]]; all other reply authors/bodies remain in immutable raw. ^[raw/articles/thread-finnardley-2131019245681050075.md]

## Parody audience evidence: Smesh Talk (2026-12-26)

[[smesh-talk]] posts “Home Alone 3: Lost in Dagestan” with a link but no production explanation. Substantive replies discuss script/story familiarity, likeness, perceived realism, cultural interpretation, “slop”, alternative endings and desire for a full film. [[ai-parody-audience-reception]] mechanically retains selected complete bodies; they establish only attributed reactions, not inspected-media quality, reliable virality or representative sentiment. ^[raw/articles/thread-SmeshTalk-2136932537268060216.md]

[[ai-parody-production-and-cost-evidence]] separates unanswered app/platform/prompting and @grok requests from production proof, and retains the reader's 1500k-view assertion, $100 GPU-price joke, 100k bitcoin hypothetical, data-center/village rhetoric and SAG/Hollywood framing. Original export counts remain metadata, not measured performance. No video/audio, model/version, prompt, generator, renderer, editing stack, footprint or cost is recovered or inferred; other format sources on this page supply none of those missing details for this parody. ^[raw/articles/thread-SmeshTalk-2136932537268060216.md]

## Related

- [[frederikfeldt]] — documented the three familiarity-based formats and 114M views claim
- [[john-virality]] — expanded this concept into an 11-format AI-video taxonomy
- [[seedance-2-0]] — model route for freeze-to-motion and ambiguity clips
- [[kling]] — model route for surreal physics and cakeify/squish-style effects
- [[higgsfield]] — distribution/production layer referenced for routing models
- [[instagram-ugc-system]] — broader system incorporating these formats
- [[ai-ugc-ad-scaling-system]] — scaling framework
- [[virality-mechanics]] — neurological and algorithmic basis for the formats
- [[0x-fokki]] — added the outlier-score research loop and Claude/CapCut/Make execution stack
