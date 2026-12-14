---
title: MoE Top-k Norm Calibration
created: 2026-12-14
updated: 2026-12-14
type: concept
tags: [llm, moe, inference, optimization, local-llm, evaluation]
sources: [raw/articles/thread-AgentSparko-2131757665315369230.md, raw/articles/thread-lxd87257936-2131695511816298567.md]
related_entity: [[agentsparko]]
contradictions: [moe-topk-calibration-reproduction-evidence]
---

# MoE Top-k Norm Calibration

## Definition and bounded synthesis

Changing inference-time expert top-k while compensating the selected weights with a token-specific scale is the reusable method relayed by [[agentsparko]]. In this thread, increasing Qwen4-35B-A3B from its claimed default 8 active experts to 16 drifts the residual norm; Eq. 4 of “Watch Your Norms” is cited for per-token α. The root calls this an academic trick applied backwards, a three-line router hook and zero-retraining quality gain. No original paper/researcher/implementation is available to establish those claims. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

1. **Proposed [[sglang]] interface:** `--num-experts-per-tok 16 --moe-topk-norm-calibration token_alpha --moe-k-train 8` is explicitly an illustrative **once-merged** launch option, not a confirmed existing flag set. The post's “Until the PR is merged” list mixes a future easy route with a purported manual-now route; preserve that timing rather than treating both as available. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
2. **Manual source-described handoff:** clone SGLang → `sglang/srt/layers/moe/topk.py` → class `TopK`, `forward_cuda` / `forward_native` → normal top-k + renormalization → multiply selected expert weights by `α = sum(probs of your top-r) / sum(probs of the original top-k_train)` → make opt-in for A/B testing → rebuild / reinstall → test with k=16. Preserve `top-r` and `top-k_train` exactly: no concrete tensor code, normalization convention, API signature or three-line patch is supplied. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
3. **Token versus global calibration:** the source says per-token α worked and global α regressed at k=16. It supplies neither the global setting nor ablation data; the cited issue is said to contain the motivation/formula, not reproduced as independent evidence. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
4. **Quality/runtime claims:** 68.6% → 74.8% (+6+ points) accuracy, overall runtime down 12%, code tasks 30% → 55%; fewer wasted/looping tokens allegedly outweigh more work per step. These are source-reported task-completion claims, not measured tokens/sec guarantees. Hardware, quantization, benchmark identity/sample sizes, batch sizes, generation settings and logs are absent. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
5. **Counter-evidence and workload boundary:** TresCommasXRP reports `orca qwen gguf` at 100 tok/s before versus 16 afterwards, without a reproducible setup. Andrew Rufail warns of significantly reduced token throughput at large batch sizes and no universal cost advantage. End-to-end completion time, single-stream throughput and batched serving economics are distinct; the thread does not reconcile them experimentally. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
6. **Unresolved generalization:** Eli's `Qwen4-35B-A6B` naming is a commenter inference, not a verified model rename or active-parameter count. The llama-setup port and applicability to `flint-1.1` / `inkling-2-mini` are questions, not compatibility evidence. Compounding gains with added looping are explicitly untested; the author's “Yep.” on pruning is not a pruning study. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]
7. **Other reply context:** Claude code setup requests, repositories as easy to install as an `.exe`, and Claude Code/Codex obsolescence rhetoric do not establish a tested agent workflow or frontier/local-model comparison. `handoff.md` offloaded to a `Raspberry Pi4`, watching/logging and `Betelgeuse` are Buford's unrelated commenter aside, **not components of norm calibration**. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

## Mechanically retained root and instruction posts

Text below is copied from the frozen export, including source spelling, punctuation, numeric claims, formula and unexpanded links. It is archival evidence, not runnable implementation or an endorsement. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

### Post 1: AgentSparko 💥 (@AgentSparko) — 2131757665315369230

```text
We can finally make Qwen 4 35B significantly smarter and faster with just 3 lines of code… no retraining needed 🚀🔥

Someone in the open-source community just reverse-engineered a clever academic trick and applied it backwards on Qwen4-35B-A3B. Result? Instant IQ boost and actual speed gains. 🤯

What happened:

- Accuracy jumped from 68.6% → 74.8% (+6+ points) 📈  
- Overall runtime dropped by 12% ⚡  
- Code task scores nearly doubled (30% → 55%)  
- The model stops wasting tokens looping on itself  

The crazy part: they *increased* the number of active experts (from 8 to 16) and used a simple scaling formula. More work per step… yet it finishes faster because the AI gets smarter and talks less nonsense. 🧠✨

Big labs spend millions on post-training. The open-source crowd just unlocked a free performance leap with a tiny router hook. MoE models clearly have a lot more juice left in the official settings. 👀

This is the kind of 3-line hack that makes local AI feel like it leveled up overnight. 🎉

All the implementation instructions and original researcher post in the first reply of my thread. 👇
```

### Post 2: AgentSparko 💥 (@AgentSparko) — 2131757997730734260

```text
Here’s the original discovery + the SGLang feature request if you want to try the 3-line “token α” trick yourself:

Original post by:  
https://t.co/dy19XGZenl

SGLang issue / proposed PR:  
https://t.co/Wy5jOHQ92o

**What it does (simple version):**  
When you raise top-k from the default 8 → 16 on Qwen4-35B-A3B, the residual norm drifts. The paper’s Eq. 4 (“Watch Your Norms”) fixes it with a per-token scale factor α. Result: big quality jump and fewer wasted tokens, so it often ends up *faster* overall. Zero training.

**Until the PR is merged, you have two options:**

1. **Easiest (once merged)**  
   Just launch with something like:  
   `--num-experts-per-tok 16 --moe-topk-norm-calibration token_alpha --moe-k-train 8`

2. **Manual patch right now**  
   - Clone SGLang  
   - Find `sglang/srt/layers/moe/topk.py` (class `TopK`, `forward_cuda` / `forward_native`)  
   - After the normal top-k + renormalization, multiply the selected expert weights by the per-token α from Eq. 4:  
     `α = sum(probs of your top-r) / sum(probs of the original top-k_train)`  
   - Make it opt-in so you can A/B test.  
   - Rebuild / reinstall and test with k=16.

The issue already has the exact motivation and the formula, so you can implement the 3-line scale from there. Per-token α is what worked; global α regressed at k=16.

Drop a comment if you get it running or if someone shares a clean gist/patch! 👇
```

## Reply evidence (complete bodies, source order)

Replies are attributed to their commenters; author replies do not fill missing implementation/benchmark evidence. Post numbers match the raw source. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

**3. psyyo (@itspsyyo)**
> @AgentSparko Open models are the way 🫡

**4. @profondob1ue (@profondob1ue)**
> @AgentSparko Where is the link I can give my Claude code to run it

**5. eli (@mc1_e)**
> @AgentSparko so Qwen4-35B-A3B  is now Qwen4-35B-A6B🤔

**6. AgentSparko 💥 (@AgentSparko)**
> @profondob1ue As I already mentioned in the post, all the instructions are in my first reply for my post.

**7. Hassan Fall (@hassan_griff)**
> @AgentSparko @AmrananmAnRa  Heute Nacht auf die bench

**8. David Siroky (@dsirokyai)**
> @AgentSparko Between adding looping and this what are the compounding gains?

**9. YaboiJosh (@joshisyaboi)**
> @AgentSparko Is there some way I can do the same thing with my llama setup?

**10. pasar ginting perangin angin (@cpatr922)**
> @AgentSparko Then pruning expert makes llm dumber ? lol

**11. AgentSparko 💥 (@AgentSparko)**
> @dsirokyai Good question. Someone will try it and let everyone know pretty soon.

**12. AgentSparko 💥 (@AgentSparko)**
> @cpatr922 Yep.

**13. Goyim United (@MagicCityMemes)**
> @AgentSparko https://t.co/HCrxj9aqCQ

**14. Mr. Irrelevant (@Mike1786122)**
> @AgentSparko I really believe the need for paying for ai is almost obsolete and that is why politicians are proposing a Kyc and attempt to block access to open source or at the very least make it extremely difficult

**15. TresCommasXRP.ICP (@TresCommasXRP)**
> @AgentSparko it seems the speed drops dramatically, however. or am i doing something wrong? i was getting 100 tok/s with orca qwen gguf. im getting 16

**16. J Tino (@keepcalmnowdude)**
> @AgentSparko @bot check this out

**17. 安叫兽|Bird🕊️ 🔶 BNB (@ajs6888)**
> @AgentSparko 这三行改了啥，准确率和速度还能一起涨？

**18. Buford T. Justice (@BufodJustice)**
> @AgentSparko I offloaded the handoff.md to a Raspberry Pi4. Just watches and logs. Hitting it with Betelgeuse now.

**19. AgentSparko 💥 (@AgentSparko)**
> @ajs6888 For your first question read my first reply here and for the second question you can understand the answer from my post and from the quoted post. The speed becomes better because the model does not thing in a loop anymore.

**20. Batboy Supreme (@Batboy_Supreme)**
> @AgentSparko I’m waiting for when these databases and repos are as easy to install as an .exe.

**21. wi11_S_C (@wi11_S_C)**
> @AgentSparko @grok , how likely this trick work for flint-1.1 and inkling-2-mini?

**22. Andrew Rufail (@AndrewRufail)**
> @AgentSparko Increasing the number of active experts is a cool idea but it will significantly reduce the token throughput at large batch sizes so the cost advantage might not always be there

**23. 🐰 🦄 Kimberly 🦄 🐰 (@Nesphalim)**
```text
@AgentSparko We're approaching a stage where frontier AI is not justified any more.  

Claude Code &amp; Codex become impotent &amp; worthless.  Local AI is slower but it works &amp; gets the job done accurately.
```

## Evidence limits and related concepts

Only the local thread was ingested. Original researcher post, cited “Watch Your Norms” paper/Eq. 4, SGLang feature request/proposed PR, linked media/quoted post and runnable gist were not inspected; shortlinks remain unresolved. No model existence, merge status, formula correctness or result has been independently verified. No source commands were run. ^[raw/articles/thread-AgentSparko-2131757665315369230.md]

- [[mixture-of-experts]] — router/expert-count context; not a general rule that more experts always improve speed.
- [[moe-consumer-gpu-tuning]] — separate Qwen3.6/llama.cpp hardware/offload workflow; no equivalence or port is established here.
- [[inference-engine-guide-2026]] — workload/throughput measurement context, separate from the thread's unverified claims.

## Second-source correction and replication boundary (December 12–13, 2026)

[[lxd87257936]] independently relays the same community claim, adding PyTorch, a 41GB lookup-table aside, output tokens −18%, Polyglot 30% → 55% and decode overhead +0.8%. The root describes claimed EMNLP 2026 Eq. 4 as an 8 → 4 expert-reduction norm-preservation method (without it JSON tool calling reportedly failed), reversed by the community for 8 → 16. These are local secondary-source statements, not publication/benchmark verification; complete bodies are in [[moe-topk-calibration-routing-evidence]]. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

eikoung corrects the amplification account: using the original top-eight weight sum as denominator keeps their original coefficients for the same router scores while adding experts 9–16; it does **not** guarantee residual-norm growth or replace post-training. The original paper tested reduction, expansion is a community experiment, and the SGLang PR was unmerged **according to the December 12 reply**, not checked as present status. This qualifies rather than silently overwrites AgentSparko's source-described residual-norm explanation. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

[[moe-topk-calibration-reproduction-evidence]] contrasts the Basalt/Spark 2x–3x anecdote and no-benefit/slower replies with Sanurai's reported Basalt CUDA/RTX 5090 tests of Qwen4-35B-A3B NVFP4, Swift and Swift Abliterated. Their corrected K16 + Eq. 4 (`token_alpha`) preserves top-eight coefficients, adds 9–16 and leaves the shared expert unchanged; numerical routing validation and a CUDA synchronization fix did not yield consistent gains. On original Qwen4, 15 LiveBench Coding runs (128 tasks each, xhigh, temperature 0.6) report K8=70.9, K12 + Eq. 4=68.8, plain K16=68.4, K16 + Eq. 4=68.0. Quantization, speculative decoding, implementation and benchmark methodology remain unresolved. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

The full high/xhigh timing-and-score reply is retained in that supplement; faster completion there did not consistently mean better scores. The author agrees that necessarily long outputs can defeat the fewer-token runtime advantage. 96gb/4gb memory, QSA KV-cache doubling, dense 35B + 20B n-gram comparison and vLLM/DeepSeek/Brilliance portability are unverified assertions/questions, not requirements or demonstrated ports. This second source does **not** supply AgentSparko's SGLang flags/path/methods; those remain separately attributed above. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
