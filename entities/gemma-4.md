---
title: Gemma 4
created: 2026-05-06
updated: 2026-12-23
type: entity
tags: [llm, model, inference, google, moe, oss-ai]
sources: [raw/articles/google-multi-token-prediction-gemma-4.md, raw/articles/thread-Prince_Canuma-2062224761841672509.md, raw/articles/skyfall-model-card-2026-12-23.md, raw/articles/google-litert-desktop-accelerators-2026-12-23.md]
---

# Gemma 4

Google's open-weight model family (Apache 2.0). Over 60 million downloads in the first few weeks after launch. Delivers "unprecedented intelligence-per-parameter" across workstation, mobile, and cloud.

## Model Sizes

| Model | Architecture | Target Hardware |
|-------|-------------|-----------------|
| 31B | Dense | Workstations, consumer GPUs |
| 26B | MoE (mixture-of-experts) | Personal computers, consumer GPUs |
| E2B | Dense | Edge devices |
| E4B | Dense | Edge devices |
| 12B | Dense multimodal | Apple Silicon / local multimodal workflows |

## Multi-Token Prediction (MTP) Drafters

Gemma 4 ships with MTP drafters — lightweight speculative decoding companions that pair with each model size. Up to **3× speedup** with no quality degradation.

Key technical details:
- Draft models share the target model's KV cache — no recalculation of context
- For E2B/E4B edge models: efficient clustering technique in the embedder to accelerate logit calculation
- On 26B MoE + Apple Silicon: ~2.2× speedup at batch sizes 4–8 (vs batch size 1 which has routing challenges)
- On Nvidia A100: similar gains with larger batch sizes

## Apple Silicon update

A June 2026 MLX-focused thread added a practical deployment angle for **Gemma 4 12B** on Apple Silicon: 256K context, built-in reasoning mode, dynamic-resolution vision, OCR/UI/chart understanding, native audio features, function calling for agents, and interleaved text-image-audio support. The framing is important because it treats Gemma 4 less as a benchmark artifact and more as a locally runnable multimodal agent model.

## Deployment

Apache 2.0 license. Available on:
- [[huggingface]] (model weights)
- [[vllm]] (recommended for high-throughput serving)
- [[sglang]] (recommended for complex inference graphs)
- MLX (Apple Silicon)
- Ollama
- Google AI Edge Gallery (Android/iOS)

## Relationships

- Part of the [[google]] AI model ecosystem (alongside SigLIP, Stitch, etc.)
- MTP drafters are a form of [[speculative-decoding]] — lightweight drafter + target model verification
- The 26B MoE variant relates to the broader [[mixture-of-experts]] architecture pattern
- Complementary to [[block-diffusion-speculative-decoding]] (DFlash) — both are speculative decoding techniques but DFlash drafts entire blocks in parallel while MTP drafts autoregressively
- [[turboquant-kv-cache-compression]] is a complementary optimization (KV cache compression vs MTP draft acceleration)
- Inference optimization stack: [[llm-server-throughput-optimization]], [[inference-kernel-optimization]]
- Apple Silicon distribution context surfaced by [[prince-canuma]]

## See Also

- [[gemma-4-mtp-drafters]] (concept page)
- [[speculative-decoding]] (concept page)
- [[block-diffusion-speculative-decoding]] — alternative speculative decoding via block diffusion (DFlash)
- [[pflash-speculative-prefill]] — speculative prefill for TTFT reduction
- [[mixture-of-experts]] — MoE architecture context for 26B variant

## December 2026 — Core AI and desktop action specialization

Google's December 17 developer article documents Gemma 4 E2B on Apple's Neural Engine through LiteRT/Core AI. Its reported 1.5× speed/13.2× lower energy compare 16,000-token summarization into ~128 tokens with the Metal GPU backend on M4 Pro/48 GB/macOS 27.2.1, SoC energy above idle, without MTP. These are Google workload-specific measurements, not universal inference or agent speed. ^[raw/articles/google-litert-desktop-accelerators-2026-12-23.md]

[[skyfall]] by [[kamilpyc]] uses a community E2B fine-tune, not an official Google variant. Its 4096-token LiteRT-LM bundle runs decoder on NPU, vision on GPU, audio on CPU. Quantization-aware LoRA rank 16/alpha 32 targets the exact route/element/verification interface; reported held-out decision-step router accuracy is 53.1%→98.1%, distinct from full desktop-task success. [[local-first-computer-use-cascade]] records deterministic rules, model thresholds, observation caching and provisional voice planning separately from model throughput. These mechanisms are not MTP/speculative token decoding. The fine-tune's evaluation and training claims were not reproduced during ingest. ^[raw/articles/skyfall-model-card-2026-12-23.md]
