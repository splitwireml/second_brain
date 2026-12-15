---
title: Realtime-1-Mini
created: 2026-12-15
updated: 2026-12-15
type: entity
tags: [model, audio, speech, local-llm, inference]
sources: [raw/articles/thread-MiaAI_lab-2132521664357240889.md]
---

# Realtime-1-Mini

**Realtime-1-Mini** is an audio model attributed to **Fish Audio (@FishAudio)** in [[miaai-lab]]'s December 14, 2026 announcement excerpt. The source calls it **open-weights** and **35B-A3B**; those literal descriptors are retained without inferring parameter semantics, routing, or architecture.

## Source-described capabilities

- **Simultaneous listening and thinking:** claimed to answer right away, even mid-conversation; no measured latency is supplied.
- **Conversational cues:** claimed to understand tone and hesitation.
- **Interruption and turn-taking:** claimed to handle interruptions naturally, talk like a real person, and wait for the user to finish a sentence.
- **Local availability and privacy:** claimed to be downloadable and runnable for **FREE**, with everything **PRIVATE** and no third party storing data. Neither license permissions nor actual data handling are established by the excerpt.
- **Hardware co-location:** claimed to run on **DGX Spark** alongside **Qwen4-35B**. Preserve **Qwen4-35B** exactly as written; the excerpt does not verify a model identity, concurrent memory fit, throughput, runtime, or working configuration.

These are announcement claims, not an independent capability evaluation. The reusable theme is conversational responsiveness in [[speech]]; the hardware assertion belongs to [[local-llm-size-tradeoffs]], not a verified deployment recipe.

## Evidence boundary

The local export has an **export_error** because thread expansion timed out after **120 seconds**. It contains the substantive announcement excerpt, not a recovered full thread; replies and any additional evidence are unavailable. No external retrieval, download, inference, or compatibility test was performed.

The excerpt supplies no architecture, license, repository, download location, commands, configuration, benchmark, measured latency, quantization, memory requirement, or serving interface. Open-weights does not establish a particular license; the free/private claims do not verify cost or privacy in a real deployment.

## Related

- [[miaai-lab]] — author of the preserved excerpt, not an established Fish Audio affiliation.
- [[speech]] — interaction cues, interruption handling, and turn-taking.
- [[local-llm-size-tradeoffs]] — hardware fit requires deployment-specific evidence.
