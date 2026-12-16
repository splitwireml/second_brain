---
title: "Browser Character Engine Handoff Questions"
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: [3d, workflow, web-development, integration, evaluation]
sources: [raw/articles/thread-azakhary-2132220626429424111.md]
---

# Browser Character Engine Handoff Questions

## Interface contract is distinct from a browser demo

A browser editor's UI, output mesh, rig/skeleton, simulation, persistence and downstream-engine export need separate contracts. In [[azakhary]]'s thread the following are questions, proposed uses or adjacent offers, not confirmed interfaces. [[procedural-browser-character-creation]] holds the supported creator claims; no inference fills the missing export layer.

| Requested interface / use | Preserved source boundary |
|---|---|
| Browser operation (37) | The root says browser, but the reply asks whether it is fully browser-based. No backend/privacy/local-only conclusion follows. |
| Unreal/UE5 (11, 81) | A reader thought Unreal engine was necessary; another asks `UE5` compatibility. No export plug-in, file format or version compatibility is supplied. |
| Blender / Unreal / mobile / commercial use (82) | Properly rigged export, mobile optimization and commercial-use rights are all unanswered; a browser preview does not satisfy them. |
| Godot / Unity / Unreal (135, 137) | Free/open-source terms and game-engine portability are requested, not shipped. No GLTF/GLB/FBX or other export format is named in the source. |
| Persistence (75) | `persistence mode` is requested; no serialization, save file or durable storage is described. |
| Simulation / VR (76, 96, 115) | Medical training platform interest, an `EsaSim` suggestion and a `VR headset` reaction do not establish a simulator integration, medical validation or VR support. |
| Other editor/server work (117, 139) | Paid browser map-editor request and offer to publish a game-server setup are adjacent replies, not components of this build. |

[[procedural-character-rigging-and-quality]] covers topology, facial motion, clothing, skeleton, creature and physics questions; [[procedural-character-release-effort-and-collaboration]] covers source availability, licence uncertainty and collaboration. None of the mentioned engines/tools is installed or linked to a new stub solely for a passing question. No source repository, executable artifact, export files, handoff commands, API schema, browser matrix, licence or commercial permission was available locally.

^[raw/articles/thread-azakhary-2132220626429424111.md]

## Complete relevant post bodies

Exact local-byte extraction; dates, URLs, spelling, spacing and internal newlines are unchanged. Each record is attributed to the original speaker, not endorsed by this wiki.

### 11. Elijah Bowie (@elijahbowie)
https://x.com/elijahbowie/status/2132513425066766363 — Mon Dec 14 16:29:55 +0000 2026
```text
@azakhary @thsottiaux @threejs Woah! Would love to see the repo

I’m working on a meta human now but thought unreal engine was needed
```

### 37. Imtannn_ (@Imtannn_)
https://x.com/Imtannn_/status/2132539987346227541 — Mon Dec 14 18:15:28 +0000 2026
```text
@azakhary @thsottiaux @threejs That’s sick! Fully on browser?
```

### 75. David Partridge (@finalbossisyou)
https://x.com/finalbossisyou/status/2132559504231567522 — Mon Dec 14 19:33:01 +0000 2026
```text
@azakhary @thsottiaux @threejs Give us persistence mode NOW!! Great work dude!!
```

### 76. MedicalSIM (@MedicalSIM1)
https://x.com/MedicalSIM1/status/2132559846302179599 — Mon Dec 14 19:34:23 +0000 2026
```text
@azakhary @thsottiaux @threejs this looks fantastic; i would love to know more

i am working on a digital medical simulation training platform; and this would be absolutely be a fantastic addition
```

### 81. Jack A. Hood (@realJackAHood)
https://x.com/realJackAHood/status/2132568010938261594 — Mon Dec 14 20:06:49 +0000 2026
```text
@azakhary @thsottiaux @threejs This work with UE5?
```

### 82. Ken Swift (@kenswift)
https://x.com/kenswift/status/2132569944101617923 — Mon Dec 14 20:14:30 +0000 2026
```text
@azakhary @thsottiaux @threejs Hey brother, will  it export properly rigged characters into Blender and Unreal,and will the models be optimized for mobile? Commercial use?
```

### 96. Gianluca De Novi, Ph.D. (@gianlucadenovi)
https://x.com/gianlucadenovi/status/2132589888931561477 — Mon Dec 14 21:33:45 +0000 2026
```text
@azakhary @thsottiaux @threejs Why don’t you implement a version in EsaSim?
```

### 115. Lucas Cooper-Bey (@Lucface)
https://x.com/Lucface/status/2132637891411247132 — Tue Dec 15 00:44:30 +0000 2026
```text
@azakhary @thsottiaux @threejs Omg I can’t even. You know where this is going. No, not there. Everywhere. Starts on the outside but picture the movie innespace. YES. well done mate omGOSH. I have a VR headset. Omg this is so freaking COOL!!!
```

### 117. Ray Youssef (@raythewarchief)
https://x.com/raythewarchief/status/2132649165960450314 — Tue Dec 15 01:29:18 +0000 2026
```text
@azakhary @thsottiaux @threejs Anyone want to vibe code a map editor for me in a browser ?

Pays well. 💪🏽
```

### 135. Red Spartan (@RedSpartan64)
https://x.com/RedSpartan64/status/2132720551823294815 — Tue Dec 15 06:12:58 +0000 2026
```text
@azakhary @thsottiaux @threejs will this be free/open-source? and can you port these characters into godot or other game engines?
```

### 137. jeff (@VulcanMoron)
https://x.com/VulcanMoron/status/2132729603181662319 — Tue Dec 15 06:48:56 +0000 2026
```text
@azakhary @thsottiaux @threejs I’m new at gits and repos and all that stuff, but I’m learning. Is there going to be a way to make a model in this and use it in unity or unreal?
```

### 139. Eric Henderson (@ZippyNetworks)
https://x.com/ZippyNetworks/status/2132731882211062151 — Tue Dec 15 06:57:59 +0000 2026
```text
@azakhary @thsottiaux @threejs Post it and I'll finally open my game server set-up too. It's ready. This looks amazing man.
```

