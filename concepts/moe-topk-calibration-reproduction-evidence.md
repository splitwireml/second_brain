---
title: "MoE Top-k Calibration: Reproduction Evidence"
created: 2026-12-14
updated: 2026-12-14
type: concept
tags: [llm, moe, inference, evaluation, benchmark, quantization, cuda, consumer-gpu]
sources: [raw/articles/thread-lxd87257936-2131695511816298567.md]
related_entity: [[lxd87257936]]
contradictions: [moe-topk-norm-calibration]
---

# MoE Top-k Calibration: Reproduction Evidence

## Findings and conflicting reports

Supplement to [[moe-topk-norm-calibration]]; [[moe-topk-calibration-routing-evidence]] retains the root, math correction and compatibility questions. [[lxd87257936]] is the secondary source author, not the named implementer. Results remain reports from the frozen December 12–13, 2026 local thread, not independent execution. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

- **Positive anecdote (post 11):** T. D. I reports a custom Basalt setup on the Spark, a trivial change to its k=8 limit, and 2x–3x performance from fewer output tokens on hard problems. No timings, tasks, settings or implementation artifacts accompany it. Their earlier hard-coding/Q4 quality interest is motivation, not a quality measurement. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Null/negative reports:** Leonardo Danger says no benefit reproduced; Laurent Nunenthal reports slower behavior without result improvement on a version using nonlinear quantization. dididi predicts excessive caution/poor usability; hao dong asks whether six-point improvement is stable/reproducible. These observations and predictions do not establish the cause of a discrepancy. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Sanurai implementation (post 52):** Basalt CUDA inference engine; RTX 5090; Qwen4-35B-A3B NVFP4, Swift and Swift Abliterated; K16 + Eq. 4 (`token_alpha`); original top-8 coefficients preserved, experts 9–16 added, shared expert untouched. They also tested calibrated K12 and plain K16, numerically validated routing math, and fixed a CUDA synchronization issue. These are commenter-reported validation steps, not an independently reviewed patch. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

| Reported original-Qwen4 configuration | Mean LiveBench Coding score |
|---|---|
| K8 | 70.9 |
| K12 + Eq. 4 | 68.8 |
| Plain K16 | 68.4 |
| K16 + Eq. 4 | 68.0 |

Sanurai specifies 15 LiveBench Coding runs, 128 tasks each, `xhigh`, temperature 0.6. The paragraph reports the table for original Qwen4, not separate aggregate scores for Swift/Swift Abliterated, and does not establish a per-configuration run allocation. Some configurations used fewer tokens, but they found no consistent quality or end-to-end performance advantage. Basalt implementation, quantization, speculative decoding and benchmark methodology remain unresolved explanations. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

- **Effort/timing reply (post 31, full original below):** at xhigh, k16 scored worse than k8 despite 11 versus 19 minutes; at high, scores were similar, k16 took 10 minutes, five fewer than k8. The reply gives no named benchmark, model variant or generation protocol; it cannot be merged into Sanurai's LiveBench comparison or treated as Eq. 4 verification. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Necessarily long outputs:** winner objects that when the required answer must be long, output shortening cannot offset doubled expert compute; the author explicitly agrees (“是的”, post 44). This bounds rather than guarantees the root's runtime claim. Task-completion time, single-stream tokens/sec and large-batch serving throughput are distinct; the separate AgentSparko thread's throughput objection supplies no benchmark-matched validation here. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
- **Evidence boundary:** fewer tokens alone is not better task quality or higher independent throughput. No original research artifact, full evaluation protocol, runnable patch, quantization/speculative-decoding control or linked media was inspected; all claims and tensions remain attributed. Remaining reactions, bare links, political/market rhetoric and bot mentions below are archival context, not corroboration. No source commands were executed. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

## Mechanically retained replication, workload-limit and other reply posts

Original post numbers/IDs/dates are retained; complementary bodies are in [[moe-topk-calibration-routing-evidence]]. ^[raw/articles/thread-lxd87257936-2131695511816298567.md]

**Post 3. hao dong (@hao911519) — 2131723296064581759 — Sat Dec 12 12:10:13 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 我看这种三行代码最心动，也最怕复现不了。真能稳定涨六个点，开源圈这手术刀比大厂还利。
```
**Post 5. dididi (@dididiwjws) — 2131730220462092429 — Sat Dec 12 12:37:44 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 理论上这种会过度谨慎 实用的体感会残废
```
**Post 8. T. D. I (@TDI782476773395) — 2131745576710717734 — Sat Dec 12 13:38:46 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Thanks for posting this. Very clever! I care less about the speed up and more about the ability to solve harder problems. Q4 isn't great at hard coding. If using more experts can improve on that, it would be a real advance.
```
**Post 11. T. D. I (@TDI782476773395) — 2131763631821869094 — Sat Dec 12 14:50:30 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 I just implemented this on my custom Basalt setup on the Spark and it's even better than your numbers say. We're getting a 2x-3x performance boost by reducing output tokens on hard problems. We had to tweak Basalt, it limits to k=8, but that was trivial.
Thanks! This is huge!
```
**Post 15. Leonardo Danger (@300aacblackout) — 2131771212720468320 — Sat Dec 12 15:20:38 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 I just tested this and was not able to reproduce a benefit. https://t.co/etOqhssAs7
```
**Post 16. Skippy (@allig8or_dundee) — 2131771713566179713 — Sat Dec 12 15:22:37 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @bot add this
```
**Post 17. Void (@Rindzay3210) — 2131773977085309282 — Sat Dec 12 15:31:37 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Ничего не понятно, но очень интересно
```
**Post 18. Jean-Paul Tres (@JPTres) — 2131774003983610151 — Sat Dec 12 15:31:43 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Nice, I figured out some surgery stuff too. We have fable at home lol wild times
```
**Post 20. PengX (@lipiisme) — 2131775762445586575 — Sat Dec 12 15:38:42 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 这个挺有趣
```
**Post 21. Jaro (@jaro3th) — 2131780411047268759 — Sat Dec 12 15:57:11 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Qwen 4 is amazing and fast
```
**Post 23. OB_Gods (@PUBG_OB_Gods) — 2131781644243923398 — Sat Dec 12 16:02:05 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 那么代价是什么🐶
```
**Post 29. Laurent Nunenthal 🍉🔻 🥕🥕🥕 (@Nunenthal) — 2131836494080069973 — Sat Dec 12 19:40:02 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 J'ai fait des essais, et ça se comporte comme attendu, plus lent et sans amélioration de résultat, bon j'ai testé sur une version avec quantification non linéaire à voir.
```
**Post 31. lwfhiwnjrp (@HuaJi75687) — 2131848368519516162 — Sat Dec 12 20:27:13 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 试了在编程题目下不太行，xhigh思考等级下对k16无效且评分不如k8，虽然k16用时11分比k8的19分明显短了许多。思考等级high情况下，分数差不多，用时10分比k8少5分。
```
**Post 32. theMadDeFientist (@MadDeFientist) — 2131851938497179916 — Sat Dec 12 20:41:24 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @bot let’s discuss this
```
**Post 33. 𝙸𝙹𝚆🐢 (@IJW121) — 2131857713378279823 — Sat Dec 12 21:04:21 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Dario is not pleased with this. He just sent 2 more million to lawmakers
```
**Post 34. m-check1B (@m_check1B) — 2131860915351924737 — Sat Dec 12 21:17:04 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 https://t.co/bifxX5Cn10
```
**Post 35. u̶n̵c̸o̴3̷ (@unco3) — 2131866974208847982 — Sat Dec 12 21:41:09 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 https://t.co/WjGokv2UTH
```
**Post 37. PJGV (@PJGV) — 2131901532433957179 — Sat Dec 12 23:58:28 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Ya es hora de incrementar aún más la densidad de inteligencia. Eso debería ser el nuevo objetivo 🎯 de los modelos abiertos 🙂
```
**Post 39. Jack｜全球宏观 (@jack1191484) — 2131916233733980414 — Sun Dec 13 00:56:53 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 TOKEN 这回调来得突然。这波我更怕流动性，不怕价格。
```
**Post 40. Demetre Minchev (@DemetreMinchev) — 2131922967747842446 — Sun Dec 13 01:23:39 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @Da7_Tech
```
**Post 42. 霜降 (@YanzhuT95936) — 2131956764379922910 — Sun Dec 13 03:37:57 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 三行代码就能涨六个百分点？太离谱了
```
**Post 43. winner (@danny0dong) — 2131981721432375624 — Sun Dec 13 05:17:07 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 省下的时间全靠输出变短，碰上本来就得写长的任务，翻倍的专家计算就省不掉了。
```
**Post 44. lxd李先生 (@lxd87257936) — 2131988972394213511 — Sun Dec 13 05:45:56 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@danny0dong 是的
```
**Post 48. NEO GEO 🇲🇽 (@resistencia8178) — 2132045665836630164 — Sun Dec 13 09:31:12 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 fuck it we are going lunatic
```
**Post 49. Vincenzo Agrillo (@VAgrillo) — 2132059460881535212 — Sun Dec 13 10:26:01 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 https://t.co/HOxYo70Iff
```
**Post 50. Charley Takaya 🇺🇸 💯🎯 (@CharleyTakaya) — 2132072952782803332 — Sun Dec 13 11:19:38 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 Secure tweaks also

Build.smaller
Faster
Smarter
Cleaner
```
**Post 52. Sanurai (@TricolorSamurai) — 2132084144905609294 — Sun Dec 13 12:04:07 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
We implemented K16 + Eq. 4 (`token_alpha`) in Basalt’s CUDA inference engine and tested it on an RTX 5090 using Qwen4-35B-A3B NVFP4, Swift, and Swift Abliterated. We preserved the original top-8 routing coefficients, added experts 9–16, and left the shared expert untouched. We also tested K12 with calibration and K16 without calibration, validated the routing math numerically, and fixed a CUDA synchronization issue along the way.

Unfortunately, we haven’t been able to reproduce the reported gains. Across 15 LiveBench Coding runs (128 tasks each, `xhigh`, temperature 0.6), the original Qwen4 averaged 70.9 with K8, while our corrected implementation scored 68.8 with K12 + Eq. 4, 68.4 with plain K16, and 68.0 with K16 + Eq. 4. Some configurations reduced token consumption, but we haven’t found a consistent quality or end-to-end performance advantage so far. We’re still investigating whether the discrepancy comes from Basalt’s inference implementation, quantization, speculative decoding, or differences in benchmark methodology.
```
**Post 54. Bug Bounty (@bounty50657) — 2132089602626212333 — Sun Dec 13 12:25:48 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 @grok explain to me how a kid will understand
```
**Post 56. 加密哥哥 (@GrokHackers) — 2132112513278091691 — Sun Dec 13 13:56:50 +0000 2026** ^[raw/articles/thread-lxd87257936-2131695511816298567.md]
```text
@lxd87257936 三行代码把 68.6% 拉到 74.8%，没重新训练。
默认配置里，本来就有容量没被用上。
开源真正的优势，是有人敢把参数拧到不该拧的位置。
```
