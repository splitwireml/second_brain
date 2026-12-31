---
title: Pixal3D
created: 2026-06-04
updated: '2026-12-31'
type: concept
tags: [model, 3d, 3d-vision, computer-vision, image, open-source]
sources: ["raw/articles/tencentarc-pixal3d-huggingface-2026-06-04.md", "raw/articles/thread-anshuc-2138314290339971079.md", "raw/articles/thread-anshuc-2138314292076458440.md"]
---

# Pixal3D

Pixal3D is a single-image 3D generation system from [[tencentarc]] that aims for near-reconstruction-level fidelity by explicitly lifting image pixels into 3D through back-projection rather than only injecting image features through attention. The public model card positions it as a high-fidelity path from one image to detailed geometry plus PBR textures on [[huggingface]].

## Confirmed From The Model Card

- **Task**: generate a GLB mesh from a single image.
- **Core claim**: explicit pixel-to-3D correspondences via back-projection improve fidelity over looser attention-based image conditioning.
- **Output quality target**: detailed geometry plus PBR textures.
- **Paper status**: accepted to SIGGRAPH 2026 in April 2026.
- **Release cadence**: inference code, demo, improved Trellis.2-based version, and training/data toolkit were all released in April–May 2026.
- **Deployment surface**: Hugging Face model repo plus a public Gradio demo.

## Architecture And Training Notes

The README describes Pixal3D as a three-stage cascade:

1. **Sparse Structure** — 32 → 64 resolution.
2. **Shape** — 256 → 512 → 1024 resolution.
3. **Texture** — 256 → 512 → 1024 resolution.

All stages use pixel-aligned projection conditioning and view-aligned latents, with 2 views by default. The `main` branch is described as an improved implementation on the Trellis.2 backbone, while the `paper` branch preserves the SIGGRAPH paper version built on Direct3D-S2.

## Operational Notes

- **Standard inference**: `python inference.py --image ... --output ./output.glb`
- **Low-VRAM mode**: `--low_vram` reduces peak memory by loading models on demand.
- **Default resolution**: 1536 in standard mode, 1024 in low-VRAM mode, both overrideable with `--resolution`.
- **Environment setup**: base install follows Trellis.2, then adds `requirements.txt`, `natten==0.21.0`, and a `utils3d` wheel.
- **Attention fallback**: if `flash_attn` is unavailable, the README suggests PyTorch SDPA via `ATTN_BACKEND=sdpa`.

## Evidence Layers

### Confirmed

The model card explicitly confirms single-image 3D generation, GLB export, low-VRAM inference, a public web demo, and a full three-stage training pipeline.

### Likely

The install instructions strongly suggest a CUDA-first deployment path because `natten` is installed with `NATTEN_CUDA_ARCH=...` and `flash_attn` is treated as the default fast-attention path. The README does not explicitly claim broader hardware portability, so that remains likely rather than confirmed.

## Positioning

Relative to the broader [[3d-vision]] landscape, Pixal3D is notable for emphasizing direct pixel alignment instead of weaker cross-attention injection. It sits near other image-to-3D systems such as [[lyra-2-0]], but this source does not provide a benchmark comparison, so any quality ranking beyond the authors' claims would be speculative.

## Related

- [[tencentarc]]
- [[tencent]]
- [[huggingface]]
- [[computer-vision]]
- [[3d-vision]]
- [[lyra-2-0]]

## Anshu's on-device humanoid conversion claim (2026-12-30)
[[anshuc]] says humanoid modeling was too painful with Astra and reports using an on-device 2D-to-3D model named Pixal3D for the Emerald-remaster experiment. [[agent-remaster-swarm-workflow]] preserves the complete statement and surrounding native-Mac/iOS-simulator, Swift/C/ObjC and merge/follow-up lessons. This is a source-attributed device-deployment claim, not independent confirmation that the model-card implementation above runs on an iPhone/Mac or that this is the same revision. No device, weights, backend, quantization, conversion format, commands, API, export contract or performance figure is provided; do not import the card's CUDA-oriented setup or GLB output into his unspecified workflow. [[game-remaster-release-and-asset-provenance]] separates generated humanoids from the creator's supplied Pokémon 3D assets and ROM. ^[raw/articles/thread-anshuc-2138314290339971079.md]


Earlier sections above retain their original source attribution: ^[raw/articles/thread-anshuc-2138314290339971079.md]

## Separate workflow-source quality and modeling-scope replies
Barron asks whether the “pixal3d diffusion model” makes sense only for humanoids; “diffusion” is the questioner's wording, not an independently established architecture/revision for this workflow. Anshu replies that it is good for anything but definitely lower quality than Tripo, Meshy, etc., and that the cartoony rather than photorealistic target made it acceptable. This is his qualitative judgment, not a benchmark or proof those other tools ran in this project. Scam Likely asks what supplied Pokémon 3D/non-human sprites; no answer is returned here. [[agent-remaster-swarm-workflow]] retains the source's original on-device 2D-to-3D claim, and [[game-remaster-release-and-asset-provenance]] keeps the separate GitHub-assets assertion; neither supplies a device/backend/revision/output or non-human pipeline contract. The model-card setup above remains a distinct source, not an inferred mobile deployment recipe. ^[raw/articles/thread-anshuc-2138314292076458440.md]

### Complete selected bodies from the separate workflow export
Bodies are selected mechanically, with their original internal and terminal newlines; each named speaker owns the claims. ^[raw/articles/thread-anshuc-2138314292076458440.md]
#### Post 11. Barron Roth (@iamBarronRoth) — https://x.com/iamBarronRoth/status/2138340696914288920 — Wed Dec 30 18:25:25 +0000 2026
```text
@anshuc does the pixal3d diffusion model make most sense only for humanoids? Or other types of modeling as well?

```
#### Post 23. Anshu (@anshuc) — https://x.com/anshuc/status/2138368543427383409 — Wed Dec 30 20:16:04 +0000 2026
```text
@iamBarronRoth It's good for anything, though definitely lower quality than Tripo, Meshy, etc. In this case it was fine as I was going for a cartoony art style rather than photorealism

```
#### Post 31. Scam Likely (@scammed_likely) — https://x.com/scammed_likely/status/2138389188160762242 — Wed Dec 30 21:38:06 +0000 2026
```text
@anshuc what did you use for the pokemon 3d or other non-human sprites?

```
