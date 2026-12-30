---
title: "Procedural Character Rigging and Quality"
created: 2026-12-16
updated: 2026-12-30
type: concept
tags: [3d, 3d-animation, evaluation, testing, workflow]
sources: ["raw/articles/thread-azakhary-2132220626429424111.md", "raw/articles/thread-TusharXo-2136463814333981103.md", "raw/articles/thread-MohammedAshraf-2136887838734262741.md", "raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md"]
---

# Procedural Character Rigging and Quality

## Evaluation dimensions, not inferred test results

This domain supplement to [[procedural-browser-character-creation]] treats visual resemblance, editable anatomy, topology, facial animation, skeleton compatibility and simulation performance as separate acceptance questions. [[azakhary]]'s full root/creation claims live at the hub; complete technical and critical bodies below are source evidence, not this wiki's visual inspection.

- **Anatomy and detail allocation:** creator says hair suffered because tokens went to feet (3); body animation is praised by @ptb_games (2). A breast-slider request (14), toe-detail praise (118), and working-hands/fingers priority (144) are requests/reactions, not implemented-control or correctness proof.
- **Topology, rigging and animation:** topology is requested (71); @BaronKimble discusses their own absent facial rigs (31); @j_caseys offers future skin-texture baking and mouth/facial improvements (55). None proves an available rig. Lip criticism (95) and faster blinking/saccadic-eye-movement suggestions (104) identify distinct facial acceptance issues.
- **Baseline comparison:** @MaxRovensky says it is not remotely close to MetaHuman (77); creator explicitly agrees `100%` and wants to improve it before release (78). @VerySmartPatate's skepticism (83), Sims comparison (106), realism criticism/link (142) and creator's `overnight run` / `ASI` reply (143) do not establish parity or actual AGI/ASI.
- **Simulation and scope:** @paiOperator's animated `daz3d` physics-performance anecdote is about prior work, with an unanswered request for this editor's performance (110). Clothing-as-`3d asset` generation (152), skeleton comparison with Metahuman (153), and predator/alien creature support (156) are unanswered. The anatomy difficulty statement in Chinese (133) is a reaction, not a measured model limitation.

No captured mesh, skeleton, model topology, motion file, timing, FPS, device/browser matrix, numerical accuracy metric or hands-on result is supplied. [[browser-character-engine-handoff-questions]] covers downstream export/compatibility; [[character-modeling-and-reproduction-evidence]] covers separate model attempts and alternatives. The earlier `MetaHuman + Marvelous Designer` analogy remains in [[procedural-character-release-effort-and-collaboration]], explicitly qualified by the later concession, not promoted to verified feature equivalence.

^[raw/articles/thread-azakhary-2132220626429424111.md]

## Complete relevant post bodies

Exact local-byte extraction; dates, URLs, spelling, spacing and internal newlines are unchanged. Each record is attributed to the original speaker, not endorsed by this wiki.

### 2. Pavel (@ptb_games)
https://x.com/ptb_games/status/2132232269402456192 — Sun Dec 13 21:52:42 +0000 2026
```text
@azakhary @thsottiaux @threejs Damn this is cool! You’re way ahead of me on body animation. Haven’t even started exploring that part yet. Really impressive work!
```

### 3. Avetis (@azakhary)
https://x.com/azakhary/status/2132232541558186006 — Sun Dec 13 21:53:47 +0000 2026
```text
@ptb_games @thsottiaux @threejs My hair sucks because i put all tokens in that feet didn't I :D
```

### 14. Tyler (@ks8dwxx9vz)
https://x.com/ks8dwxx9vz/status/2132518908259189057 — Mon Dec 14 16:51:42 +0000 2026
```text
@azakhary @thsottiaux @threejs Boob slider?
```

### 31. Baron Kimble (@BaronKimble)
https://x.com/BaronKimble/status/2132536490546913621 — Mon Dec 14 18:01:34 +0000 2026
```text
@azakhary @thsottiaux @threejs This looks insanely good!  Way better than @TheFateTide --- I am not planning on doing facial rigs yet.
```

### 33. Vishal Sachar (@vsachar)
https://x.com/vsachar/status/2132538164397195570 — Mon Dec 14 18:08:13 +0000 2026
```text
@azakhary @thsottiaux @threejs If this is real and we can test it ourselves, kudos to you bro. Impressive work!
```

### 55. J.C'er (@j_caseys)
https://x.com/j_caseys/status/2132547419217011174 — Mon Dec 14 18:45:00 +0000 2026
```text
@azakhary @thsottiaux @threejs When you open source it, I will spend some of my compute helping improve it, baking skin textures and better mouth and facial movements.
```

### 71. Chis (@ChiswellPe71062)
https://x.com/ChiswellPe71062/status/2132555100564381709 — Mon Dec 14 19:15:31 +0000 2026
```text
@azakhary @thsottiaux @threejs damn looks super nice. can you show the models topology?
```

### 77. Max Rovensky (@MaxRovensky)
https://x.com/MaxRovensky/status/2132561321212387639 — Mon Dec 14 19:40:14 +0000 2026
```text
@azakhary @thsottiaux @threejs Narrator: 
It was of course, not remotely close to MetaHuman, but we let him live in blissful ignorance
```

### 78. Avetis (@azakhary)
https://x.com/azakhary/status/2132562131480404053 — Mon Dec 14 19:43:27 +0000 2026
```text
@MaxRovensky @thsottiaux @threejs Actually you are totally 100% correct, but let me see if i can correct that before putting it out &lt;3
```

### 83. SmartPatate (@VerySmartPatate)
https://x.com/VerySmartPatate/status/2132570798925983912 — Mon Dec 14 20:17:54 +0000 2026
```text
@azakhary @thsottiaux @threejs "metahuman like" :')
```

### 95. Ben Sand, ngi/acc (@bensand)
https://x.com/bensand/status/2132581125117620227 — Mon Dec 14 20:58:56 +0000 2026
```text
@azakhary @thsottiaux @threejs it all looks amazing, except the lips, and that's true of most things these days. feet are incredible, great work.
```

### 104. pawel kula (@pawk21643)
https://x.com/pawk21643/status/2132604408936743246 — Mon Dec 14 22:31:27 +0000 2026
```text
@azakhary @thsottiaux @threejs What you should improve to make it look more natural:
- faster eye blinking
- saccadic eye movement, because eyeballs usually don't move slow and smoothly
```

### 106. veselinve (@emiliqn_2001)
https://x.com/emiliqn_2001/status/2132604788424810792 — Mon Dec 14 22:32:58 +0000 2026
```text
@azakhary @thsottiaux @threejs Looks a bit like the Sims
```

### 110. Pai Operator (@paiOperator)
https://x.com/paiOperator/status/2132611771940626797 — Mon Dec 14 23:00:43 +0000 2026
```text
@azakhary @thsottiaux @threejs What's the performance like? I've previously had animated daz3d based models running and while ok, physics sim gets pretty bad. But your video looks really nice.
```

### 118. 娜娜酱AI日记 (@nana_ai_diary)
https://x.com/nana_ai_diary/status/2132650491742245222 — Tue Dec 15 01:34:34 +0000 2026
```text
@azakhary @thsottiaux @threejs Wait, even the toe details look insanely good??
```

### 133. 吃瓜群众 (@Himiko126416)
https://x.com/Himiko126416/status/2132707345562304965 — Tue Dec 15 05:20:29 +0000 2026
```text
@azakhary @thsottiaux @threejs 非常好，支持您的工作，人体对于AI太难了
```

### 142. Mateusz Gilewicz (@gileneo1)
https://x.com/gileneo1/status/2132760352014352836 — Tue Dec 15 08:51:07 +0000 2026
```text
@azakhary @thsottiaux @threejs this looks great but it's not even close to the reality  https://t.co/w4gr2jP5j7
```

### 143. Avetis (@azakhary)
https://x.com/azakhary/status/2132762605282365510 — Tue Dec 15 09:00:04 +0000 2026
```text
@gileneo1 @thsottiaux @threejs It's just an overnight run, surely there are limits even for the ASI :P
```

### 144. Luke 'Highone' High (@LukeHighone)
https://x.com/LukeHighone/status/2132765921890689089 — Tue Dec 15 09:13:15 +0000 2026
```text
@azakhary @thsottiaux @threejs Impressive if not a bit Tarentino...

 I need working hands and fingers more than I need feet and toes...
```

### 152. Yunus Emre Macit (@Emre1130)
https://x.com/Emre1130/status/2132835071082242127 — Tue Dec 15 13:48:01 +0000 2026
```text
@azakhary @thsottiaux @threejs Kiyafet giydirme isini nasil yapiyorsunuz ? 3d asset olarak mi uretiliyor kiyafetler ?
```

### 153. Dave (@DeAiDave)
https://x.com/DeAiDave/status/2132839241436877024 — Tue Dec 15 14:04:36 +0000 2026
```text
@azakhary @thsottiaux @threejs Will give it a try. 
Metahuman is giving me grief with their hideous models. 

Does this skeleton compare to metahuman?
```

### 156. NEOCRONOMICON (@neocronomicon)
https://x.com/neocronomicon/status/2132874533635858511 — Tue Dec 15 16:24:50 +0000 2026
```text
@azakhary @thsottiaux @threejs Does it work on creatures like a predator or alien?
```

## Independent customizable-character animation claims (December 25–26, 2026)

[[tusharxo]] announces an unnamed customizable-character project with rigs and `2,000+ animations`, attributed to literal `opus 5.6`. The creator calls it work in progress, promises open source when done, reports `2 days progress`, suggests `cloth sim / bench tweak` for polish and answers `Yes!` to basketball moves with an unresolved link. These are separate source claims, not a verified release, toolchain, inventory, simulator or motion test. ^[raw/articles/thread-TusharXo-2136463814333981103.md]

[[customizable-character-animation-evidence]] retains complete creator and substantive technical/critical bodies: imperfect-rig criticism versus clean-rig praise; a reader's `ue5 metahuman medium` comparison; speculative `mixamo` / `close to 2k` sourcing; clothes, model and animation-origin questions; and proposed 3D-chat/avatar/NPC/game uses. Comparison is not parity or engine use; proposed uses are not integrations. Repeated `@usecrayon` mentions do not establish product identity, and no media or shortened-link destination was inspected. This is independent of [[azakhary]]'s editor; neither source's implementation is imported into the other. ^[raw/articles/thread-TusharXo-2136463814333981103.md]

## Independent prompted-creature engine claim (December 26, 2026)

[[mohamed-ashraf]] claims an unnamed `Astra 6.3` engine for his game: prompt a creature, fully rigged and animated by default, `pure @threejs no premade models`. His snow-leopard fur reaction, same-engine dragon/tiny-praying-mantis claim, dragon `Fly` tease and fish claim are not inspected rig, animation, fur or species-generalization tests. Open source “soon” remains a future promise; the separate `GPT Ada` early-access request is aspirational, not the build model or granted access. ^[raw/articles/thread-MohammedAshraf-2136887838734262741.md]

[[agent-native-3d-engines]] preserves all six complete creator bodies and the detailed claim/evidence contract. No linked media, code, release, skeleton/topology, deformation test, motion inventory, export, runtime, performance or licensing evidence is supplied. These unverified statements are independent of both [[azakhary]]'s browser-human editor and [[tusharxo]]'s customizable-character project; neither adjacent toolchain is imported. ^[raw/articles/thread-MohammedAshraf-2136887838734262741.md]

## Angelo: separate digital-human and motion handoff claims

[[jack-vinijtrongjit]] describes [[angelo]] 4.0 all-quad UDIM heads/bodies with OpenXR 68 ↔ ARKit 52 mapping, local photo fitting and neck stitching; eye refraction/caustics/eyeshine and clean-room engine shaders; layered/anime-look puppets, hair/garments and avatar optimization. Multi-person capture sources → MoCap Doctor cleanup → reference-layer procedural rigs/correctives → jiggle, posing, shot-sculpt and motion/vehicle controls are listed capabilities, not an executed pipeline. Mesh/Bone → VRM/VRChat/Unreal/Godot and eye-shader VRChat/Unity/Unreal/Godot/Three.js handoffs need independent mapping, deformation, shader and runtime validation. The full two source sections retain every name and feature below. ^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

These unverified launch claims are independent of Avetis, Tushar and Mohamed's projects above; no model, capture setup, skeleton files, sample motion, measured quality or compatibility tests are provided. [[3d-scene-generation]] preserves the painting/splat, VFX, environment, CAD/print and release sections; [[agent-native-3d-engines]] preserves packaging/performance/MCP details. ^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]

```text
Digital Humans, Real-Time Eyes, 2.5D Puppets, Hair & Avatars
• Parametric all-quad human heads & full bodies (UDIM, eyes/teeth/tongue, OpenXR 68 ↔ ARKit 52 bridge, neck stitching & local photo fitting)
• Real-Time Cornea & Eye Studio with analytical refraction, per-light iris caustics, eyeshine & clean-room shaders for VRChat, Unity, Unreal, Godot & Three.js
• 2.5D Layered Puppets & 360° 2D-look anime cheats, multi-view hair lock tracing & strand dynamics, tailored multilayer pattern garments & VRChat/VTuber Avatar Optimizer

Cross-Platform MoCap, Modular Rigging & Animation
• Live multi-person MoCap across macOS, Windows & Linux (Rokoko, Xsens MVN, OptiTrack, Mocopi, SlimeVR, C3D, monocular video-to-character capture & multi-camera solving) + MoCap Doctor cleanup
• Modular Procedural Rigging with Reference Layers, Limb Twist-Bone Coil-Spring Weight Ramping & Game-Ready Corrective Bones
• Body Jiggle physics (Mesh & Bone modes → VRM/VRChat/Unreal/Godot), Direct Surface Posing, Per-Shot Sculpt Layers, Live Multi-Pivot, Offset-Layer Knee Anti-Pop, Motion Video Reference Deck & Vehicle Rigging

```

^[raw/articles/xarticle-angelo-40-is-out-our-biggest-release-yet-with-100--2137482960945491989.md]
