---
title: 3D Studio Timeboxes, Director Notes and Critic
created: '2026-12-19'
updated: 2026-12-20
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md, raw/articles/thread-Jackmudr-2134188507887173799.md]
---

# 3D Studio Timeboxes, Director Notes and Critic

A wall-clock deadline and two human checkpoints bound the proposed loop; independent critic output describes visible failures rather than writing renderer code. Source examples span three hours/six critique rounds, five hours/nearly twenty rounds, seven-hour villages and a just-over-three-hour/five-iteration/eighteen-mechanic runner. Sixty-eight prompts over twenty-three hours with two restarts is explicitly not one-shot success.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 05. Set a 3-hour clock in Persistent mode and steer with director notes

Astra is the first model that paces itself to the time you give it. Tibo, who runs Codex at OpenAI, said it on launch day.

[Embedded Tweet: https://x.com/i/status/2131634402371518654]

Put the time budget in the last line of the brief. @teddyaisi's Kowloon catwalk ended with:

```python
Critique every pass harshly for anything that gives away CG, and keep
improving until it looks filmed on a modern cinema camera. Deliver the
final 4K video in 3 hours, and push visual quality as high as you possibly
can inside that window.
```

With 3 hours it ran six full critique rounds before the final render. With 5 hours on the Bangkok canal it ran nearly twenty.

Longer clocks buy detail you can see. @EHuanglu's anime village took 7 hours, and @LexnLin's close-ups show the payoff: the small stuff holds up when the camera gets close.

[Embedded Tweet: https://x.com/i/status/2132033447434895560]

[Embedded Tweet: https://x.com/i/status/2131793126889271687]

> What a real 3-hour Persistent run looks like:

> Check in twice, not constantly:

- 15–20 minutes in: open the local link, check the blockout framing before shaders get heavy

- right before the final export: scrub close-up stills at 4K

Plain director notes beat technical instructions. These are real steers from @Dimillian and @teddyaisi:

```python
Keep the camera and exposure fixed. Change the sunlit floor from blue to
red and recompute the bounced light. Show me the shaded wall with the floor
out of frame.

Can we make it feel more visceral, like I'm actually wearing a body cam?
Give the lens a slight curve at the edges, with slightly colder, more
exaggerated colors.

Run one more pass. The stone columns still aren't good enough and the
material feels fake. Do a dedicated refinement pass targeting every stone
pier in the cathedral.
```

[Embedded Tweet: https://x.com/i/status/2132153148768985162]

@n1stal's warning after his launch-video remake: be vague and super ambitious, but ask for frequent updates, because Astra can go a long way in a direction you don't like.

> Add a second model as the critic:

@oguzsai built a 3D endless runner in just over 3 hours: 5 iterations, 18 mechanics. Gemini played the build and spotted issues, Astra fixed them.

[Embedded Tweet: https://x.com/i/status/2132331944327156138]

```python
(Gemini 4 Neon, attach a screen recording of the build)
You are a harsh playtester and cinematographer. Watch this 60-second
capture. List the 10 things that most break the illusion, in order of how
much they hurt. For each: timestamp, what you see, what a real camera or
real place would show instead. No code, no shader names.
```

Paste the list back into the running Astra thread as a steer. Honest limit: @earthtojake's swing game was "not one shot". 68 prompts over 23 hours, and they started from scratch twice.

[Embedded Tweet: https://x.com/i/status/2131870709098107222]

---

## Chinese secondary summary — December 19, 2026

[[jackmudr]] summarizes [[0xmovez]]’s already-ingested course, not a second recovered tutorial or independently reproduced experiment. The complete Chinese root below preserves all four numbered sections, the install/initialization suggestion and every numerical claim. Jack’s “作者测试了5个小时” is secondary attribution: Movez’s example is the five-hour Bangkok run associated with Teddy, not proof of Jack or Movez personally running a new test. The creator’s setup suggestion is not an inspected installation procedure. ^[raw/articles/thread-Jackmudr-2134188507887173799.md] ^[raw/articles/thread-0xMovez-2133949526553567667.md]

The proposed contract is tool selection → Codex Persistent Mode with Playwright/FFmpeg → build/render/screenshot/code correction/rerender, optionally Gemini as art director; fal images/textures, Higgsfield video/visual references and Tripo rigged characters are supplier roles integrated by Astra. This abbreviated allocation does not replace the primary course’s additional Higgsfield mesh handoff. [[3d-studio-engine-selection-and-first-evening]] records quota, agent-count and authorship tensions; [[3d-studio-creator-clarifications-and-critical-replies]] preserves Jack’s material/lighting clarification and independent playtest/skeptical replies. No model/version/quality claim, command, installation, linked artifact or achieved output was verified. ^[raw/articles/thread-Jackmudr-2134188507887173799.md]

### Complete literal root — Jack (@Jackmudr), post 1

```text
为什么别人用GPT-6.3 Astra能做出接近3A游戏画质的3D场景，你用它做出来的东西却还是一股廉价网页游戏的味道？

Movez最近连续测试了30多个3D项目，把整套制作流程、工具配置和12套可直接使用的提示词全部公开了。

这篇文章有几个非常值得学习的地方。

01. 不要什么东西都让AI用Three.js写

根据不同需求选择工具：

▪️ Three.js + WebGPU：网页3D游戏、交互场景。

▪️ Blender 5.2 + MCP：复杂建模、角色骨骼、真实光影。

▪️ Unreal Engine 5.9 + MCP：开放世界、高画质游戏。

▪️ C++ / Metal：自定义渲染器、电影级画面。

02. 让AI自己看画面、找问题、反复修改

通过Codex的Persistent Mode，配合Playwright和FFmpeg，让Astra不断执行：

制作场景 → 渲染画面 → 截图检查 → 修改代码 → 重新渲染。

作者测试了5个小时，AI进行了近20轮自我检查和修改。

甚至可以让Gemini充当美术总监，专门给Astra挑毛病。

03. 不要让Astra从零手搓所有素材

通过MCP接入其他AI工具：

▪️ fal：生成图片和纹理素材。

▪️ Higgsfield：提供视频和视觉参考。

▪️ Tripo：生成带骨骼绑定的3D角色。

最后由Astra负责整合。

04. 实际消耗了多少额度？

作者只用了两轮提示词，耗时62分钟，就做出了一个9.99MB的赛车城市场景，消耗了100美元订阅套餐3.6%的额度。

另一个虚幻引擎项目连续开发4天，几乎耗尽了200美元套餐的周额度。

整篇文章包含9个实操步骤、12套提示词、7个子Agent的分工方案，以及一套两小时入门工作流。

最近看到那么多人用Astra做出画质离谱的游戏，一直想知道他们到底是怎么配置开发环境的。

想用AI做3D游戏、数字人或者电影级动画的兄弟，这篇教程值得认真研究一下。

英语不好也完全不用担心，直接把整篇文章丢给AI，让它用中文拆解教程，再根据你的电脑配置和项目需求，生成一套适合自己的实操方案。

甚至连环境搭建、工具安装和项目初始化，都可以直接交给Codex去执行，没必要自己抱着英文教程一步步啃。
```
