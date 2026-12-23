---
title: Skyfall
created: 2026-12-23
updated: 2026-12-23
type: entity
tags: [computer-use, desktop-app, open-source, local-first]
sources: [raw/articles/thread-kamilpyc-skyfall-2135131770118909999.md, raw/articles/skyfall-readme-2026-12-23.md, raw/articles/skyfall-model-card-2026-12-23.md, raw/articles/skyfall-benchmark-results-2026-12-23.md, raw/articles/skyfall-license-2026-12-23.md, raw/articles/skyfall-runtime-lock-2026-12-23.md, raw/articles/skyfall-models-lock-2026-12-23.md, raw/articles/google-litert-desktop-accelerators-2026-12-23.md, raw/articles/skyfall-corroboration-media-2026-12-23.md, raw/transcripts/skyfall-demo-audio-2026-12-23.md]
---

# Skyfall

Local-first macOS computer-use agent by [[kamilpyc]]. The menu-bar app reads accessibility trees, proposes actions and, once permitted, clicks/types and re-observes the screen. Its rules → route → element/vision → verification → action loop is documented in [[local-first-computer-use-cascade]]. Repository: https://github.com/PycKamil/skyfall. Announced December 21, 2026; captured December 23. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Runtime and requirements

- Alpha, Apple silicon, macOS 27+; development requires Swift 6.4+/Xcode 27+. Uses nightly LiteRT-LM and Apple Core AI rather than a stable inference release.
- [[gemma-4]] E2B Skyfall Core AI bundle: `gemma-4-E2B-skyfall_coreai_4k.litertlm`, 4096-token context, model-lock size `3193123456` bytes, downloaded to `~/Library/Application Support/Skyfall/models/`. Text decoder runs on the Neural Engine; vision encoder runs on GPU; audio component runs on CPU. Local does not mean NPU-only.
- Runtime pins: `litert-lm-nightly` `0.21.0.dev20261217`, Apple Core AI nightly `2.6.0.dev20261218`, sherpa-onnx `2.0.4`. `scripts/fetch_runtime.sh` prepares `liblitert-lm`, `libLiteRtDispatch_AppleCoreAI`, `libsherpa-onnx-c-api`, `libonnxruntime`; runtime/model locks pin hashes and revisions.
- Optional voice: Parakeet TDT 0.6B v3 int8, Silero VAD v5; Apple SpeechAnalyzer is an alternative. Initial model compilation is documented around 25–30 seconds, then cached; this is not part of an 82 ms warm-action claim.
- Permissions: Accessibility, Screen Recording, optional Microphone. README also names “System & App Protection Override” from macOS 27.3. Screen Recording requires relaunch to take effect. All are source-documented requirements, not permissions granted during this ingest. ^[raw/articles/skyfall-readme-2026-12-23.md] ^[raw/articles/skyfall-models-lock-2026-12-23.md] ^[raw/articles/skyfall-runtime-lock-2026-12-23.md]

## Interfaces and execution boundary

- Text: ⌃Space opens the request field; typing over a running request pauses/replaces its plan. Voice: always listening, “Hey Skyfall”, or hold ⌥Space.
- Default per-app choices: Allow Once, Always Allow, Just Show Me. The live loop rechecks the target, waits for screen changes, pauses on physical takeover, and stops at repetition, uncertainty or 20 actions. Esc, Stop and ⇧⌘Esc stop execution; Undo is offered where reversible.
- README describes irreversible-action confirmation, but its `never ask` user setting disables every confirmation. This exception must not be flattened into an unconditional “always confirms” guarantee.
- Optional MCP is off by default: Settings › Agents enables `look`, `act`, `stop`; `Skyfall --mcp` relays to the running app through a private socket. Read-only mode is available. Agent-origin requests require physical approval per app/task and risky step; spoken yes and the user's `never ask` do not approve them. Terminals, System Settings and password apps are excluded for agent requests. This is expressly not an OS sandbox.
- Local inference rejects hosted/non-loopback inference endpoints. Model downloads and daily GitHub release checks still use the network. An external coding agent can send its MCP observations to a hosted model; Skyfall-local inference is not end-to-end locality for that external workflow. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Documented build and CLI

Commands archived from the README; not executed during ingest:

```sh
cd swift
swift build -c release
swift test
SKYFALL_REAL_MODEL=1 swift test
../scripts/build_app.sh --release
open build/Skyfall.app

skyfall ax-dump [--tree-file PATH]
skyfall act "<task>" [--tree-file] [--image] [--threshold] [--no-vision]
skyfall act --tasks-file tasks.txt --json
skyfall bench everyday [--json] [--out PATH]
skyfall bench speed --runs N --seed 1
skyfall bench tasks [--split dev|test|heldout|fresh] [--only ID] [--after-another] [--verbose] [--out PATH]
```

The `act` CLI is preview mode; permitted live app execution is a separate path. `swift test` skips two real-model tests unless opted in; real CGEvents tests require `SKYFALL_LIVE_TESTS=1` against SkyfallFixtureApp. App signing follows SIGN_IDENTITY → Developer ID → local development identity → ad-hoc; privacy grants may reset with ad-hoc rebuilds. ^[raw/articles/skyfall-readme-2026-12-23.md]

## Evidence and benchmark reconciliation

**Confirmed primary-document content:** repository and fine-tuned model card exist; code LICENSE is MIT, model card says Apache-2.0. Five repository captures byte-match commit `e7bb06331eeb4c2ac1158ca0cc105c87f736d66e`. Google independently documents LiteRT's Apple Core AI/Neural Engine support. No app/model build, privacy audit or runtime benchmark was performed here. ^[raw/articles/skyfall-corroboration-media-2026-12-23.md]

**Source-claimed, not independently reproduced:** launch says 82–800 ms per command, 2–3× faster than tested alternatives, 10%→95% pass rate and $0 inference. Launch benchmark photo shows one search-field row: 365 ms versus 1,194 ms median request-to-first-action. The later repository report differs: search 0 ms, click 1154 ms, scroll/find 1 ms, answer 2037 ms p50; first cold-process search 122 ms. Its own report warns the comparator uses different machines, clocks, simulated apps and replayed model delays. These are not a controlled head-to-head or a universal task-completion speed claim. ^[raw/articles/thread-kamilpyc-skyfall-2135131770118909999.md] ^[raw/articles/skyfall-benchmark-results-2026-12-23.md]

Google's 1.5× speed and 13.2× lower energy refer specifically to 16,000-token summarization into ~128 tokens on M4 Pro/48 GB/macOS 27.2.1, SoC power above idle, no MTP drafter. That supports the enabling backend, not Skyfall's exact action timing or pass rate. ^[raw/articles/google-litert-desktop-accelerators-2026-12-23.md]

**Observed author demo:** sampled video shows Appearance changing to dark and an Amazon YETI cart state with one item; full machine-transcribed commands and frame caveats are retained in raw sources. A spoken Reminders command is not visibly demonstrated in sampled frames. No independent live task success is claimed. ^[raw/articles/skyfall-corroboration-media-2026-12-23.md]

**Uncertain/future:** the author says any ARM Mac might work but was not tested; 24 GB is described as plenty, not a minimum. Windows/Linux ports, better memory for revisited screens and audio-source selection appear as possibilities/follow-up work, not demonstrated features of the launch. The README captured later already documents microphone selection; preserve the source-date distinction. ^[raw/articles/thread-kamilpyc-skyfall-2135131770118909999.md] ^[raw/articles/skyfall-readme-2026-12-23.md]
