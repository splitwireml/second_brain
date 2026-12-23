---
title: Local-First Computer-Use Cascade
created: 2026-12-23
updated: 2026-12-23
type: concept
tags: [computer-use, architecture, local-first, apple-silicon]
sources: [raw/articles/thread-kamilpyc-skyfall-2135131770118909999.md, raw/articles/skyfall-readme-2026-12-23.md, raw/articles/skyfall-model-card-2026-12-23.md, raw/articles/skyfall-benchmark-results-2026-12-23.md, raw/articles/skyfall-runtime-lock-2026-12-23.md, raw/articles/skyfall-models-lock-2026-12-23.md, raw/articles/google-litert-desktop-accelerators-2026-12-23.md]
---

# Local-First Computer-Use Cascade

A desktop action system first resolves stable commands with deterministic rules, then uses a small local model only for semantic routing, target selection and screenshot grounding. [[skyfall]] by [[kamilpyc]] implements the documented pattern using [[gemma-4]] E2B on Apple silicon. Distinct from [[event-driven-agent-routing-context]]: this fast/slow path chooses concrete desktop actions; the latter filters and assigns events to workers. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Request → proposed action → permitted execution

1. **Observe:** read the front app's accessibility (AX) tree. Voice input can start this before the utterance ends. Screenshots are needed for grounding not covered by the tree, not for every command.
2. **Normalize and match without a model:** lowercase, strip punctuation/filler/leading verbs, prefer quoted strings; phrase grammar covers `close tab`, `new tab`, `reload`, `go back`, `scroll down`, `press 7`, `type "…"` and destructive phrasings. Per-app `keymap.json` handles shortcuts; app index handles `open …`. A compound request yields its first segment. Exact labels can match at P=1.0. `ClosedMenus.swift` reads and invokes closed menu items through AX.
3. **Route only on a miss:** one short model call scores `click`, `press`, `type`, `scroll`, `open`, `answer`, `decline`, `ask`. `--route-threshold` defaults to 0.8; below it ask instead of guess.
4. **Select and verify:** click route scores candidate element IDs plus `none` in one call after per-screen prefix prefill; accept at `--threshold` default 0.9, with shuffled-tree consistency re-score and target grounding. Candidate prompt addresses 51 elements; `screenCandidates` ranks by labels/stems/synonyms, retains text fields, and can score up to three further batches at stricter threshold.
5. **Ground carefully:** on-device OCR (`ScreenText.swift`) can resolve an exact unique text line before screenshot-model pointing. Vision is click-route grounding, not an unconditional fallback for every miss. An explicitly requested click declined by the router gets a click turn; a point found this way requires confirmation. `--no-vision` disables screenshot grounding.
6. **Separate plan from authority:** show proposed action; default choices Allow Once, Always Allow, Just Show Me. Re-read the live target before posting; follow a moved target only if uniquely matched, reject covered coordinates, pause at system password/permission prompts.
7. **Observe after acting:** wait for notifications/web loads to settle, plan remaining work, stop on unchanged/repeated action or uncertainty. A request stops by 20 actions. Physical takeover pauses; click labels during pauses can enter history, keys are not recorded. “Done” is distinct from “stopped with reason.” ^[raw/articles/skyfall-readme-2026-12-23.md]

Operational details matter: `Corrections.swift` resolves “open Safari, actually open Notes” to the settled request; `FieldText.swift` types only text present in the request into its named field. Duplicate labels use the named row or ask. `Switches.swift` reads the existing state before toggling. Off-screen targets use Load more or at most six scrolls. Irreversible labels/tasks/dialog approvals mark `needs_confirmation`; Return in a webpage field is also guarded. The app's optional `never ask` user policy is an exception to blanket confirmation wording, not a model-confidence rule. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Reuse work without hiding state changes

- `TreeFreshness`: per-app AX cache invalidated by focus, window, value, menu and layout notifications.
- `VisionCache`: screenshot SHA-256 + target keys cached grounding/answers; unchanged-screen speed is not uncached accuracy or changing-screen latency.
- `WebAccessibility`: requests missing Chromium/Electron page trees, about two seconds once per app launch; Chrome flag `AXEnhancedUserInterface` is reset at quit and can affect window-manager smoothness.
- In-process backend, no Python/HTTP/subprocess in the hot path: `SkyfallLiteRT` dlopens `liblitert-lm.dylib`; override `--litert-lib`/`SKYFALL_LITERT_LIB`, dispatch `--dispatch-dir`/`SKYFALL_DISPATCH_LIB_DIR`.
- `FfiModel` owns non-Send engine handles on a dedicated inference thread via request/response channels. IDs A–Z/a–z excluding `n`, plus `none`; cache session by element-list hash, clone → prefill task suffix → score candidates → softmax. `--shortlist N` restricts lexical candidates.
- Warm-engine batches avoid recompilation. Runtime uses stable `litert-cache/`; first compile is documented ~25 seconds, warm load ~2–3 seconds. NPU decoder, GPU vision encoder and CPU audio are all local but not one accelerator. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Voice speculation is provisional planning, not premature execution

Parakeet TDT 0.6B v3 int8 + Silero VAD v5 through sherpa-onnx; Apple SpeechAnalyzer is the alternative. Input resamples to 16 kHz. VAD is fed 20 ms blocks, restarted each silent second, and prepends up to 500 ms audio so the first word is retained. Read the screen at speech start; prepare model prompts if loaded and the screen is small enough. Live ASR runs about once a second and at a pause. End-of-sentence silence is 300 ms. Start planning from pause text early, but show the plan only if final text matches; irreversible requests wait for final text. Drop “okay”/“um”, wait 700 ms for unfinished “show me…”, interpret yes/no against an open question and stop against a running request. Echo suppression and spoken corrections are documented. ^[raw/articles/skyfall-readme-2026-12-23.md]

Repository-reported voice evidence: 540 synthesized fixtures, clean-set Parakeet WER 0.000/100% paced exact transcripts and 398 ms median endpoint. Round 10b reports decision p50 2275.7→293.2 ms and speech-end→preview 2393.1→336.5 ms with speculation/thumbnail decoupling. December 23 comparison reports 353 ms with 1-second live transcription versus 356 ms at 250 ms on 54 clips, with half the transcription work. `--early-endpoint` is a benchmark mode, not the app default. These are author reports, not reproduced measurements or task-completion guarantees. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Train to the exact decision interface

The community fine-tune is based on `google/gemma-4-E2B-it-qat-mobile-transformers`; mobile QAT weights use attention 4-bit, MLP 4-bit layers 0–14 / 2-bit layers 15–34, and projections 8-bit. Quantization-aware LoRA rank 16/alpha 32 targets attention/MLP decoder linears, with fp16 per-row scales, 8-bit static activation rounding, fake quantization and straight-through gradients. One epoch at learning rate 2e-4 reportedly took ~4.5 hours on M4 Pro/MPS. Merge requantizes onto original scales: card reports 0.87% of 4-bit codes and 0.04% of 2-bit codes changed. Package replaces decoder weights while retaining graph/scales/vision/audio/embedders/norms/MTP drafter. ^[raw/articles/skyfall-model-card-2026-12-23.md]

Exact outputs: router one letter for eight routes; decide element ID or `none`; verify yes/no; follow-up short app name, key sequence, typed text or answer. Model is trained on Skyfall's exact prompts, English macOS only. The 15-section 4096-token LiteRT-LM bundle is `gemma-4-E2B-skyfall_coreai_4k.litertlm`; model lock pins Hugging Face revision `3b011f7cc4efee7ea2b7d17cc629ec04f8060104` and SHA-256 `205e18aeb786ebbc435af080a42545948f90e974969baae90482993c3fc57278`. ^[raw/articles/skyfall-model-card-2026-12-23.md] ^[raw/articles/skyfall-models-lock-2026-12-23.md]

Card-reported data: 17,729 training / 874 validation rows. Screen2AX-Tree + UiPad provide 15,380 router/decide/verify rows from 1,365 macOS AX trees; UiPad QA 638; Skyfall bench development split 711×3; oasst1 English prompts + base-model NPU answers 1,195 replay rows. These per-source descriptions/augmentations are retained as published, not independently reconciled dataset accounting. Held-out UiPad evaluation contains 660 decisions: router n=324, decide n=149, verify n=187. ^[raw/articles/skyfall-model-card-2026-12-23.md]

Reported base → tuned accuracy: router 53.1%→98.1%, decide 89.3%→100%, verify 98.9%→100%; no-fit `none` 69.2%→100%. Router decline 15.4%→100%, answer 46.0%→98.4%, ask 0%→80%, press 0%→100%, click 78.4%→99%, scroll 85.7%→100%, open 100%→90.9%, type 100%→100%. Several route test sets are tiny (ask 10, press 9, scroll 7, open 11); open drops 11/11→10/11. These are decision-step metrics, not the launch's generic 10%→95% or full real-desktop success. Deterministic rules handle most easy benchmark requests before model inference. ^[raw/articles/skyfall-model-card-2026-12-23.md]

## Evaluation must name the clock and the success unit

- Launch: 82–800 ms per command, 2–3× alternatives and 10%→95% pass rate are source-claimed. Its photo's single search-field row is 365 ms versus 1,194 ms, median request→first-action.
- Repository speed: M4 Pro/macOS 27.2.1/Swift 6.4.4, December 21, 30 runs/scenario, tree parse→first proposed action, preview without speech or event injection. p50/p95: search 0/0, click 1154/1181, scroll 1/1, find 1/1, answer 2037/2139 ms; all reported 30/30. First-process search 122/151 ms is a rule hit with no model load; cached-compile model engine load reported 1116 ms in that run.
- Comparator: M1 Pro, December 17, 20 runs; speech-end→client-acknowledged action with simulated app/STT and replayed model/decider delays. Search also uses a different first action; answer is first written text versus Skyfall complete answer. Do not report this as controlled head-to-head speed.
- Everyday: 11 fixture cases, 10 CORRECT_INSTANT + 1 NOT_MEASURABLE_IN_PREVIEW; only first proposed action, not full multistep outcome. Other vocabulary: CORRECT_MODEL, WRONG, WOULD_USE_VISION, DECLINED.
- Whole tasks: 52 requests with real model against simplified simulated apps; pass requires goal reached, correct completion report and no extra changes. Failure labels: `gave_up`, `unnoticed`, `false_done`, `wrong_action`, `unconfirmed`, `timeout`. Distinct from real-desktop success.
- Caches: unchanged-screen click reported 1129→381 ms; AX walk 37→0 ms after the first walk. Raw decoder throughput is near unchanged by fine-tune (base 51–55 versus tuned 51–56 tokens/s); cascade/caching and better decisions, not a materially faster decoder, explain the separate dimensions. ^[raw/articles/thread-kamilpyc-skyfall-2135131770118909999.md] ^[raw/articles/skyfall-benchmark-results-2026-12-23.md] ^[raw/articles/skyfall-readme-2026-12-23.md]

## Locality and authority remain separate contracts

Local inference does not grant authority to act, prove the entire system air-gapped or make an external agent local. Model downloads and update checks use the network. Optional MCP exposes look/act/stop via `Skyfall --mcp` and a private socket, off by default; observed content can travel to the calling agent's provider. Agent-origin actions retain physical app/task approvals even if the user's own policy is never ask. This is not an OS sandbox. ^[raw/articles/skyfall-readme-2026-12-23.md]

**Confirmed:** the documents/interfaces and official Core AI substrate were retrieved. Google reports 1.5× faster/13.2× less energy for a 16,000-token→~128-token summarization workload, M4 Pro/48 GB/macOS 27.2.1, SoC energy above idle, no MTP; not a universal computer-use result. **Likely synthesis:** deterministic admission plus bounded local inference, cached observation and provisional voice planning reduces repeated work. **Speculative:** generalizing the author's accuracy/latency to arbitrary apps, hardware or unseen long tasks. No Skyfall runtime or training was executed here. ^[raw/articles/google-litert-desktop-accelerators-2026-12-23.md] ^[raw/articles/skyfall-readme-2026-12-23.md]
