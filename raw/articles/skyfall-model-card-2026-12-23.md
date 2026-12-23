---
source_url: https://huggingface.co/KamilPyc/gemma-4-E2B-skyfall-coreai/raw/main/README.md
ingested: 2026-12-23
sha256: eccc89ee970ac4a3b6c4f6f2a1ad61d597dc7f115180034f76c526b0caf29631
---

---
license: apache-2.0
base_model:
- google/gemma-4-E2B-it-qat-mobile-transformers
library_name: litert-lm
language:
- en
datasets:
- macpaw-research/Screen2AX-Tree
- macpaw-research/UiPad
- OpenAssistant/oasst1
tags:
- litert-lm
- core-ai
- apple-neural-engine
- macos
- computer-use
- accessibility
- on-device
---

# gemma-4-E2B-skyfall-coreai

Gemma 4 E2B fine-tuned for [Skyfall](https://github.com/PycKamil/skyfall), a local macOS assistant that acts on
the accessibility tree. It ships as a LiteRT-LM Core AI bundle, and the text decoder runs on the
**Apple Neural Engine**. Nothing leaves the Mac.

This is a community fine-tune, not an official Google release.

![Accuracy per decision step on held-out macOS screens: official base model vs. this model](progress.png)

## Results

Every number below was measured by running the `.litertlm` file itself on the Neural Engine. No PyTorch proxy was
used. The test set is the UiPad test split: 660 decisions on macOS screens that never appear in training.

| Step | Official base | **This model** |
|---|---|---|
| **Router, overall** (n=324) | 53.1% | **98.1%** |
| decline (n=52) | 15.4% | **100%** |
| answer (n=124) | 46.0% | **98.4%** |
| ask (n=10) | 0% | **80.0%** |
| press (n=9) | 0% | **100%** |
| click (n=97) | 78.4% | **99.0%** |
| scroll (n=7) | 85.7% | **100%** |
| open (n=11) | **100%** | 90.9% |
| type (n=14) | 100% | 100% |
| **Decide, overall** (n=149) | 89.3% | **100%** |
| picks "none" when nothing on screen fits (n=52) | 69.2% | **100%** |
| **Verify, overall** (n=187) | 98.9% | **100%** |

**General chat is preserved.** Training mixes in replay data (see below), so on the Neural Engine the model still
answers ordinary questions like the base model:

| Prompt | Official base | This model |
|---|---|---|
| What is the capital of France? | The capital of France is **Paris**. | The capital of France is **Paris**. |
| Write one sentence about why the sky is blue. | The sky appears blue because sunlight is scattered by the Earth's atmosphere, … | The sky is blue because of a phenomenon called Rayleigh scattering, … |
| What is 17 times 3? | … $30 + 21 = 51$ | 17 times 3 is **51**. |

## Files

| File | What |
|---|---|
| `gemma-4-E2B-skyfall_coreai_4k.litertlm` | 15-section LiteRT-LM bundle, 4096-token context. Text decoder on the Neural Engine, vision on GPU, audio on CPU. 3.0 GB. sha256 `205e18aeb786ebbc435af080a42545948f90e974969baae90482993c3fc57278` |
| `progress.png` | The chart above. |

## Usage

You need an Apple silicon Mac on macOS 27 or later, and the LiteRT-LM nightly with the Apple Core AI SDK
(`litert-lm-nightly`, `ai-edge-litert-sdk-apple-coreai-nightly`).

```sh
litert-lm run gemma-4-E2B-skyfall_coreai_4k.litertlm \
  --backend=npu --vision-backend=gpu --audio-backend=cpu \
  --prompt="What is the capital of France?"
```

The first load compiles the graph for the Mac's Neural Engine (about 30 s on an M4 Pro) and caches the result.

In Skyfall, the model makes one decision per step from the frontmost app, the request and a linearized accessibility
tree:

- **Router:** one letter, one of click, press, type, scroll, open, answer, decline or ask.
- **Decide:** the id of the element to act on, or `none`.
- **Verify:** yes or no.
- **Follow-up:** one short line, such as an app name, keys to press, text to type, or an answer.

The prompt formats are defined in Skyfall's source. The model is trained on those exact strings and works best with
them.

## How it was built

- **Base:** `google/gemma-4-E2B-it-qat-mobile-transformers`, Google's QAT mobile weights. Its decoder is numerically
  identical to the official Core AI bundle: attention 4-bit; MLP 4-bit in layers 0–14 and 2-bit in layers 15–34;
  per-layer projections 8-bit.
- **Fine-tune:** quantization-aware LoRA (rank 16, alpha 32) on the attention and MLP linears of the text decoder.
  The forward pass reproduces the device's arithmetic: integer weight codes times fp16 per-row scales, plus 8-bit
  static-range rounding on every linear's input and output. Weights pass through fake quantization with
  straight-through gradients. One epoch at learning rate 2e-4 took about 4.5 h on an M4 Pro (MPS).
- **Merge:** each adapted weight is re-quantized onto the base model's grid with the base model's own scales. 0.87% of
  the 4-bit codes and 0.04% of the 2-bit codes changed.
- **Packaging:** the new codes are written in place into the official Core AI decoder graph. The Neural Engine graph,
  the per-row scales, vision, audio, embedders, norms and the MTP drafter are byte-identical to Google's
  `gemma-4-E2B-it_coreai_4k.litertlm`. Only weight values differ.

## Training data

All training data is permissively licensed: 17,729 training rows and 874 validation rows.

| Source | Licence | Rows | What |
|---|---|---|---|
| [Screen2AX-Tree](https://huggingface.co/datasets/macpaw-research/Screen2AX-Tree) + [UiPad](https://huggingface.co/datasets/macpaw-research/UiPad) | Apache-2.0 / MIT | 15,380 | Router, decide and verify rows built from 1,365 macOS accessibility trees: clicks, typing, declines (requests from another screen), asks (duplicate labels), and open, press and scroll templates |
| UiPad QA | MIT | 638 | Questions answered from the screen |
| Skyfall bench screens | MIT | 711 × 3 | Development split of Skyfall's spoken-command bench, implied-app requests, and hand-written decline and ask rows. The test split and everyday cases are never used. |
| [oasst1](https://huggingface.co/datasets/OpenAssistant/oasst1) prompts + base model's own answers | Apache-2.0 | 1,195 | Replay rows, so general chat survives. Only oasst1's English questions are used; every answer was generated by the official model on the Neural Engine. |

UiPad screens in its test split are held out for the evaluation above.

## Limitations

- Several routes have few test rows (ask 10, press 9, scroll 7, open 11), so those percentages are coarse. Open
  dropped from 11/11 to 10/11.
- It is trained on Skyfall's prompt formats. Other formats will work less well.
- It handles English only, on macOS screens only.
- In Skyfall, deterministic rules decide most bench commands before the model is called. The model's gains show up on
  the requests the rules don't cover.
- A 2B-parameter model makes mistakes. Skyfall verifies before it acts, and asks for confirmation on risky actions.

## Licence

Apache-2.0, following the base model.
