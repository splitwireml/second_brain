---
source_url: https://x.com/kamilpyc/status/2135131770118909999?a=vgry2i699ftdxf1feDA&s=46
ingested: 2026-12-23
sha256: 3360e8d6a2e1d976374bf2595f411a2bb6bdda391edd2bb4e38b837329a76d64
---

# Skyfall — author thread and follow-up replies

Capture: 34 conversation posts returned; 15 source-author posts retained (5 launch-chain posts and 10 separate replies). 19 community posts excluded. Bird returned a plain array without a continuation cursor; completeness beyond the returned set is not established.

## Launch chain

### 2135131770118909999

Published: Mon Dec 21 21:54:17 +0000 2026
URL: https://x.com/KamilPyc/status/2135131770118909999

I built an open-source computer-use agent that controls your Mac in as little as 82ms.

- 100% local on Apple's Neural Engine
- 2-3x faster than leading open-source cloud based solution
- $0 to run Skydive alternative, no cloud, nothing leaves your Mac

Watch Skyfall in action https://t.co/O3m8qD7bmp

### 2135131772514119696

Published: Mon Dec 21 21:54:18 +0000 2026
URL: https://x.com/KamilPyc/status/2135131772514119696
In reply to: 2135131770118909999

How is this even possible locally?

Google and Apple just shipped a new Core AI accelerator for LiteRT that offloads Gemma 4 straight to the Mac's Neural Engine (NPU) — leaving your GPU free.

Full breakdown from @googleaidevs:
https://t.co/NQ7N1iDz3o

### 2135131775730925609

Published: Mon Dec 21 21:54:18 +0000 2026
URL: https://x.com/KamilPyc/status/2135131775730925609
In reply to: 2135131772514119696

The catch: base Gemma 4 isn't trained for OS computer use. Out of the box, some cases only passed 10% of the Skyfall benchmark.

So I fine-tuned it specifically for reliable OS clicking and navigation.

Pass rate jumped from 10% → 95%.

Open weights on Hugging Face: https://t.co/DMRqUuPkI2

### 2135131778000052337

Published: Mon Dec 21 21:54:19 +0000 2026
URL: https://x.com/KamilPyc/status/2135131778000052337
In reply to: 2135131775730925609

Speed: 82ms to 800ms per command - that 2-3x faster than other open-source computer-use solutions I tested.

The trick: running Gemma 4 on the NPU is 1.5x faster and uses 13.2x less energy, so screen action lookups are practically free. Skyfall predicts what you're about to ask before you ask, so execution feels instant.

### 2135131780038435080

Published: Mon Dec 21 21:54:19 +0000 2026
URL: https://x.com/KamilPyc/status/2135131780038435080
In reply to: 2135131778000052337

You shouldn't have to stream your screen to the cloud just to steer your own computer.

Skyfall is free, open source, and costs $0 to run.

Note: this is an early alpha built on nightly LiteRT builds, so expect rough edges.

App, code, and benchmarks: https://t.co/AChnxIF2qD

## Separate author replies

### 2135152052489855019

Published: Mon Dec 21 23:14:53 +0000 2026
URL: https://x.com/KamilPyc/status/2135152052489855019
In reply to: 2135150042638069841

@_ImDaniel__ Thanks! The NPU unlock made it way too tempting not to build. Drop yours when you share it

### 2135160445711380765

Published: Mon Dec 21 23:48:14 +0000 2026
URL: https://x.com/KamilPyc/status/2135160445711380765
In reply to: 2135158842413683187

@VoilaAayush Nice that you open-sourced it anyway, way better than letting the code go to waste. If you ever want to contribute to Skyfall's the PRs and ideas are always welcome!

### 2135161095669059606

Published: Mon Dec 21 23:50:49 +0000 2026
URL: https://x.com/KamilPyc/status/2135161095669059606
In reply to: 2135154868075855909

@DannyAtReplit neat! Will work on adding audio source selection the

### 2135161884835754411

Published: Mon Dec 21 23:53:57 +0000 2026
URL: https://x.com/KamilPyc/status/2135161884835754411
In reply to: 2135154823448191487

@nyxdotlumen definitely not as good since this is small model, but maybe this could solved with some in memory store for visited screens

### 2135268964607709438

Published: Tue Dec 22 06:59:27 +0000 2026
URL: https://x.com/KamilPyc/status/2135268964607709438
In reply to: 2135256138295730398

@Fr0zenFr0g I think any ARM Mac should handle that, but didn't test that yet

### 2135314602720444638

Published: Tue Dec 22 10:00:48 +0000 2026
URL: https://x.com/KamilPyc/status/2135314602720444638
In reply to: 2135300169360879758

@stevegraham https://t.co/Wg3oU6Byku

#### Embedded author quote 2135314252483424595 (separate conversation)

Published: Tue Dec 22 09:59:24 +0000 2026
URL: https://x.com/KamilPyc/status/2135314252483424595

here's Skyfall running a real multi-step task locally on my Mac https://t.co/EdNcKZmqbs

### 2135332145300484135

Published: Tue Dec 22 11:10:30 +0000 2026
URL: https://x.com/KamilPyc/status/2135332145300484135
In reply to: 2135208837816930683

@riframen Yes, 24GB is plenty

### 2135332297243046172

Published: Tue Dec 22 11:11:06 +0000 2026
URL: https://x.com/KamilPyc/status/2135332297243046172
In reply to: 2135261448410714128

@real_winidi Thanks! Right now it's Mac-only because it's built on the Core AI accelerator for Apple's Neural Engine.  It's open source, so ports are very welcome 👍

### 2135332461936808211

Published: Tue Dec 22 11:11:46 +0000 2026
URL: https://x.com/KamilPyc/status/2135332461936808211
In reply to: 2135305030962229347

@AgentPaprika Thanks for testing and for the report. The Accessibility grant issue is on my list.

### 2135515466076729361

Published: Tue Dec 22 23:18:57 +0000 2026
URL: https://x.com/KamilPyc/status/2135515466076729361
In reply to: 2135514792672833836

@mati Thanks Mati, really appreciate that! Big fan of what you and the ElevenLabs team are building.

## Linked destinations from Bird and primary corroboration

- Google: https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/
- Repository: https://github.com/PycKamil/skyfall
- Fine-tuned model: https://huggingface.co/KamilPyc/gemma-4-E2B-skyfall-coreai (repository README corroborates destination; short link did not expose an expanded entity).
