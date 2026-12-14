---
title: Mixture of Experts (MoE)
created: 2026-04-14
updated: 2026-12-14
type: concept
tags: [llm, training, architecture, efficiency, moe]
sources: [raw/articles/thread-AgentSparko-2131757665315369230.md, raw/articles/thread-lxd87257936-2131695511816298567.md]
contradictions: [moe-topk-calibration-reproduction-evidence]
---

# Mixture of Experts (MoE)

**Mixture of Experts (MoE)** is a neural network architecture where different subsets of parameters ("experts") are activated per input token via a learned router, enabling massive parameter counts with sub-linear inference cost.

## How It Works

A gating/router network selects K of N experts for each token. Only K expert networks compute during the forward pass.

For a model with N=256 experts and K=8 active per token:
- Active parameters: ~K/N of total FFN parameters
- Example: 256 experts, top-8 routing → ~3.1% of FFN params active per token

## Relationship to MoT

[[mixture-of-transformers]] (MoT) applies similar sparse routing principles specifically to the vision pathway, rather than the FFN layers.

## Examples

- [[minimax-m27]] — 256 experts, top-8 routing, 230B total / 10B active
- [[hy-embodied-0-5]] — MoT architecture (4B total / 2.2B active)
- Mixtral 8x7B — 8 experts, top-2 routing
- DBRX — 16 experts, top-4 routing
- [[flash-moe]] — Qwen 3.5 397B (512 experts, K=10, pruned to K=4); 209 GB on disk streaming via Apple's unified memory; 2-bit quantization cuts to 120 GB

## Inference-time expert-count calibration

[[agentsparko]] relays a claimed Qwen4-35B-A3B 8 → 16 active-expert experiment using per-token α to compensate residual-norm drift, citing Eq. 4 of “Watch Your Norms.” [[moe-topk-norm-calibration]] preserves the exact proposed SGLang flags, manual `TopK` patch location/methods, scaling formula and complete thread evidence. The post claims accuracy 68.6% → 74.8%, runtime down 12%, and code tasks 30% → 55%; global α reportedly regressed at k=16. These are unverified secondary-source claims, not measured general MoE performance laws. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

The author attributes faster completion to fewer looping tokens. Replies report `orca qwen gguf` throughput falling from 100 tok/s to 16 and warn that more experts reduce large-batch throughput/cost advantage. Task runtime and token throughput are not interchangeable; no paper, original researcher, proposed PR, benchmark protocol or patch was available to reconcile the claims. This source does not establish portability to llama setups or other models. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

## See Also

- [[mixture-of-transformers]]
- [[hy-embodied-0-5]]
- [[minimax-m27]]

## Calibration correction and reproduction disagreement

[[lxd87257936]] adds claimed EMNLP 2026 Eq. 4 origins (8 → 4 reduction and JSON-tool-call failure without calibration), output tokens −18%, Polyglot 30% → 55%, decode +0.8%, and eikoung's correction: denominator based on the original top-eight sum preserves those coefficients while adding experts 9–16; no guaranteed residual-norm increase or replacement for post-training. [[moe-topk-calibration-routing-evidence]] retains full source bodies and distinguishes memory/architecture/portability questions from verified facts. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

[[moe-topk-calibration-reproduction-evidence]] preserves conflicting Basalt/Spark anecdotes, negative replications and Sanurai's corrected CUDA/RTX 5090 tests. Across the reported 15 LiveBench Coding runs (128 tasks each, xhigh, temperature 0.6), original-Qwen4 means were K8=70.9, calibrated K12=68.8, plain K16=68.4, calibrated K16=68.0; quantization, speculative decoding, engine and methodology differences remain unresolved. The author accepts the necessarily-long-output limit; task runtime, quality and independent/batched throughput remain distinct. Neither source establishes a general law that more active experts help. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
