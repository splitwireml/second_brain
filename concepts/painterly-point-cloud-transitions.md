---
title: "Painterly Point-Cloud Transitions"
created: 2026-12-20
updated: 2026-12-20
type: concept
tags: [3d, 3dgs, gaussian-splatting, rendering, 3d-animation, method]
sources: [raw/articles/thread-simonxxoo-2134247581077426198.md]
---

# Painterly Point-Cloud Transitions

A source-described visual-design pattern: repaint existing 3D scenes as point clouds using 3D Gaussian splatting, then change part of the transitioning particles into stretched paint strokes so the scene switch resembles pigment reorganizing. This records [[simonxxoo]]'s December 19, 2026 explanation, not a reproduced algorithm or verified renderer. ^[raw/articles/thread-simonxxoo-2134247581077426198.md]

## Transferable execution contract

| Stage | Creator's stated design | Evidence boundary |
|---|---|---|
| Input / repaint | Start from an existing batch of 3D scenes; try 3D Gaussian splatting to repaint them as point clouds. | No reconstruction, training, extraction or conversion pipeline is supplied. |
| Transition shape | Stretch some particles into paint strokes during the scene switch. | No particle correspondence, interpolation, easing, timing, count or shader is specified. |
| Particle appearance | Add different textures rather than only solid colors to improve scene texture. | No texture asset, format, UV/material implementation or performance evidence is supplied. |
| Mixed scene composition | Add back the creator's earlier cloud generator, particle systems and models to reduce the particle look. | These are named element classes, not recovered tools, repositories or implementation instructions. |
| Stack composition | Combine techniques instead of insisting on pure code, pure splats, pure Blender rendering or a single-line prompt; the creator says 1+1 can be far greater than 2. | Blender is only a pure-stack comparison. No actual prompt, AI model or engine/framework is confirmed. |

The reusable distinction is transition styling versus scene construction: this starts with existing scenes and changes the representation/appearance of their switch. It is not evidence that the scene itself was generated from a text prompt. [[3dgs]]'s HY-World Gaussian attribute tensors and `gaussians.ply` contract are separate-source context, not Simon's export format. [[gaussian-splatting]] and [[3d-scene-generation]] retain the broader topic graph. ^[raw/articles/thread-simonxxoo-2134247581077426198.md]

## Complete creator root — literal local body

### Post 1: Simon Lee (@simonxxoo)

```text
我又跑偏了。

昨天在改地图的时候突发奇想，既然我都有现成的一批3D场景了，是不是可以试试用3D高斯泼溅重绘成点云，这样做的好处是可以让场景的切换变得更加丝滑和有机，伪造颜料重组的感觉。

我做了几个调整：

1. 只要在切换的过程中把部分粒子改成拉伸的颜料笔触，就能让人产生颜料重组的错觉。

2. 而且这些粒子其实可以不止是纯色，可以添加不同的纹理，场景质感也会得到极大提高。

3. 既然是3D场景，那我之前做过的云层生成器，粒子系统啊模型啊乱七八糟的其实都可以加回来，用来减弱场景的粒子感。

☁️

网上的视觉奇观大部分都功利得太纯粹了，要么纯代码，要么纯高斯泼溅，要么纯blender渲染，要么纯一句话 prompt……

其实这些技术栈是完全可以1+1远大于2的。
```

## Relevant reply evidence — literal local bodies

Post 2 is Ring Hyacinth's interpretation, not confirmation of Three.js. Posts 6 and 17 preserve the Van Gogh/Starry Night and Impressionist aesthetic reactions as reader descriptions, not verified media inspection. Post 14 asks about open-sourcing and receives no answer in the local export. Posts 20 and 21 identify point-cloud switching/splats as creative usage but supply no implementation. ^[raw/articles/thread-simonxxoo-2134247581077426198.md]

### Post 2: Ring Hyacinth (@ring_hyacinth)

```text
@simonxxoo 油画 + 高斯泼溅 + threeJS 🤯
```

### Post 6: 謝晉凡 (@typebrook)

```text
@simonxxoo 梵古的星空那個場景好適合啊！
```

### Post 14: ChillHail (@ChouHce)

```text
@simonxxoo 想自己也做一个看着玩，请问会开源吗
```

### Post 17: 小耗子 (@xunhao)

```text
@simonxxoo 印象派审美真漂亮
```

### Post 20: 章鱼8̃爪铺🐙 (@octopusaia)

```text
@simonxxoo 点云切换这招妙
```

### Post 21: Meta G (@AaronOrtizDPT)

```text
@simonxxoo Quite a creative use of splats!
```

## Open questions and limits

- No creator follow-up answers the open-source question; no repository, license, download, release date or deployment instructions can be inferred.
- No code, framework/engine confirmation, parameters, file formats, asset paths, prompt, model/version or commands are present. The literal `threeJS` spelling belongs to a third-party reply, not a confirmed Three.js dependency.
- The local Markdown contains no inspectable demonstration media; smoother/more organic transitions and improved texture remain creator claims, not measured outcomes.
- Other replies remain in immutable raw as praise, aesthetic association or deployment interest without a technical answer; all 21 bodies are reviewed in the result manifest.
