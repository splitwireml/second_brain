---
title: "Ajian Motion"
created: 2027-01-02
updated: 2027-01-02
type: entity
tags: [product, tools, 3d-animation, generation, open-source, mit-license, codex]
sources: [raw/articles/thread-dycwjb5992363-2138961160070390031.md]
---

# Ajian Motion

## Identity and January 1, 2027 announcement

**Ajian Motion** is the motion engine/generator explicitly named by [[dycwjb5992363]] (TY, @dycwjb5992363) in this frozen local thread. TY presents **6.5** as an update existing users should install for better results and offers **200 character animations** for games or animated projects. TY says both the engine and example animations are released under the **MIT License**. These are creator claims: no repository, license text, download, installation or release artifact was inspected. The two root shortened links remain unresolved; the source does not expose their destinations. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

This is a named product in this source, not proof that the earlier December 21, 2026 unnamed **0.56s** animation announcement was the same implementation. [[pose-corrected-motion-generation]] retains that earlier announcement, GoGuMa's separate Astra/pose-correction pipeline and Marco's separate anatomical MoCap claims without transferring stages, licenses, timing or capabilities between them. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

## Source-described workflow and handoffs

1. **Describe a wanted movement to Codex**; TY says **Ajian Motion generates skeletal motion data**. No full prompt, executable command, configuration, code, API, MCP/Skill interface, model version or file path/format is provided. A reply asking about Claude receives an any-AI claim: AI does the **top-level motion design**, stronger AI means a stronger result in TY's account; a later Claude question receives “Yes.” This is not evidence of a tested Claude adapter, Codex version, Astra integration or model-vendor mapping. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
2. **Preview the generated motion**. TY warns the preview can show a different character performing the same motion as the video. In the Chinese 6.5 clarification the demo model has not changed, while motion-generation quality has allegedly improved. A reader likes the **pelvis speed readout**, but local text does not independently expose or verify that interface. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
3. **Use examples or generate new actions**. The **200 included clips are examples**, not the main product or a complete action inventory. TY says the limit reflects not wanting to generate/calibrate each one, not generator capacity. A separate example shortlink is supplied but not recovered. Picking up objects is specifically mentioned in addition to locomotion. The dodge-inventory and more complex **unarmed attack combo**/usage-demo requests receive no concrete enumerated examples or tutorial in the captured source. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
4. **Retarget and integrate**. In response to custom-skeleton/rig retargeting questions TY says retargeting is possible/simple and that someone already tested it. No test report, skeleton definition, bone mapping, constraints, export format or engine-adapter steps accompany that claim. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
5. **Chain clips and inspect transitions**. Asked whether 6.5 keeps root motion clean enough to chain 200 clips without foot sliding, hip snaps or manual cleanup, TY reports good **local tests** and a **combiner**, but explicitly says it **should have been pushed** to the open-source project and **is not sure**. TY says the linked video was generated this way. Neither shipped availability, clean-root-motion guarantees nor video quality is independently verified. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

## Numbers, licensing and release scope

TY claims the **200 free character animations took 30 minutes to generate**, and says users could generate **500, 1000 or 10000**; these are source claims/hypothetical scale examples, not timed replication or verified capacity. Do not combine them with the unrelated earlier 0.56s claim to infer per-clip throughput, quality, hardware or compute cost. The source gives no environment, repetitions, calibration timing, pricing or complete resource accounting. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

TY describes a long-running project, continuing internal tests and improvements, and says it was **already open source** before this version update rather than newly open-sourced for the first time. The quoted MIT License assertion covers the engine and examples; a reader's game-launch usage question has no direct answer here, and no independent legal/license or third-party-asset review occurred. Audience references to 200 free moves and 20-per-video showcases are reactions/suggestions, not measured corpus or distribution results. The export metadata records `character_count: 6581`, `retweet_count: 133`, `like_count: 1957`; these are archival export values, not quality or adoption validation. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

## Integration and quality evidence limits

- **Unity**: Szymon Rożek advises clips must reset a bone every frame when code bends it on top of a clip. In their own anecdote tiny knee bends accumulated until a dragon sank into a meadow while **1168 tests stayed green**. TY acknowledges the warning; no fix, reproduction or claim this happened in Ajian Motion is supplied. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **godot / Godot**: a user plans to try the generator because legs and ankles are difficult in their game. TY's polite response does not establish support or an actual import. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **Engine export and custom rigs**: planned checks, clean-retarget questions and creator assurances remain distinct from independent verification. A proposed page to click an animation, preview it and download one file gets an acknowledgment, not a confirmed shipped web interface. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **HY-montion**: a user asks whether this other text-to-motion system performs better. Preserve that exact source spelling; TY says they have **not learned about it** and will study it. No product identity, superiority finding or comparison is established. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **Authenticity and realism**: one reader alleges praise comes from AI bots/scam marketing; TY disputes that framing and cites work, internal testing and prior open source. Another worries most kits are mechanical; a later reader says “My Astra really likes it” and intends workflow use within restrictions. None of these proves fraud, realism, a reproduced integration or actual adoption outcome. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **“Headless motion simulator”** is a joke about the missing character head. TY explains the model is their game's male protagonist and its head is unfinished; this supplies no headless execution architecture. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- **@bot / @grok** bodies ask to save/look, whether 3D motions can guide 2D animation, and whether the 200 examples were really AI-made. No bot response or executed action is captured; do not convert these named surfaces into integrations or a 2D-support claim. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]

## Complete evidence and related pages

- [[motion-generator-design-and-release-evidence]] — complete substantive creator bodies, including Chinese qualifications, tentative combiner release, top-level AI role, retargeting, calibration and numeric claims. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- [[motion-transition-retargeting-and-adoption-evidence]] — complete technical, critical, numeric, engine/usage and assistant-request bodies with attribution. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- [[dycwjb5992363]] — author context and earlier unnamed announcement. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
- [[pose-corrected-motion-generation]] — mature multi-source motion hub, not a common implementation. ^[raw/articles/thread-dycwjb5992363-2138961160070390031.md]
