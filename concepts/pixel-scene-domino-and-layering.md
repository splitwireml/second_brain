---
title: "Pixel Scene Domino Refinement and Immutable Layers"
created: "2026-12-19"
updated: "2026-12-19"
type: "concept"
tags: ["workflow", "image-generation", "image-processing", "rendering"]
sources: ["raw/articles/thread-Cayden970207-2133619534431232369.md"]
---

# Pixel Scene Domino Refinement and Immutable Layers

Stages 2–4 of [[isometric-pixel-scene-workflow]] separate tiled generation and seam repair from a SHA-256-locked Clean Plate plus binary-alpha furniture overlays. [[nb3-pixel-scene-craft]] then describes character-style transfer, masked stepped water and engine import targets. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

All model names/versions, releases, licenses, compatibility, test provenance, numeric guarantees and visual/result claims below are attributed to the local December 17–18, 2026 thread and remain unverified. Repository contents and example media were not fetched; archived instructions are not executed or independently endorsed. Original malformed Markdown and unfinished sentences are intentional source preservation. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

The checksum is a source-described integrity check for the background file. No source scripts were run and none are provided in the local export. V5.1 DP restitch and V5.2 seam bridging are preserved as versioned source claims; masking/perfect-alignment/zero-damage guarantees have not been tested. Asset totals and category breakdowns are retained as stated without filling unlisted categories. [[pixel-scene-delivery-and-installation]] retains production modes and [[pixel-scene-quality-and-feedback]] the unresolved binary-transparency objection. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Complete source passage

Stage 2 · 5.25× 多米诺高重叠扩图 + V5.2 跨缝桥接（彻底消灭模糊与拼缝）

这是整个 Skill 最硬核的工程部分：

1. 拒绝一次性 1.4× 糊图，全程锁死 5.25× 真像素块格：无论是 640×360（9 块）、960×540（25 块）还是 1920×1280 多屏大地图，脚本 domino_v52.py 都会从已经锁死的 C0 种子块出发，像多米诺骨牌一样螺旋向外切片，每一块都放大到 5.25× 送给 Nano Banana 3 精绘；并且后续所有瓦片只拿你自己锁定的 C0 当工艺参考（Craft Twin），确保整张大地图从左到右像同一位画师一气呵成。

2. 自动像素对齐 + V5.1 DP 最小代价裁缝 + V5.2 跨缝桥接：实测中我们发现了一个很隐蔽的坑——哪怕相邻瓦片像素位移为 (0, 0)、平均色差小于 2.5，模型画到画框最外圈 12px 时仍可能发生轻微压缩，拼起来后在放大镜下会出现一条笔直拼缝。于是我们在 V5.2 里补齐了三把手术刀：12px 边缘腐蚀保护（--erode-margin 12）、V5.1 动态规划最小代价裁缝（DP Restitch）、以及 V5.2 局部 32px 直线拼缝扫描 + 跨缝桥接（Seam-Bridge），自动抓出任何直线边界突变并局部一刀抹平，全图其余像素纹丝不动！

直接看我们在户外林间溪谷场景 「晨光瀑布（Morning Cascade）」 里的实测成果，以及 400% 显微镜下 V5.2 跨缝桥接把一条隐蔽横缝彻底抹平的前后对比：

Stage 3 · 只读 Clean Plate + 5.25× 无损可替换家具层（枫叶魔法酒馆 & 海边黑胶咖啡厅实测）

解决了“画得精”和“拼得无缝”，怎么解决“改家具不毁地板”？我们的工程答案是：只读底图（Read-Only Master） + 无损二值透明补丁层！

在 「枫叶魔法酒馆」 里，我们先用 25 块 5.25× 多米诺瓦片拼出一张 100% 不含可替换家具的空底图（Clean Plate），算好 SHA-256 校验码后直接设为文件级只读锁定——以后无论你想把中间的长桌换成炼金坩埚、还是把吧台换成节日主题，都只需要在对应局部做 5.25× 家具层精绘并按严格二值透明通道（alpha ∈ {0, 255}）叠上去，底图地板、地毯、魔法阵 0 像素损伤！

另一组超大规模的室内外实测，是我们做的 「海边黑胶咖啡厅（Coastal Vinyl Cafe）」（1920×1280 多屏分辨率）。除了完整铺开黑胶唱片墙、中庭斜倚樱花树、下沉式沙发区、弧形甜品吧台与二楼舷窗夹层，我们还用这套无损分层架构把全部家具和吧台升级到了 5.25× 统一锐度，直接丢进 HTML5 引擎里做成了可自由漫步、坐下聊天、听黑胶音乐的 2.5D 实机场景：

Stage 4 · 角色画风融合 + 步进像素水体 + 104 件统一世界观 CC0 资产库

*再此谢谢土豆姐 [@poteto](https://x.com/poteto) 的角色入境客串哈哈哈

地图做好了，最后一步是让整个世界真正“活”起来、而且能持续复用：

1. 角色与场景的 100% 画风融合：如果你把带粗黑描边的角色直接扔进柔和笔触风的户外瀑布场景，就会像“贴纸”一样格格不入。Skill 支持直接从你画好的场景里裁一小块 5.25× 贴片当作工艺参考，让角色精灵图自动贴合同一套笔触和冷暖光影：

2. 零渗色步进像素水体（7–9 FPS）与 2.5D 引擎导出：tools/water_25d_utils.py 会严格限制在水体掩码内生成分层水底与动画帧（干地渗色 0px、瀑布落水泡沫紧贴水柱 0px 暗缝），配套文档直接给出 Godot 4 / Unity / Phaser 3 / HTML5 Canvas2D 的导入规范。

3. 打包附赠 104 件统一世界观 CC0 原创资产库 + Asset Shuffler：为了让不想每次都从头建图的朋友立刻就能拼出自己的街区、花园、咖啡厅，我们还直接打包开源了 96 件严格二值透明原创精灵（15 棵英雄树、16 组花卉灌木、22 件街景林间道具、15 件室内家具、魔法市集、海岸与城镇物件）+ 8 张 64×64 无缝地表瓦片，自带零构建浏览器图鉴 gallery.html，还能用配套的 asset-shuffler 子 Skill 按同一画风批量洗出新季节、新树种、新配色变体！



^[raw/articles/thread-Cayden970207-2133619534431232369.md]
