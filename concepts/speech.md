---
title: Speech
created: 2026-05-31
updated: 2026-12-15
type: concept
tags: [asr, audio, speech, transcription, tts]
sources: [raw/articles/thread-MiaAI_lab-2132521664357240889.md]
---

# Speech

Speech technology — both text-to-speech ([[tts]], [[vibevoice]]) and speech-to-text ([[speech-to-text]], [[whisper]]). Key modality for voice AI, accessibility, and AI agent interfaces.

## Conversational interaction: source-described extension

A speech interface also has interaction behavior: whether it keeps listening while processing, notices tone and hesitation, responds to interruptions, and waits for a speaker to finish. These are separate claims from generating speech or recognizing words. [[miaai-lab]]'s December 14, 2026 excerpt presents [[realtime-1-mini]] from **Fish Audio (@FishAudio)** as an **open-weights 35B-A3B** model that listens and thinks simultaneously, answers immediately even mid-conversation, understands tone and hesitation, handles interruptions naturally, talks like a real person, and waits for sentence completion. This is source-described behavior, not a verified latency or conversation-quality result. ^[raw/articles/thread-MiaAI_lab-2132521664357240889.md]

The same excerpt claims the model is downloadable, runnable for **FREE**, and **PRIVATE** with no third party storing data, and can run on **DGX Spark** alongside **Qwen4-35B**. Those literal names and availability/privacy/co-location claims are not verified compatibility or licensing evidence. The excerpt specifies no architecture, license, repository, commands, configuration, serving interface, memory budget, or measured latency. It must not be treated as proof of a split or integrated speech pipeline, nor as evidence that an existing voice stack supports this model. ^[raw/articles/thread-MiaAI_lab-2132521664357240889.md]

**Evidence boundary:** the local export records an **export_error** after thread expansion timed out at **120 seconds**. The substantive excerpt survives, but the full thread and replies are unavailable; no external retrieval or model testing was performed. Useful evaluation questions are whether interruption recovery works reliably, hesitation is distinguished from a completed turn, and both models fit concurrently on the named hardware. These questions are synthesis, not reported test results. ^[raw/articles/thread-MiaAI_lab-2132521664357240889.md]

## Related Concepts

- [[tts]] — text-to-speech.
- [[speech-to-text]] — speech recognition.
- [[vibevoice]] — existing TTS model coverage; no architecture transfer is implied.
- [[whisper]] — speech recognition model.
- [[realtime-1-mini]] — source-described conversational-audio announcement.
- [[miaai-lab]] — author provenance for the surviving excerpt.
- [[dograh-self-hosted-voice-pipeline-stack]] — distinct split-pipeline deployment discussion, not verified model integration.
- [[local-llm-size-tradeoffs]] — hardware-fit evidence versus co-location claims.
- audio — audio generation.
