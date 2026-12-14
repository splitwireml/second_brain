---
title: "MoE Top-k Calibration: Routing and Portability Evidence"
created: 2026-12-14
updated: 2026-12-14
type: concept
tags: [llm, moe, inference, optimization, pytorch, evaluation]
sources: [raw/articles/thread-lxd87257936-2131695511816298567.md]
related_entity: [[lxd87257936]]
---

# MoE Top-k Calibration: Routing and Portability Evidence

## Scope and interpretation

This is the routing/compatibility evidence supplement to [[moe-topk-norm-calibration]], not a second article-specific technique. [[lxd87257936]] relays the same Qwen4-35B-A3B story; [[moe-topk-calibration-reproduction-evidence]] separates implementation reports from benchmark replication. All claims below are frozen December 12–13, 2026 source claims. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

- **Root claim:** three lines of PyTorch/router Hook code, no retraining, 68.6% → 74.8% accuracy, end-to-end runtime −12%, total output tokens −18%, Polyglot 30% → 55%, decode overhead +0.8%. The 41GB lookup-table removal/quantization-engine aside describes earlier community activity, not a demonstrated dependency or step in this intervention. No three-line patch or benchmark logs are present. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Original versus reversed use:** the root says EMNLP 2026 Eq. 4 originally used token-dependent α to preserve residual-stream norms when reducing active experts 8 → 4, otherwise even JSON tool calls failed; community use reverses this to k=8 → k=16. These publication, original-experiment and failure descriptions are not paper-verified. More activated experts does not itself establish a model rename, active-parameter count or improvement. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **eikoung's mathematical correction (post 12):** ordinary top-16 renormalization dilutes the original top-eight coefficients. Using the original top-eight weight sum as denominator retains those original coefficients for the same router scores and adds experts 9–16. This does **not** guarantee a larger residual norm and does **not** mean three lines replace post-training. The original paper tested reduction; expansion to 16 is a new community experiment. The SGLang PR was **unmerged according to this December 12 reply**, not independently checked as current status. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Source-specific interfaces:** this export names SGLang and a proposed issue/PR, but supplies no launch flags, source path, method names or actual patch. Those interfaces on [[moe-topk-norm-calibration]] come only from [[agentsparko]]'s separate thread. Claude code handoff/download/GitHub/three-line-diff requests, Grok explanations/slides requests, vLLM same-issue and DeepSeek transfer questions, and Brilliance applicability are questions—not demonstrated ports, skills or installs. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Memory/architecture questions:** activating all experts as a dense model, “qwen4-35b dense?”, “A6B”, “96gb vram” and “peak active memory only 4gb” are commenter assertions/questions, not verified memory requirements or measurements. Andrew's proposed 2x KV-cache growth from experts' QSA attention and dense 35B plus 20B n-gram table comparison are speculation, not established model architecture or concurrent-session performance. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Asides and causal limits:** new dflash2 training, uncensored oQ8e, $ant/claude rhetoric and English-language community access are peripheral comments, not components of a validated stack. linhe attributes speed to router congestion/queues and recommends scanning local top-k; the export does not test that causal account. It differs from the root's fewer-output-tokens explanation and must not become an inferred bottleneck diagnosis. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

## Mechanically retained routing, handoff and context posts

Complete bodies retain original Chinese, other languages, source spelling and unresolved links. Attribution/metadata is outside the fences; links and source-described code were not fetched or executed. Related reproduction posts are in [[moe-topk-calibration-reproduction-evidence]]. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

**Post 1. lxd李先生 (@lxd87257936) — 2131695511816298567 — Sat Dec 12 10:19:49 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
开源圈针对 Qwen4-35B-A3B 的魔改简直已经进入“显微镜级手术”阶段了——前两天还在拔 41GB 查找表、卷量化引擎，今天直接有人用 3 行 PyTorch 代码，在完全不重新训练的情况下，把 MoE 模型的推理智商硬生生拔高了 6 个多百分点（68.6% → 74.8%），顺手还把端到端耗时砍掉了 12%。

这招的妙处在于反向薅了学术界的羊毛：原本 EMNLP 2026 论文提出 Eq. 4 是为了给显存不够的穷哥们做减法（把激活专家从 8 个砍到 4 个时用动态缩放系数 α 保住残差流范数，不然模型连 JSON 工具调用都会彻底残废）；结果这老哥脑洞一开，反过来把激活专家数量从默认的 k=8 拉满到 k=16，再用同一套按 token 缩放的权重公式把残差能量放大。

最反直觉的是“多干活反而更快”：按理说每次激活的专家翻倍，单步算力开销应该变大，但因为模型变聪明、不再像以前那样在思维链里自己跟自己绕弯子刷废话，输出总 Token 数直接暴跌 18%，结果整体跑完不仅准确率飙升，连时间都省了一大截——尤其在批量跑代码任务时，Polyglot 得分直接从 30% 翻倍干到 55%，解码开销却只多了 0.8%。

大厂动辄花几百万美元算力去跑后训练和强化学习对齐，开源社区这边直接 3 行路由器 Hook 代码白嫖出大半个版本的性能代差——只能说，MoE 架构的潜力在官方默认配置里简直被封印了一半。
```
**Post 2. 曼达洛人 (@MacArray) — 2131697745039884789 — Sat Dec 12 10:28:42 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 3行代码提速 有点离谱
```
**Post 4. lxd李先生 (@lxd87257936) — 2131729360575136010 — Sat Dec 12 12:34:19 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@MacArray 确实太离谱
```
**Post 6. Jaython (@JaythonChoi) — 2131734181789208799 — Sat Dec 12 12:53:29 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 激活的专家多了占用显存不是更高吗，按照这个思路全激活变成稠密模型更聪明我估计
```
**Post 7. Frank Zeng🇨🇳🇨🇦 (@frankzeng2020) — 2131735573115371728 — Sat Dec 12 12:59:01 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 感谢各路大神把这些牛逼的魔改都开源给大家👍
```
**Post 9. 麦当 (@velpoow) — 2131746952329175106 — Sat Dec 12 13:44:14 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 不重训就能涨6个点，Eq. 4 那个α缩放具体是怎么反着用的
```
**Post 10. 大深拆AI (@yu20341365) — 2131755990815322571 — Sat Dec 12 14:20:08 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 有下载的地址吗？
```
**Post 12. 紅 (@eikoung) — 2131764907280625881 — Sat Dec 12 14:55:34 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
這招真正巧的地方：普通做法把 16 位專家的權重重新湊成 1，原前 8 位的份額也被稀釋。這個校正以原前 8 位的權重總量當分母；對同一組路由分數，原前 8 位維持原本的係數，再加進第 9～16 位。這不是保證殘差範數變大，也不是三行程式取代後訓練。原論文驗的是減少專家，擴到 16 是社群的新實驗；原論文 (https://t.co/JI5OHhQwPm)・SGLang PR 尚未合併 (https://t.co/YzlvVMUJrN)。
```
**Post 13. Byman (@YeungByman) — 2131765517954473993 — Sat Dec 12 14:58:00 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 三行代码就把大模型整得服服帖帖，人类尊严碎一地。
```
**Post 14. pasar ginting perangin angin (@cpatr922) — 2131767707788009844 — Sat Dec 12 15:06:42 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 i want to be involved here
```
**Post 19. Yang Cui (@YangCui28645952) — 2131774496331989315 — Sat Dec 12 15:33:41 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 qwen4-35b dense?
```
**Post 22. @profondob1ue (@profondob1ue) — 2131780653838630932 — Sat Dec 12 15:58:09 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Where is the link I can throw to my Claude code to run it?
```
**Post 24. Matthias Schneider (@semager) — 2131781676582011384 — Sat Dec 12 16:02:12 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 you need a 96gb vram card with that, so this just another useless post
```
**Post 25. mike (@mike00812793) — 2131783082445590645 — Sat Dec 12 16:07:48 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @grok why there's no link for this tool?
```
**Post 26. Apu avocado (@BlackcoinM) — 2131788232371077539 — Sat Dec 12 16:28:15 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Show the 3 diff patch please
```
**Post 27. kayak (@pdirnc) — 2131799782670901285 — Sat Dec 12 17:14:09 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @grok how is peak active memory only 4gb
```
**Post 28. Jorge Ortega (@ortegajorge) — 2131802610327806358 — Sat Dec 12 17:25:23 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 I just finished training my new dflash2 you insensitive clot
```
**Post 30. Alexandra Nicolson (@AlexNicolson_DI) — 2131848118627164230 — Sat Dec 12 20:26:13 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Tip of the hat... from an uncensored oQ8e, myself. 🔥 https://t.co/NGgqXivnrA
```
**Post 36. #M U G A I N B I O (@smchatter1) — 2131900183017590837 — Sat Dec 12 23:53:07 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 GitHub for this work?
```
**Post 38. Quan Do (@quandvdo) — 2131909085968933202 — Sun Dec 13 00:28:29 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @grok what is the skill to generate those type of slide?
```
**Post 41. KAI XU (@MasoNKai720) — 2131926034635477192 — Sun Dec 13 01:35:50 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 想看换到 DeepSeek 上灵不灵，也能涨就说明默认 k 设保守了
```
**Post 45. Magnus Ahlden (@magnus_ahlden) — 2131989718426595510 — Sun Dec 13 05:48:53 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @lxd87257936 det betyder väl också att vi kan räkna med MoE modeller med många många fler experter - om vi kan sampla från flera vid körning. Spännande.
```
**Post 46. ShuGangYao (@ShuGangYao1) — 2132018202326843553 — Sun Dec 13 07:42:05 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 我从不关心 $ant claude 鬼叫什么，我只关心 qwen 35B-A3B 能干什么
```
**Post 47. Sanato (@VerdySylvain) — 2132028548844343669 — Sun Dec 13 08:23:11 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @grok I saw that is a GitHub issue for SGLang do you think their is the same issue for vLLM?
```
**Post 51. linhe (@LinheZ19192) — 2132083237929583008 — Sun Dec 13 12:00:30 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 最反直觉的是激活专家翻倍反而更快。说明原来瓶颈不在算力，在路由把 token 挤到少数专家上排队。3 行改动能涨 6 个多百分点，也提醒人：MoE 出厂的 top-k 未必是为你的硬件和任务调的，本地部署真值得自己扫一遍参数。
```
**Post 53. Andrew (@cheemsyyyyy) — 2132085917552882117 — Sun Dec 13 12:11:09 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 So 2x the KV cache growth from the Experts’ QSA attention?
Hmmm🤔  A dense 35B model paired with a 20B n-gram table would probably outperform it with comparable computation and more efficient KV growth for concurrent sessions
```
**Post 55. OOTDᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠᅠtrantran (@transmit010189) — 2132093928828752063 — Sun Dec 13 12:42:59 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 改叫A6B
```
**Post 57. daklakfoto (@daklakfoto) — 2132183210323034617 — Sun Dec 13 18:37:46 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @dad__vibes what do you think for Brilliance?
```
**Post 58. Robert Keyes (@Robert_of_Maine) — 2132227058524905719 — Sun Dec 13 21:32:00 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 I am doing this work as well, but in isolation. I'd like to join your online community but the only language I am competent in is English.
```
