---
title: 3D Vision
created: 2026-04-16
updated: 2026-12-23
type: concept
tags: [3d-vision]
sources: ["raw/articles/tencentarc-pixal3d-huggingface-2026-06-04.md", "raw/articles/thread-victormustar-2134961438733005021.md"]
---

## Overview

3D vision encompasses techniques for reconstructing, understanding, and generating 3D representations of the world from 2D images or depth sensors. It is a core computer vision discipline underlying robotics, AR/VR, autonomous driving, and content creation.

## Core Tasks

- **3D reconstruction** — recover 3D geometry from multiple 2D views (COLMAP, PatchMatch)
- **NeRF (Neural Radiance Fields)** — implicit scene representation learned from posed images; enables novel view synthesis
- **3D Gaussian Splatting (3DGS)** — explicit scene representation using 3D Gaussians; faster than NeRF
- **Depth estimation** — monocular or stereo depth from single images or video
- **3D object detection** — localize and classify objects in 3D space (bounding boxes or meshes)
- **Mesh/point cloud generation** — generate 3D shapes from text or images (Point-E, DreamFusion, Zero123++, [[pixal3d]])

## Key Methods

- **NeRF** — differentiable volumetric rendering; stores scene as MLF network
- **3DGS** — replaces neural rendering with explicit Gaussian primitives; real-time
- **Depth Anything v2** — monocular depth estimation foundation model
- **DUSt3R** — zero-shot 3D reconstruction from arbitrary image pairs
- **Pixal3D** — pixel-aligned single-image 3D generation oriented toward detailed geometry plus textured asset export

## Related Concepts

- [[computer-vision]] — the broader domain; 3D vision is a specialized sub-domain
- [[segmentation]] — 3D semantic segmentation extends segmentation to point clouds
- [[training-free]] — methods like DUSt3R operate zero-shot without task-specific training
- [[pixal3d]] — recent single-image 3D asset generation system from [[tencentarc]]

## Video-driven animated meshes (source claim)

[[victormustar]]'s December 21, 2026 [[actionmeshv2]] announcement attributes a Meta release on Hugging Face and claims video → animated 3D mesh → Blender. Its separate bring-your-own-model route uses a reference video while retaining original topology, UVs and textures. [[video-driven-mesh-animation]] preserves the complete post and separates those two contracts from static asset generation; release, geometry/animation behavior, asset preservation and compatibility remain attributed and unverified, with no format, interface or implementation supplied. ^[raw/articles/thread-victormustar-2134961438733005021.md]
