---
title: AgentSparko
created: 2026-12-14
updated: 2026-12-14
type: entity
tags: [person, x-creator, local-llm, inference, moe]
sources: [raw/articles/thread-AgentSparko-2131757665315369230.md]
---

# AgentSparko

AgentSparko 💥 (`@AgentSparko`) authored the December 12–13, 2026 local X thread relaying a claimed training-free Qwen4-35B-A3B expert-count/norm-calibration discovery. The original researcher is not identified in the available text; this is a secondary explanation, not evidence that AgentSparko originated or implemented it. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

## Source-described technical contribution

- [[moe-topk-norm-calibration]] retains the complete root/instruction posts and reply evidence. The claimed intervention increases active experts from 8 to 16, compensating residual-norm drift using per-token α from Eq. 4 of “Watch Your Norms”; global α reportedly regressed at k=16. The source calls it a three-line router hook with no retraining but supplies no actual patch. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
- For [[sglang]], the proposed, **once-merged** launch example is `--num-experts-per-tok 16 --moe-topk-norm-calibration token_alpha --moe-k-train 8`. The manual route clones SGLang, edits `sglang/srt/layers/moe/topk.py`, class `TopK`, methods `forward_cuda` / `forward_native`; after normal top-k + renormalization, multiply selected expert weights by `α = sum(probs of your top-r) / sum(probs of the original top-k_train)`, make opt-in for A/B testing, rebuild / reinstall and test with k=16. These are source instructions, not validated interfaces or an executed implementation. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
- Claimed results: accuracy 68.6% → 74.8% (+6+ points), runtime down 12%, coding-task scores 30% → 55%, fewer looping/wasted tokens. AgentSparko attributes faster completion to less looping, not measured higher token throughput; no hardware, task corpus, batch-size protocol, logs or benchmark artifact is provided. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
- The author leaves compounding gains with added looping unresolved (“Someone will try it”), replies “Yep.” to whether expert pruning makes an LLM dumber, and redirects Claude-code setup questions to the first reply; these are replies, not established general results. A commenter reports `orca qwen gguf` falling from 100 tok/s to 16; Andrew Rufail objects that more active experts can reduce large-batch token throughput/cost advantage. Neither independently verifies or refutes the unspecified reported runtime experiment. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

## Evidence boundary and related topics

The original-post and SGLang issue/proposed-PR shortlinks, cited paper, quoted researcher post and any clean gist/patch were unavailable within the frozen local source. No links were resolved, code executed, feature merge confirmed or model/result independently verified. `Qwen4-35B-A3B` is preserved exactly as source-named, not normalized to an existing Qwen3 model. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

- [[mixture-of-experts]] — architecture and router context.
- [[qwen]] — family context, not independent confirmation of this thread's model or metrics.
