---
title: "Browser Game Effort and Reproduction"
created: 2026-12-15
updated: 2026-12-15
type: concept
tags: [coding, workflow, 3d, web-development, evaluation]
sources: [raw/articles/thread-TokenGremlin-2132062028676112460.md]
---

# Browser Game Effort and Reproduction

## Reproduction contract, not a cost benchmark

This source-bounded supplement to [[playable-web-game-brief]] separates [[tokengremlin]]'s two-prompt, 1-hour-2-minute, 3.6%-of-$200-Pro claim from third-party reproduction and setup questions. Exact creator prompts and their requested several-hour refinement permission are in [[browser-racing-game-build-prompts]]. The thread contains no creator answer identifying the interface (Codex desktop vs ChatGPT), custom instructions, plugin/skill installation, reasoning effort, model settings, token count, logs, or a reproducible environment. No effort value is given. Questions are not evidence that any suggested interface or hidden instructions were used.

## Quota and geometry: specific corroboration with an unresolved cutoff

@zhushen12580 says they disassembled the 9.99MB file and found two cars with 112,946 and 112,498 triangles including 4 wheels, a single file, no observed external-asset links and physics stepping every 1/120 second. This is a reply author's claimed inspection, not this ingestion's measurement. They also question whether the second prompt, sent at local 0:08, falls within a usage screen reporting through December 13 at 00:00 UTC. The export has no reply resolving this timing issue and no timezone/usage ledger to settle it. Their https://t.co/085ZxpQU8f link remains unresolved. Do not convert the creator's 10 Blender projects into 10 cars; @torossorot's 10-cars/100K-triangles formulation is a question, not the creator's statement.

Other anecdotes are not interchangeable benchmarks: @UFO2002616 reports a 6.2 result described as 20 times worse after 6 hours and a whole week's quota; @yoshinoeater describes an incremental game for 4 players using 20% of a $100 Pro quota; @lockydify reports about 5 hours and over 50 prompts for one Blender car; @FabGeorjon reports a week using fable + opus + antigravity; @maxt3chno relays a Tibo slowdown story but claims Astra remains 2-3x faster than Opus. @muinoscaio reports client-code regressions and quotes an adversarial audit finding 4 regressions (2 P1, 2 P2, 0 P0). None evaluates this game under a matched protocol.

@WalterVoell proposes Sculta instead of Blender and claims 50% token/time savings; @0hmslice wonders about Higgsfield/Tripo. These are suggestions/speculation, not implementation dependencies. @InsikWeb3's 7.2usd and @PatrickFluke's $6-versus-over-$100 statements are commenters' monetary interpretations, not measured API cost. Percentage of a subscription quota does not establish marginal dollar spend or a reproducible price.

## What remains unanswered

Questions include traffic/pathfinding surviving the cyberpunk rewrite; mirror second-camera design and FPS loss at 0:11; real Blender execution versus synthetic geometry; small file size; code/GitHub/open-source release; editability and ownership in an engine; alpha-to-beta reliability versus UE/Unity; controller inputs; multiplayer/auto-racing and a hypothetical 10,000 players paying $10; Unreal integration; skills and polishing/UI work. The creator's root names Three.js/WebGPU but supplies no engine-export route, multiplayer architecture or scaling test. @nousageforyou's 2-day tasks representing 1/100th of a game, over 6 months of AI development versus 4 years previously, and @Le_Temps_Plie's 3h/3-agent Windows 11/3.5-inch-floppy anecdote are unrelated task reports, not controlled counterexamples. The full quoted bodies below retain original model/tool spelling and all numeric qualifications.

## Complete frozen post bodies

Bodies below are mechanically extracted, with author, original URL and date; URLs are identifiers, not retrieved evidence. Original spelling, internal newlines and trailing spaces are preserved. ^[raw/articles/thread-TokenGremlin-2132062028676112460.md]

### 15. Max (@maxt3chno) — Sun Dec 13 10:41:45 +0000 2026 — https://x.com/maxt3chno/status/2132063418928775442
```text
@TokenGremlin I saw that Tibo wrote they slowed Astra down, but the joke is it’s still 2-3x faster than Opus rn
```
### 28. Heithon (@UFO2002616) — Sun Dec 13 10:56:18 +0000 2026 — https://x.com/UFO2002616/status/2132067081864786372
```text
@TokenGremlin 上次我用6.2做了个比这个垃圾20倍的东西，花了6个小时和一整周的额度🥲
```
### 32. MindLated (@yoshinoeater) — Sun Dec 13 11:03:15 +0000 2026 — https://x.com/yoshinoeater/status/2132068828343337239
```text
@TokenGremlin The model is really crazy, it gave me an incremental game for a total of 4 players to play, and it cost me 20% with the $100 Pro quota.
```
### 33. Caio Muinos (@muinoscaio) — Sun Dec 13 11:08:00 +0000 2026 — https://x.com/muinoscaio/status/2132070026635079907
```text
Não sabia que vc era br kkk massa!
pra trabalhar no projeto do meu cliente aqui não deu certo, ele encheu de regressão.. tive que botar revisores e "A auditoria adversarial do diff do Astra 6.3 acabou de terminar e ainda bem que você cobrou essa revisão: ele encontrou 4 regressões reais escondidas que o Astra 6.3 colocou no código (2 P1 e 2 P2, 0 P0)"
```
### 44. Reimagin (@lockydify) — Sun Dec 13 11:41:29 +0000 2026 — https://x.com/lockydify/status/2132078450861338759
```text
@TokenGremlin Interesting, what did he use to model all those vehicles in 3D in that time? It took me about 5 hours just to make one decent car in Blender, along with more than 50 prompts.

Or have you used paid assets and models, with nothing having been modeled by ChatGPT? https://t.co/9r5lmXFynO
```
### 53. torross (@torossorot) — Sun Dec 13 12:17:15 +0000 2026 — https://x.com/torossorot/status/2132087450281410933
```text
@TokenGremlin Ok rookie question but how is the size ~10MB when you have 10 cars each with 100K triangles and I assume, many other assets too?
```
### 67. Walter Völl (@WalterVoell) — Sun Dec 13 13:10:53 +0000 2026 — https://x.com/WalterVoell/status/2132100948730257620
```text
@TokenGremlin Great Graphics, next time you should use Sculta instead of Blender. Will save you 50% token and time 👍
```
### 69. 我替你试了｜手动求真👁️ (@zhushen12580) — Sun Dec 13 13:34:21 +0000 2026 — https://x.com/zhushen12580/status/2132106856286011536
```text
@TokenGremlin 拆了你的 9.99MB 文件：两辆车分别 112,946 和 112,498 个三角形（含 4 个轮子），单文件、没见外链素材、物理每 1/120 秒一步，都对得上。想请你确认一处：额度页的 3.6% 写着统计到 UTC 13 日 0 点，你第二轮是当地 0:08 发的，它算在里面吗？逐项核对和截帧在首帖。
https://t.co/085ZxpQU8f
```
### 76. Shaer Alvy Aumi (@AlvyAumi) — Sun Dec 13 14:07:20 +0000 2026 — https://x.com/AlvyAumi/status/2132115156457107487
```text
@TokenGremlin Marvelous work! 1 thing to ask, What do u do/make with this pro plan? how do u manage the monthly cost?
```
### 82. FabG (@FabGeorjon) — Sun Dec 13 14:33:34 +0000 2026 — https://x.com/FabGeorjon/status/2132121756085154220
```text
@TokenGremlin it s insane man ! I need to get my hands on  6.3. I did this on fable + opus + antigravity over a week of work https://t.co/lHnNj1VQd5 if yours is really a few prompt, i am really impressed
```
### 112. Navarone (@3navarone3) — Sun Dec 13 16:22:16 +0000 2026 — https://x.com/3navarone3/status/2132149110690005022
```text
@TokenGremlin How much tokens? And what plan you have?
```
### 119. 0hmslice (@0hmslice) — Sun Dec 13 16:54:52 +0000 2026 — https://x.com/0hmslice/status/2132157317730721910
```text
@TokenGremlin Wow hard to believe it’s not using Higgsfield or Tripo or anything else. What happens to those companies when this gets even better lol
```
### 121. * (@Francis34720710) — Sun Dec 13 16:57:55 +0000 2026 — https://x.com/Francis34720710/status/2132158084164263958
```text
@TokenGremlin @grok cuánto tiempo hubiera tardado este proyecto si no existiera la ia?
```
### 184. dylan (@dylanfeltus) — Sun Dec 13 20:53:18 +0000 2026 — https://x.com/dylanfeltus/status/2132217318801617392
```text
@TokenGremlin it’s actually insane. building something with my son now. we got this from one prompt:
```
### 198. @theincredibleaf (@theincredibleaf) — Sun Dec 13 22:06:33 +0000 2026 — https://x.com/theincredibleaf/status/2132235754390614306
```text
@TokenGremlin Open AI at the moment must be burning money. Its like they're just..."Fuck it, just give the users insane token limits and let them go crazy in building". We should all enjoy this moment whilst it lasts.
```
### 205. Ubbe Ragnarsson (@UbbeRagnarFils) — Sun Dec 13 22:50:42 +0000 2026 — https://x.com/UbbeRagnarFils/status/2132246863721934929
```text
@TokenGremlin So this is what paid models can make ?
Because free one cannot create more than boxes in Blender..
```
### 218. Gary Song (@xkl4z) — Sun Dec 13 23:51:11 +0000 2026 — https://x.com/xkl4z/status/2132262085232832833
```text
@TokenGremlin "Take as much time as necessary, even several hours" Ok brb gonna try "even several years" and see what happens
```
### 232. Gustavo Moreno (@Shimazaki_D) — Mon Dec 14 02:51:03 +0000 2026 — https://x.com/Shimazaki_D/status/2132307350832758828
```text
@TokenGremlin Why to lie so hard?, the quantilty of tokens to do this, would be so astronomical thay you would end without a house way before a game came to this video´s results. Stop licking the Ai boots, AI bro!
```
### 242. First Last (@nousageforyou) — Mon Dec 14 04:29:24 +0000 2026 — https://x.com/nousageforyou/status/2132332100116189198
```text
@TokenGremlin I making games with goals that are taking 2 days to complete and that’s 1/100th of the actual game I’m confused on what you guys are doing to get a game in 1 hour ? I’m assuming it’s hollow and shit? All my games take over 6 months with full ai, compared to the 4 years it use too
```
### 255. Insik (@InsikWeb3) — Mon Dec 14 06:00:51 +0000 2026 — https://x.com/InsikWeb3/status/2132355113960526241
```text
@TokenGremlin for only 7.2usd you can be a game developer heheh
```
### 260. Business Weekly (@BWAfrica) — Mon Dec 14 06:51:46 +0000 2026 — https://x.com/BWAfrica/status/2132367927362117680
```text
@TokenGremlin @grok briefly, how is this possible technically, go.
```
### 271. 𝔩𝔢 𝔱𝔢𝔪𝔭𝔰 𝔭𝔩𝔦𝔢́ ✠ (@Le_Temps_Plie) — Mon Dec 14 07:40:23 +0000 2026 — https://x.com/Le_Temps_Plie/status/2132380162410889613
```text
@TokenGremlin Et moi j'ai passer 3h avec 3 agents ia open ai pour qu'ils trouvent une solution car Windows 11 ne reconnais pas l'insertion d'une disquette 3.5"...💀💀💀
```
### 289. FELINO (@Felino316) — Mon Dec 14 10:50:01 +0000 2026 — https://x.com/Felino316/status/2132427885919297929
```text
@TokenGremlin @grok ChatGPT Astra 6.3 hace estos videos ?
```
### 293. OwenXu (@LaLalaBlue6) — Mon Dec 14 13:43:17 +0000 2026 — https://x.com/LaLalaBlue6/status/2132471489228325194
```text
@TokenGremlin 6.3 is so so so so better than 6.2.. 6.2 can not do this...
```
### 308. Patrick Fluke (@PatrickFluke) — Mon Dec 14 19:01:48 +0000 2026 — https://x.com/PatrickFluke/status/2132551649424035978
```text
@TokenGremlin Game cost you $6 and they want over $100 for a AAA… I smell an industry in collapse.
```
### 12. Gordon (@vivigft5) — Sun Dec 13 10:40:33 +0000 2026 — https://x.com/vivigft5/status/2132063115781283942
```text
@TokenGremlin 9.99MB？我还以为至少要几百兆呢……
```
### 16. AI Pilled (@xAIpilled) — Sun Dec 13 10:42:12 +0000 2026 — https://x.com/xAIpilled/status/2132063533840150808
```text
@TokenGremlin GPT-6.3 Astra is on another level honestly
```
### 42. Andy Lucas (@andylucasak) — Sun Dec 13 11:36:51 +0000 2026 — https://x.com/andylucasak/status/2132077283993354297
```text
@TokenGremlin 9.99 MB for the whole game and even the driver's arms follow the steering wheel. That detail got me.
```
### 54. 搞薯条AI (@xuy1220) — Sun Dec 13 12:18:25 +0000 2026 — https://x.com/xuy1220/status/2132087746571473280
```text
@TokenGremlin 62分钟一个游戏 这速度离谱
```
### 87. AI Project Ideas · Prompts for Claude & ChatGPT (@AIProjectIdeas) — Sun Dec 13 14:54:34 +0000 2026 — https://x.com/AIProjectIdeas/status/2132127043785503078
```text
@TokenGremlin Wow. Only 2 prompts? You are breaking limits. This is impressive
```
### 159. Andrea powan (@AndreaPowan) — Sun Dec 13 19:14:55 +0000 2026 — https://x.com/AndreaPowan/status/2132192561032724937
```text
@TokenGremlin 10 MB?!? that's crazy. 🤯
```
### 189. Kekzploit (@kekzploit) — Sun Dec 13 21:25:03 +0000 2026 — https://x.com/kekzploit/status/2132225308614951142
```text
@TokenGremlin now somebody else do the 2 prompts bask in the bs
```
### 207. DJ🍎NY (@DJNYified) — Sun Dec 13 22:55:42 +0000 2026 — https://x.com/DJNYified/status/2132248124907307393
```text
@TokenGremlin Add a clone of Bowieknife99 and you're golden.
```
### 219. 诺亚Noah (@Noahmving) — Mon Dec 14 00:11:24 +0000 2026 — https://x.com/Noahmving/status/2132267175377551818
```text
@TokenGremlin 2 prompts and an open world racing game in an hour is wild
```
### 231. Glenn Sonna (@GlennSonna) — Mon Dec 14 02:38:33 +0000 2026 — https://x.com/GlennSonna/status/2132304205134307571
```text
@TokenGremlin Amazing! Put it on https://t.co/bN5b3kKmYh so we can try
```
### 250. UltraSwain (@ultraswain) — Mon Dec 14 05:29:14 +0000 2026 — https://x.com/ultraswain/status/2132347158389207123
```text
@TokenGremlin I am blown away that this is less that 10 MB. It makese no sense.
```
### 264. ANTI-OTÁRIO (@VTT40028922) — Mon Dec 14 07:15:54 +0000 2026 — https://x.com/VTT40028922/status/2132374003733901733
```text
@TokenGremlin Cria um canal no YouTube e faz isso que tu faz aqui, usa esse títulos tipo, "usei 2 promots e fiz um jogo completo com ia"
```
