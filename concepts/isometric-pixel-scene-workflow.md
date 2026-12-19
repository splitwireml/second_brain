---
title: "Isometric Pixel Scene Workflow"
created: "2026-12-19"
updated: "2026-12-19"
type: "concept"
tags: ["workflow", "skills", "image-generation", "3d", "design"]
sources: ["raw/articles/thread-Cayden970207-2133619534431232369.md"]
---

# Isometric Pixel Scene Workflow

A structural-first workflow separates stable geometry and gameplay masks from generated pixel texture: greybox → style/pilot approval → high-overlap tiled refinement → immutable background and editable furniture → character, water and engine handoff. This synthesis is specific to [[cayden970207]]’s [[nb3-pixel-scene-craft]], not the procedural cinematics method in [[procedural-3d-render-inspect-loop]]. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

All model names/versions, releases, licenses, compatibility, test provenance, numeric guarantees and visual/result claims below are attributed to the local December 17–18, 2026 thread and remain unverified. Repository contents and example media were not fetched; archived instructions are not executed or independently endorsed. Original malformed Markdown and unfinished sentences are intentional source preservation. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Stage map and evidence

- **Stage 0–1:** [[pixel-scene-greybox-and-style]] — V6.0 Three.js export groups, exact scale and C0 pilot gating.
- **Stage 2–4:** [[pixel-scene-domino-and-layering]] — V5.1/V5.2 stitching, read-only Clean Plate, characters/water/assets and engine targets.
- **Delivery:** [[pixel-scene-delivery-and-installation]] — Pixel Valley dual-camera example, exact installation, Modes A/B/C, [[pixel-barista]] module catalog and limitations.
- **Quality:** [[pixel-scene-quality-and-feedback]] — creator tuning/palette answers, artist/quality comparisons and unresolved technical objections.

The 7-pass/6-group mismatch is a source inconsistency, not silently repaired. The author’s zero-pixel-damage, 0.000px alignment, clean-room/public-domain and automated output claims are not verified measurements. No image, repository, model release or engine artifact was inspected. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Complete source passage

我开源了一套等距像素场景 Skill：零美术基础，人人都能用 Nano Banana 3 造出精致像素世界！

如果你像我一样，从小就迷恋复古精致的 2D 等距像素世界——阳光洒进木质中庭图书馆、海风吹过窗外的黑胶咖啡厅、森林深处亮着暖灯的魔法酒馆、溪水与瀑布流淌的林间小桥，甚至是一整条熙熙攘攘的海滨像素商业街——但自己又不是专业美术，拿不起像素笔从零点出一整张大地图，那今天我想把最近打磨了很久的一套开源 Agent Skill 分享给你。

- 本篇等距像素场景 Skill 仓库（nb3-pixel-scene-craft）：[https://github.com/cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft)

- ☕ Pixel Barista 像素 Skill 总合集（按场景分类收录全套开源 Skill）：[https://github.com/cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista)

- 开源协议：原创风格母版与资产 CC0-1.0（公有领域，免费可商用） + 全部工具脚本与文档 MIT

- 兼容平台：Antigravity / Claude Code / Cursor / Codex，同时支持 自动 API 调用 与 零 API 网页接力（配合 Gemini / Google Flow 网页即可跑通）

- 整个Skill 的测试均由 [@antigravity](https://x.com/antigravity) [@GeminiApp](https://x.com/GeminiApp) 完成 ！

## 写在前面：两个我想认真强调的立场

在拆解整套技术流程之前，有两件事我想先非常坦诚地说在最前面：

第一，这套 Skill 目前一定是不完美的，但它真的能圆一个普通像素爱好者的梦。
它不是什么“点一下按钮就 100% 自动出 3A 级大作”的魔法盒。实际跑图时依然会遇到抽卡波动、细节微调、复杂结构需要反复检查的时候。但对于像我这样深深热爱像素风、却没有手绘能力从零画出一整套像素场景的玩家来说，借助 AI 和 Nano Banana 3 [@NanoBanana](https://x.com/NanoBanana) 的能力，再配上一套靠谱的工程管线，我们终于第一次有机会亲手把自己脑海里的像素小镇、咖啡厅、图书馆真正“造”出来，甚至让角色走进去坐下喝杯咖啡。

第二，这不是“AI 很强大，要取代人类画师”——人类画师依然是游戏的灵魂。
我想非常郑重地强调：做这套工具，绝不是为了吹嘘 AI 可以替代专业美术。恰恰相反，在反复推敲像素画的每一处细节时，我越发强烈地感受到——人类画师依然、也永远是游戏的灵魂。真正决定一个游戏世界动不动人的审美、叙事温度、色彩克制、一草一木的生命力，全部源自优秀人类创作者的积淀。我们能做的，只是沿着他们的脚步去学习、去拆解。事实上，在设计这套 Skill 的整个过程中，我们也大量研读和借鉴了众多极其优秀的像素艺术作品的画风与工艺（例如经典的 2:1 等距手绘像素、1px 暖色结构描边、3–4 阶硬色块聚类、地面去描边留白、前景遮挡分层），一点点推敲、踩坑、验证，才总结出今天这套工作流。

## 一、为什么直接让 AI 生像素场景一定会翻车？

如果你试过直接把一段 Prompt 丢进 AI 生图工具让它画“精致的 2:1 等距像素咖啡厅/小镇”，大概率会踩到这 4 个死坑：

1. 满屏糊边「像素汤（Pixel Soup）」：一次性在一张 1344×756 的画布里硬塞整个 640×360 甚至 960×540 的大场景，每个逻辑像素只分到 1.4×～2.1× 的真实像素，AI 会立刻退化成带喷枪雾气、抗锯齿糊边、体积光泛滥的“伪像素画”；

2. 结构与透视全凭运气：AI 画出来的墙体歪斜、楼梯踏步比例混乱、家具大小和角色身高对不上，远看还行，角色一放进去立刻穿帮；

3. 只是一张“死图”，放进引擎没法玩：没有可走区域（Walk Nav）、没有 2.5D 深度遮挡（角色走不到桌子后面、钻不进树冠底下）、没有可交互座位坐标；

4. 越改越糊：想换掉咖啡厅里的一张桌子或一棵树，把整张图重新喂回 AI 修改，改两轮之后整张地板纹理和建筑边缘全糊成一片。

为了把这 4 个死坑一个个填平，我们把整套生产流程拆成了 5 个清晰、可控、可验证的工程阶段。下面结合我们一路测试下来的真实案例（中庭图书馆、零 Blender 3D 灰盒、枫叶魔法酒馆、海边黑胶咖啡厅、晨光瀑布），一步步带你走完整个概念和用法。

## 二、核心流程拆解：从「3D 灰盒」到「2.5D 可玩像素世界」



^[raw/articles/thread-Cayden970207-2133619534431232369.md]
