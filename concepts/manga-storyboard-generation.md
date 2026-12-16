---
title: "Manga Storyboard Generation"
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: ["ai-video", "video-generation", "image-generation", "prompting", "workflow", "tutorial"]
sources: [raw/articles/thread-itsphotogptai-2132147901971550262.md]
---

# Manga Storyboard Generation

## Execution contract

Translate approved action into readable three-panel visual beats, then approve one actual image before batching. Reference filenames do not substitute for binding the images; inherit layout and accepted state without replaying compositions or actions. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

This is a workflow-domain supplement to the existing director concept, not a separate umbrella or a fetched skill. PhotoGPT’s December 13, 2026 local tutorial is available in full; the linked Manga-to-Video Skill and Prompt Templates contents are unavailable. Both labels in the export point to the same literal document destination. No document, template, media, product capability, installed integration or result was independently verified.

Inputs: [[manga-to-video-planning-and-references]] and [[nano-banana]]. Outputs: [[manga-to-video-animation-prompts]]. Parent: [[ai-video-director-workflow]].

## Source-preserved tutorial (verbatim)

The following contiguous local source lines 135–211 retain the author’s instructions, examples, prompts, tables and caveats without correction. All first-person statements and feature/limit claims are attributed to PhotoGPT and unverified. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

## 4. Turn your story into three-panel manga pages

When creating a manga for reading, you decide what the reader needs to see. When creating a manga for animation, you decide what the video model needs to see to understand the performance.

The left panel shows the character leaving the rooftop, the center shows his airborne rotation, and the right shows the landing. We don't need to draw every stage of the jump. Those three moments communicate the movement and its outcome.

The choice of framing matters just as much. For Page 02 of our swordsman scene, a side shot establishes his walking direction, a close-up of his foot communicates that he stops, and a close-up of his eyes tells us that something has caught his attention. Three nearly identical images of him walking wouldn't communicate that change.

If a panel description says the character turns, draws his sword, attacks and steps back, you've probably put too much into one image. Give important successive actions their own panels or groups.

## Write the manga generation prompt

Ask the assistant to use the three-panel comic template from the skill, one prompt per approved page. It should specify the actual selected references, setting, three panel compositions and illustration constraints.

Here's the manga prompt for Page 02. Attach the approved character and location designs along with Page 01 before generating it.

```
Draw a landscape 16:9 Japanese-style black-and-white manga page.

【References and characters】
Swordsman.png: use the selected face, tied-back hair, black robe,
charcoal sash and body proportions. His sword remains sheathed
at his left hip. Use Sword.png for its design if separately bound.
Village.png: use the street architecture and alley layout.
Page_01.png: inherit the street position and walking direction from
its ending; use the established panel structure and ink texture,
not its story compositions.

【Setting】
A deserted village at night. The swordsman has just passed a dark
alley, now behind him on his right. Keep the stone pavement,
wooden houses and light direction from Page 01.

【Three-panel storyboard】
Left: Medium side shot. The swordsman is mid-stride, moving from
left to right, body and gaze facing forward.
Center: Ground-level close-up. His forward foot plants on the
stone pavement as he stops. The other foot remains behind it.
Right: Facial close-up. His eyes shift to his right and his
expression becomes alert. His body has not turned yet.

【Style and constraints】
Exactly one horizontal row of three panels, read left to right.
Two thick black diagonal dividers slant in the same direction,
from top edge to bottom edge. Fine pen-and-ink lines, solid black
masses, paper-white highlights, hatching and grayscale screentones.
No inset panels, extra divisions, titles, dialogue, speech bubbles,
numbering, sound-effect lettering or other text.
```

The page doesn't need a written sound effect for the noise behind him. That's something we'll put in the animation prompt. The important visual information here is how the character reacts to it.

## 5. Generate your manga pages

Even if you have prompts for 20 pages, I'd generate the first page before committing to the rest. Use Nano Banana 3 with the actual reference images attached, not just their names in the prompt.

Look at that first output. Does it contain exactly three panels? Can you follow the actions in order? Are the poses and expressions clear? Does it match the character designs? Fix a failed sample before generating the rest.

Once the first page is approved, it can act as a layout reference for later pages. Be specific about what the image model is allowed to borrow:

| Reference | What it should control |
| --- | --- |
| Character design | Identity and clothing |
| First approved page | Panel structure, dividers and ink texture |
| Location design | Spatial layout and fixed landmarks |
| Previous page | Ending position, facing, posture and changed states |

The last two references are particularly useful when a camera angle changes. Without them, the alley might move to the other side of the street simply because the model is drawing the scene from a different viewpoint.

Look at the last panel of the landing page and the first panel of the next one. The character is low to the ground in both, but the next page develops his recovery rather than making him fall all over again.

When preparing subsequent pages, ask the assistant to inspect the actual previous output, not just its written prompt:

> Write the prompt for the next approved storyboard page. Examine the ending panel of the previous generated page and carry forward its character positions, facing, posture, prop states and environment. Continue the action without replaying it. List the exact approved images I need to attach and the role of each reference. Flag any conflict with the planned storyboard before writing the prompt.

Save the approved images in order (Page_01.png, Page_02.png, etc.) and keep alternative versions separate. The skill specifies up to 14 image references per comic generation; check your interface's actual limit and use only relevant references. If essential materials don't fit, revise the plan rather than silently dropping them.

