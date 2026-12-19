---
title: "Pixel Scene Delivery and Installation"
created: "2026-12-19"
updated: "2026-12-19"
type: "concept"
tags: ["workflow", "skills", "cli", "image-generation"]
sources: ["raw/articles/thread-Cayden970207-2133619534431232369.md"]
---

# Pixel Scene Delivery and Installation

The delivery side of [[isometric-pixel-scene-workflow]] distinguishes [[nb3-pixel-scene-craft]] installation and three modes from the wider [[pixel-barista]] module collection. The Pixel Valley street example is in-progress source testimony, not a delivered artifact verified here. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

All model names/versions, releases, licenses, compatibility, test provenance, numeric guarantees and visual/result claims below are attributed to the local December 17–18, 2026 thread and remain unverified. Repository contents and example media were not fetched; archived instructions are not executed or independently endorsed. Original malformed Markdown and unfinished sentences are intentional source preservation. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

Commands below are archived verbatim, including comments, blank lines, repository paths and target directories. They were not executed. Browser-relay file exchange is source-described; no API schema, implementation, complete prompt or actual engine import specification appears in the local thread. Malformed Markdown link labels/suffixes are not repaired. For tuning and quality objections see [[pixel-scene-quality-and-feedback]]. ^[raw/articles/thread-Cayden970207-2133619534431232369.md]

## Complete source passage

## 三、最新实战正在推进：从单间室内迈向整条「Pixel Valley 像素商业街」

为了验证这套 Skill 不只是能画单个室内房间或小块户外场景，我们目前正在用同一套流程，直接挑战一整条 2,368×720 双机位无缝衔接的海滨像素商业街（Pixel Valley）！

从零 Blender Three.js 参数化灰盒起步，我们先在同一世界坐标系下把「主街 Promenade」和「运河巷 Canal Lane」两个 1280×720 机位以 0.000px 误差对齐（含 5 座风格各异的原创店面：铜绿穹顶服装店、红白条纹甜品店、手工提琴乐器行、老码头渔具铺、紫藤玻璃花房，外加海岸台阶、斑马线、小黄车和喷泉广场）：

再沿着这套灰盒跑 5.25× 多米诺逐块精绘与 DP 裁缝，这是我们刚刚跑出来的 Street 1 海滨主街（1280×720） 实测画面——整条街区的光影、屋瓦、橱窗、路面斑马线与海滨码头已经完全统一在同一套故事书像素画风里（目前仍在持续精修衔接与细节中）：

## 四、30 秒上手：一行命令安装 nb3-pixel-scene-craft & 逛逛 Pixel Barista 总合集

这次分享的等距像素场景工作流已经独立整理开源在 nb3-pixel-scene-craft 仓库，支持一行命令直接装进 Antigravity / Claude Code / Cursor / Codex：

```
# 通用一行安装（Antigravity / Claude Code / Cursor / Codex）
npx skills add cayden970207/nb3-pixel-scene-craft

# 或者 Antigravity 全局安装
git clone https://github.com/cayden970207/nb3-pixel-scene-craft.git ~/.gemini/config/skills/nb3-pixel-scene-craft

# 或者装到当前项目目录（.agents/skills/）
git clone https://github.com/cayden970207/nb3-pixel-scene-craft.git ./.agents/skills/nb3-pixel-scene-craft
```

装好之后，仓库内置了 3 套互不冲突的生产模式，并且同时支持自动生图 API 与 零 API 网页接力（Agent 自动切好 1344×756 引导图与 Prompt，你拖进 Gemini / Google Flow 网页出图后，脚本自动无损还原、对齐、消缝）：

- Mode A（3D 灰盒 → 5.25× 像素场景，推荐）：从 Three.js / Blender / SketchUp 灰盒出发，先锁定 C0 风格母版，再跑重叠多米诺精绘与 300% 拼缝验收；这个是我测试下来最稳定的

- Mode B（纯 2D 世界观重铸）：零 3D 建模，直接把 640×360 2:1 等距构图按 3×3 多米诺瓦片重铸成全新原创世界观；

- Mode C（只读底图零回喂无损换家具）：锁死底图 SHA-256，用纯 5.25× Point 局部引导 + 二值透明补丁层升级或替换任意家具，地板 0 模糊损伤。

☕ 关于「Pixel Barista」像素 Skill 总合集：
因为做一款完整的像素游戏往往不止需要场景，还会用到角色精灵、动态水体、2.5D 遮挡等不同模块，我们专门搭了一个总合集仓库 [Pixel Barista](https://github.com/cayden970207/pixel-barista)，把所有不同用途的像素 Skill 都按类别归档在了里面——以后大家需要用到不同的像素场景或制作环节，直接去那边一站式查找、按需安装就行：

- 🏛️[ nb3-pixel-scene-craf](https://github.com/cayden970207/nb3-pixel-scene-craft)t：本篇介绍的 5.25× 等距像素场景 Skill（3D 灰盒转像素 / 纯 2D 重铸 / 无损家具补丁）；

- 🧙[ nb3-pixel-character-craf](https://github.com/cayden970207/nb3-pixel-character-craft)t：像素角色精灵表与 14 套日常 NPC 动作（等距 8 向 / 俯视 4 向 / 2D 横版 + CC0 白模与母版）；

- 🌊[ pixel-water-and-25d-layer](https://github.com/cayden970207/pixel-water-and-25d-layers)s：步进 7/9 FPS 动态像素水体（海浪、瀑布、溪流、池塘）+ SDF 步行导航 + 2.5D 深度遮挡导出。

## 五、坦诚说瑕疵，也聊聊接下来的迭代方向

最后再一次非常坦诚地交代现状：这套 Skill 目前一定还是有瑕疵的。

- 当场景面积拉得特别大（像 1920×1280 多屏地图或整条街区）时，逐块 5.25× 精绘的轮次较多，在网页接力模式下需要一点耐心；

- 极少数复杂交叉结构（如透明玻璃栏杆叠复杂植物、极小桌椅道具）偶尔还是会出现需要局部重抽或微调的情况；

- 不同 Agent 的端到端盲测与自动化体验，我们也还在持续压测和修补中。

我们会继续迭代、持续完善这套开源 Skill。同时，依托 Pixel Barista 这个总合集，接下来我们会陆续拓展覆盖更多不同的像素风格与经典视角：

- 持续打磨 2:1 等距像素（Isometric）场景与街区工作流，进一步压低拼缝率、提升大场景生成效率；

- 拓展 Top-Down（俯视视角）像素场景 Skill：复用我们已经跑通的无缝拼图、无损图层与像素水体核心思路，让做经典俯视 RPG / 农场模拟的玩家与开发者也能直接用上；

- 陆续补充更多原创画风、宠物/坐骑、以及复杂多帧像素特效，全部统一归类收录进 Pixel Barista。

再次致敬所有用心打磨作品的人类像素画师——是你们定义了像素艺术的灵魂，我们只是怀着热爱在学习、在追随。如果你也一样喜欢像素风，欢迎去 GitHub 点个 Star 亲自试试，也欢迎在评论区或 Issue 里分享你的作品、翻车案例，或者告诉我下一个最想让我们支持的像素风格！

👉 本篇等距像素场景 Skill（nb3-pixel-scene-craft）[：https://github.com/cayden970207/nb3-pixel-scene-craf](https://github.com/cayden970207/nb3-pixel-scene-craft)t
☕ 像素 Skill 全家桶总合集（Pixel Barista）[：https://github.com/cayden970207/pixel-barist](https://github.com/cayden970207/pixel-barista)a

^[raw/articles/thread-Cayden970207-2133619534431232369.md]
