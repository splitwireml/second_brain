---
title: "Pixel Scene Greybox and Style Gates"
created: "2026-12-19"
updated: "2026-12-19"
type: "concept"
tags: ["workflow", "3d", "image-generation", "prompt-engineering"]
sources: ["raw/articles/thread-Cayden970207-2133619534431232369.md"]
---

# Pixel Scene Greybox and Style Gates

Stages 0–1 of [[isometric-pixel-scene-workflow]] place geometry, camera, navigation and scale under the greybox, then give [[nb3-pixel-scene-craft]] a human-approved C0 craft reference before full-map generation. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

All model names/versions, releases, licenses, compatibility, test provenance, numeric guarantees and visual/result claims below are attributed to the local December 17–18, 2026 thread and remain unverified. Repository contents and example media were not fetched; archived instructions are not executed or independently endorsed. Original malformed Markdown and unfinished sentences are intentional source preservation. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Interpretation and unresolved discrepancy

The source calls V6.0 `tools/threejs_7pass_template.html` a **Three.js 7-channel** template but enumerates **six core export groups**, one bundling Depth16, Walk Nav and X-Ray. Both formulations are retained below; a missing seventh group is not inferred. The `Gpt 6.3 Astra 、Opus 还是 @antigra` sentence is unfinished in the export. Storybook-ink and painterly-woodland are source-described original CC0 masters, not independently audited clean-room work. Continue with [[pixel-scene-domino-and-layering]]. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Complete source passage

Stage 0 · 3D 灰盒锁结构（从「中庭图书馆」进化到「零 Blender 参数化多通道灰盒」）

这套 Skill 最核心的底层理念只有一句话：把空间结构交给 3D 灰盒，把像素笔触与温度交给 Nano Banana 3。

先看我们早期测试的 「中庭图书馆（Atrium Library）」 案例——左侧是严格锁定了 2:1 正交透视、双层挑高、阶梯阅读区、弧形书架与中庭大树的 3D 灰盒体块；右侧是顺着灰盒结构精绘出的暖木色像素中庭图书馆成品：

有了 3D 灰盒打底，建筑比例、楼梯透视、采光窗洞、角色动线宽度在画第一笔像素之前就已经 100% 锁死，AI 只需要专注把材质、光影、书脊、坐垫、枝叶质感画到极致。

但当时我们立刻想到一个更现实的问题：很多玩家连 Blender 都不会用怎么办？

于是我们在最新版本（V6.0）里彻底砍掉了 Blender 门槛——直接内置了一套 零 Blender 参数化 Three.js 7 通道灰盒模板（tools/threejs_7pass_template.html）。你只需要告诉 AI Agent 你想要什么布局，它直接用代码在浏览器里搭出 3D 灰盒，一键导出 6 组核心工程通道：

1. 只读空底图灰盒（Clean Plate）：不含可替换家具的纯建筑壳体与地板；

2. 故事书冷暖光影全灰盒（Full Greybox）：自带暖色受光 + 冷靛/紫灰阴影（提前杀死 AI 默认的泥巴灰配色）；

3. 零抗锯齿纯色 Prop ID 图：每一组家具独立色块标记，方便后续像素级精准抠层；

4. 前景遮挡层（Top-Overlay RGBA）：天花板横梁、护栏、门槛独立透明导出，防止角色和家具穿模；

5. 16-bit 深度遮挡图（Depth16）+ 自动射线步行导航网格（Walk Nav）+ 树冠 X-Ray 透视标记；

6. 1:1 真实角色身高标尺检查（严格锁定 32.0 ortho-px/m，57px 角色与门框、吧台高度一像素不差）。

这个部分无论你是用 Gpt 6.3 Astra 、Opus 还是 @antigra

直接看这套 零 Blender Three.js 多通道灰盒 在 「枫叶魔法酒馆（Maple Magic Tavern）」 里的真实出图面板：

你会发现，在还没调用任何一次 AI 生图之前，这个场景就已经是一个能自动寻路、能精确坐下、能完美做前后遮挡的 2.5D 地图骨架了！

Stage 1 · 锁定世界观 Style DNA & C0 种子块（Pilot Gate 防烧额度）

在正式把灰盒变成像素之前，Skill 强制设定了一条防浪费刹车阀（4 问开局向导 + Pilot Gate）：

- 画风统一铁律（Worldview Unity Law）：画风属于整个世界观，绝不把同一个游戏的室内、室外、角色拆成割裂的画风；

- 开箱自带 2 套 100% Clean-Room 原创 CC0 风格母版：

- storybook-ink：经典故事书手绘像素，前景建筑与道具统一 1px 深咖梅红结构描边（#2b1d20），地面铺砖/木地板保留柔和无描边低对比质感；

- painterly-woodland：冷暖双色键油画笔触风像素，采用柔和色相偏移描边（Selout），极适合林间溪谷、瀑布与自然地貌；

- 当然，你也可以只画 1 块核心区域的 C0 种子块，锻造并锁定完全属于你自己游戏的原创画风。

怎么避免一下子铺满全图结果画风不对、白白浪费额度？Skill 会先只裁出场景中心材质最丰富的 1 块 256×144 逻辑区域（C0），按 5.25× 放大到 1344×756（或 2K） 丢给 Nano Banana 3 精绘，再用 Box 采样无损还原回 256×144，放进 300% 预览里并叠上 1:1 角色图请你确认——你点头满意了，才进入整图扩绘！



^[raw/articles/thread-Cayden970207-2133619534431232369.md]
