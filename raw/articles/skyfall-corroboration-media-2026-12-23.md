---
source_url: https://x.com/KamilPyc/status/2135131770118909999
ingested: 2026-12-23
sha256: dbe553a25af0df0080eb26fea035d8c670355529d98ff8e0f1ef05e9af3606f3
---

# Skyfall — corroboration and media observations

## Capture and provenance

- Ingest date: 2026-12-23. X launch dated 2026-12-21; later author replies dated 2026-12-21–22.
- Repository README, benchmark report, LICENSE, runtime.lock and models.lock captured from main and byte-compared against commit `e7bb06331eeb4c2ac1158ca0cc105c87f736d66e` (committer date `2026-12-23T12:35:39Z`). All five matched. No application/model installation, Swift build or runtime benchmark was performed.
- The Google developer article's normal extractor omitted paragraphs with literal ellipses. The saved raw article instead uses a complete `.blog-detail-container` HTML-to-Markdown conversion from the canonical page, retaining image links/captions, all accelerator sections and acknowledgements. Google publication date: 2026-12-17.
- The Hugging Face model card and repository locks are primary author documents, not independent reproduction of training/latency/privacy claims.

## Launch benchmark photo

Image: ../assets/skyfall-2135131770118909999-benchmark.jpg
Visible title: Time to first action. Statistic: median request-to-first-action, shorter is faster. One row: Type into a search field. Skyfall (on-device): 365 ms; Leading open-source agent (cloud models): 1,194 ms. No sample size, hardware, named comparator or footnote appears. This launch photo differs from the later repository report; preserve both rather than substitute one for the other.

## Launch demo

Image: ../assets/skyfall-2135131770118909999-demo.jpg
Downloaded clip metadata: 26.700 seconds, video and audio. Contact sheet sampled by ffmpeg at one frame per six seconds. Visible states include a Safari recipe, “Scroll”, “Zoom in”, Finder Downloads and a slide stating “The model runs on the Neural Engine”. These are presented demo frames, not measured inference-device evidence or an independent latency test.

Whisper transcript retained separately at raw/transcripts/skyfall-demo-audio-2026-12-23.md; spoken commands include open calculator, scroll down, next tab, search for pizza ovens, zoom in and open downloads.

## Separate multistep demo quoted by the author

Images: ../assets/skyfall-2135314252483424595-demo.jpg and ../assets/skyfall-2135314252483424595-cart.jpg
Video duration 41.100 seconds. Six-frame contact sheet at one frame per seven seconds plus a separate frame at 40 seconds.

Observed: System Settings General then Appearance, a dark appearance selected, Amazon homepage, search text coffee mugs, search results and an Add to cart action card. The final 40-second frame shows the YETI listing's “1 in cart”, an Amazon cart sidebar with one tumbler and subtotal PLN 116.57, and header cart count 1. The assistant action indicator remains blue rather than completion-checked. This establishes a visible cart state in the author's demo, not a purchase, live reproduction, or proof every intended step was completed. No permission prompt is visible in the sampled frames.

The machine transcript includes “Add Water the Lawn to my Reminders.” The sampled frame at 18 seconds still shows Appearance, not Reminders, so no successful reminder creation is inferred. Full ASR segments are preserved rather than silently removing this command.

## Evidence boundaries

Confirmed: primary documents were retrieved; license text is MIT for code and model card states Apache-2.0 for weights; documented APIs, requirements and benchmark definitions are captured. Google independently publishes the Core AI/Neural Engine substrate and its own summarization figures.

Source-claimed, not independently reproduced: 82–800 ms actions, 2–3× alternative speed, 10%→95% pass rate, model decision accuracy and privacy behavior. Google’s 1.5× speed/13.2× energy comparison is a specific summarization workload, not a Skyfall computer-use benchmark. The decoder is NPU, vision GPU, audio CPU; “100% local” is not “every computation on the NPU”. Model downloads and GitHub update checks use network access. Optional external MCP agents may forward observed data to hosted models.
