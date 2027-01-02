---
title: "Pose-Corrected Motion Generation"
created: 2026-12-23
updated: 2027-01-02
type: concept
tags: [workflow, generation, image-generation, prompt-engineering, video, evaluation]
sources: [raw/articles/thread-Goguma_93-2134756083113844916.md, raw/articles/thread-dycwjb5992363-2134961447348408569.md, raw/articles/thread-menrva33-2137319759200895113.md, raw/articles/thread-dycwjb5992363-2138961160070390031.md]
---

# Pose-Corrected Motion Generation

## Bounded execution contract

A source-described way to construct and repair motion: pre-divide movement into small parts, assemble a rough previz, generate corrected poses as images, use those images as references to regenerate motion, then fix specific timeline moments through natural language. [[goguma-93]] says the initial motion needs no reference video; this does **not** mean the later image-reference stage is reference-free. The creator calls this a pipeline under development with **Astra**, not a released or reproduced implementation. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

| Stage | Source-described handoff |
|---|---|
| 1 | Classify and pre-divide movements: left foot one step forward, right foot one step forward, right arm forward, right arm backward. |
| 2 | Tell アストラ to build a particular motion from those parts. |
| 3 | Obtain an awkward previz animation. |
| 4 | Ask アストラ to generate images of correctly revised poses based on that previz. |
| 5 | Use those images as references and have it create the motion again. |
| 6 | Inspect the timeline, identify problematic moments to アストラ and request corrections. |
| 7 | Use the finished animation for the intended purpose. |

All seven stages above are the creator’s description, not executed steps. The preview examples retain the exact natural-language instructions 「ここを直して」 and 「脚をもっと伸ばして、もっと速く」; GoGuMa describes a slow run with knees not fully extended in the second video and a corrected result in the third. No video is present locally to verify that comparison. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

## Cost, limitations and unknown interfaces

The literal claim is **「実際にコスト（クレジット）がかかるのはAstra 6.3だけです。」**: only Astra 6.3 actually incurs cost (credits). No credit rate, amount, subscription, denominator, usage log, image-generation charge breakdown or bill is supplied. Preserve **Astra**, **アストラ** and **Astra 6.3** as source names; do not map them to an engine, vendor, model API, Astra 3D Studio, GPT version or other creator’s stack. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

The creator says the method substantially but not completely reduces the burden of preparing a reference video and editing only part of a video. Complex movements remain difficult; simple actions can reportedly improve substantially. These are attributed limits and quality claims, not measured benchmarks. The export contains a substantive surviving post despite thread expansion timing out after **120 seconds**; replies, continuation, referenced videos and actual artifacts are absent. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

No motion-engine identity, renderer, skeletal/rig representation, interpolation algorithm, automation code, full generation prompt, command, configuration, file path/format or import/export interface is provided. [[image-guided-3d-iteration]] and [[procedural-3d-render-inspect-loop]] are related iteration patterns only, not proof that this pipeline uses their tools or handoffs. No media was fetched, source command executed or missing continuation inferred. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

## Complete original substantive body — mechanically preserved

The following block is the entire surviving Japanese post, copied from the frozen local bytes without normalization. Its numbered items are pipeline stages within one post, not recovered thread posts. The immutable raw also retains the full export metadata and timeout note. ^[raw/articles/thread-Goguma_93-2134756083113844916.md]

```text
このモーションはリファレンス動画なしで、Astraと私が開発中の新パイプラインを使って作成しました。

プレビューを見ながら「ここを直して」と自然言語で指示するだけで簡単に修正でき、2番目の動画を見るとゆっくり走っていて膝も完全に伸びきっていませんが、「脚をもっと伸ばして、もっと速く」と伝えることで、3番目の動画のようにすぐに直すことができました。

仕組みはシンプルです。

1. 動きを細かく分類し、あらかじめパーツ分けしておく（左足を前に一歩、右足を前に一歩、右腕を前に、右腕を後ろになど）

2. 分けたパーツを使って、特定のモーションを作るようアストラに指示する

3. ぎこちないプレビズアニメーションが完成する

4. 作成されたプレビズをもとに、正しく修正したポーズを画像で生成するようアストラに指示する

5. その画像をリファレンスにして、もう一度モーションを作らせる

6. 出来上がったものをタイムラインで確認しながら、どの時点に問題があるかをアストラに伝えて修正してもらう

7. 完成したアニメーションを自分の目的に合わせて活用する

実際にコスト（クレジット）がかかるのはAstra 6.3だけです。

「リファレンス動画を用意するのが面倒」「動画の一部だけを修正するのが大変」といった悩みを、完全ではないものの大きく軽減できます。複雑な動きはまだ難しいですが、シンプルな動作ならかなりクオリティを改善できます！
```

## TY: separate procedural-animation announcement, not this pipeline

[[dycwjb5992363]] (TY, @dycwjb5992363) posted a short announcement on **December 21, 2026** claiming **“Mocap-quality” procedural animation generated in 0.56s**, direction by **a small AI model**, and **future open-sourcing**. This is related character-motion evidence, not an additional stage, implementation or corroboration of GoGuMa’s pose-corrected pipeline. TY does not name the model, project or motion system. ^[raw/articles/thread-dycwjb5992363-2134961447348408569.md]

The **0.56s** is a creator-reported generation time, not a verified benchmark: no hardware, animation duration, timing scope, repetitions, baseline or logs are supplied. “Mocap-quality” supplies no motion-capture comparison or quality metric; “small” supplies no model name or parameter count. “Open-sourcing it soon” is a future intention, not evidence of a released repository, license or available code. No prompt, algorithm, rig/skeleton, renderer/engine, format, command, interface or procedural-versus-model handoff is described. The linked media/destination was not retrieved, so neither motion quality nor implementation is inspected. Do not import Astra, GoGuMa’s image-reference/timeline stages, or adjacent named tools into this unnamed system. ^[raw/articles/thread-dycwjb5992363-2134961447348408569.md]

### Complete TY source body — mechanically preserved

The entire substantive body below is copied from the frozen local source bytes without normalization. Export metadata records `character_count: 156`, `retweet_count: 12`, and `like_count: 335`; these are archival metadata, not performance or quality measurements. The immutable raw also retains the complete original export frontmatter. ^[raw/articles/thread-dycwjb5992363-2134961447348408569.md]

```text
Mocap-quality procedural animation generated in just 0.56s.
Even a small AI model can direct the character.
Open-sourcing it soon. 🚀 https://t.co/sfkeoRuwz6
```

## Separate anatomical motion-capture evidence

[[menrva33]] claims an unnamed anatomy project has real-time MoCap for individual animations, skin/skeleton/joint angles, MCP and Agent Skill surfaces, and educational use. [[anatomical-motion-capture-evidence]] retains the complete surviving post, its 1211-bookmark and credit/accuracy claims, future female-anatomy scope, open-source assertion and sport-scientist invitation with explicit evidence gates. These are unverified claims, not another stage or implementation of GoGuMa's image-reference pipeline or TY's procedural-animation system; no shared model, capture method, interface or accuracy measurement is supplied. Thread expansion timed out after 120 seconds. ^[raw/articles/thread-menrva33-2137319759200895113.md]

## Ajian Motion 6.5: separate named generator and integration evidence

In the **January 1, 2027** source, [[dycwjb5992363]] explicitly names [[ajian-motion]], describes skeletal-motion generation directed through **Codex**, and announces **6.5**, **200 example clips** and an **MIT License** claim for engine and examples. The preview may use a different character; TY says the demo model is unchanged but quality improved. AI's role is top-level motion design; the creator's Claude/any-AI assertion is not a verified adapter. This named source neither establishes identity with TY's earlier unnamed 0.56s demo nor adds a stage to GoGuMa's pose-correction or Marco's MoCap pipeline. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

Treat motion generation, preview appearance, retargeting, engine import and transition correctness as separate acceptance contracts. TY says custom-rig retargeting is simple and someone tested it; asked about root-motion chaining, foot sliding and hip snaps, TY cites local tests and a combiner but is unsure it was pushed. The Unity per-frame bone-reset anecdote reports another person's dragon sinking despite **1168 green tests**, not an Ajian Motion reproduction. A **godot** leg/ankle complaint and planned trial do not prove Godot support. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

The product is a generator, not merely an animation bundle: TY says 200 examples took **30 minutes**, suggests **500/1000/10000** are possible, mentions object pickup beyond locomotion, and says calibration effort limited example count. These are attributed claims, not benchmarks or export guarantees. **HY-montion** is an unanswered comparison whose creator says they are unfamiliar; **@bot/@grok** requests supply no assistant result or 2D support. The missing-head joke is unfinished character art, not a headless API. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

[[motion-generator-design-and-release-evidence]] mechanically preserves complete substantive creator wording, and [[motion-transition-retargeting-and-adoption-evidence]] preserves the technical, critical, numeric, platform, assistant-request and adoption evidence. No repository, installation, configuration, command, file format, skeleton mapping, license text, media or external destination was fetched or inferred. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

## Related

- [[goguma-93]] — central source author.
- [[image-guided-3d-iteration]] — separate image-guided production evidence.
- [[procedural-3d-render-inspect-loop]] — separate render/review workflow context.

- [[dycwjb5992363]] — separate, unverified procedural-animation announcement; no pipeline identity is implied.
