---
title: "Manga-to-Video Animation Prompts"
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: ["ai-video", "video-generation", "image-generation", "prompting", "workflow", "tutorial"]
sources: [raw/articles/thread-itsphotogptai-2132147901971550262.md]
---

# Manga-to-Video Animation Prompts

## Execution contract

Animate the approved poses as full-screen color action, not a comic slideshow. Bind the five pages and identity assets, use a zero-based duration-matched timeline, and carry dialogue across camera/page boundaries without duplication. The complete sample below is supplied text, not generated or reviewed video. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

This is a workflow-domain supplement to the existing director concept, not a separate umbrella or a fetched skill. PhotoGPT’s December 13, 2026 local tutorial is available in full; the linked Manga-to-Video Skill and Prompt Templates contents are unavailable. Both labels in the export point to the same literal document destination. No document, template, media, product capability, installed integration or result was independently verified.

Inputs: [[manga-storyboard-generation]]; generation surface: [[happywan]]. Next: [[manga-to-video-continuity-and-review]]. Parent: [[ai-video-director-workflow]].

## Source-preserved tutorial (verbatim)

The following contiguous local source lines 212–313 retain the author’s instructions, examples, prompts, tables and caveats without correction. All first-person statements and feature/limit claims are attributed to PhotoGPT and unverified. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

## 6. Turn your manga pages into animation

A manga panel can show a character landing on the ground, but it doesn't tell us how fast he falls, how his clothes react to the movement, or how long the impact lasts.

The animation moves through the illustrated poses instead of simply displaying them. It also changes viewpoints to follow the action. A three-panel page doesn't require three camera cuts: some panels describe different points in the same continuous movement, while others call for a different shot.

Write the animation prompt

Share the approved pages, color character designs and timed breakdown with your assistant.

> Using the five-part video prompt template from the skill, write the animation prompt for the approved pages in this generation unit. Identify the actual bound references and panel coverage. Describe the movement between the key poses, camera approach, action speed, environmental effects, dialogue and sound. Start the timeline at 0 and ensure the last endpoint matches the requested duration. Preserve every intended visual beat in order. Don't generate the video yet.

Here's the complete animation prompt for our 14-second swordsman scene. Attach all five approved manga pages and the selected reference images.

```
【Format / style】
The Abandoned Village: 14 seconds, 16:9, full-color Japanese-style
2D cel animation, one continuous sequence with motivated cuts.
Use Page_01.png through Page_05.png as storyboards, in page order
and left-center-right panel order: 15 full-screen visual beats.
Begin with the swordsman entering the street; end with his hand
on the sheathed sword handle. Do not display the comic pages.

【Characters】
Swordsman.png: preserve the selected tied-back dark hair, face,
black robe, charcoal sash and build. Sword sheathed at left hip;
use Sword.png for its design if separately bound. No speech.
Creature.png: preserve its approved tall, lean anatomy, pale gray
skin, elongated limbs and amber eyes. No speech.

【Stage / environment / effects】
Use Village.png for the abandoned wooden houses and stone street.
Cool moonlight, deep alley shadows, subtle cloth movement in the
night breeze. The swordsman walks past the alley, leaving it
behind him on his right. The creature stays inside until 8s.
Keep their spatial relationship clear as the camera changes.

【Timeline】
0–3s | Page_01 | 3 seconds
Left (0–0.7s): Wide view as swordsman enters the empty street.
Center (0.7–1.8s): Cut to medium tracking shot as he walks.
Right (1.8–3s): Continue tracking as he passes the alley.
Sound: quiet wind and evenly spaced footsteps.

3–5s | Page_02 | 2 seconds
Left (3–3.5s): Continue the medium side shot, mid-stride.
Center (3.5–4.1s): Cut to his foot planting as he hears a stone
shift behind him. His walking momentum settles.
Right (4.1–5s): Cut to his face. His eyes shift right, expression
alert; keep his body forward. Hold briefly as he listens.
Sound: stone scrape from behind, then footsteps cease.

5–8s | Page_03 | 3 seconds
Left (5–5.8s): He begins looking over his right shoulder.
Center (5.8–7s): Follow the head and shoulder rotation into a
medium shot as his torso turns; his feet pivot naturally.
Right (7–8s): He faces the dark alley and holds his gaze.
Use a continuous turning performance across these three beats.
Sound: fabric rustle and a quiet pivot on the pavement.

8–12s | Page_04 | 4 seconds
Left (8–9s): Cut to the alley along his established eyeline;
show the creature's silhouette against the darkness.
Center (9–10.5s): It steps slowly into the moonlight, weight
shifting from its rear leg to its forward leg.
Right (10.5–12s): Hold the wider reveal of its full figure as it
faces the swordsman. Keep its approved proportions and colors.
Sound: a slow footfall, then tense quiet.

12–14s | Page_05 | 2 seconds
Left (12–12.5s): Cut to the swordsman watching the creature.
Center (12.5–13.3s): His right hand moves across towards the
sword at his left hip. His gaze stays on the creature.
Right (13.3–14s): Close-up as his fingers grip the handle.
End before the blade is drawn. Sound: subtle fabric rustle.

【Audio and shared requirements】
No dialogue, narration, music or subtitles. Use the timed Foley
above with continuous low wind ambience. All 15 visual beats
appear in order as full-screen animation. No manga borders,
static comic panels, screentones or text. Maintain identity,
colors, clothing, props, location and action continuity.
```

Notice how Page 02 still contains the same three visual moments we specified in its manga prompt. The animation version adds timing, the sound cue and the physical transition from walking to standing still. Page 03 instead asks for one continuous turning performance across its panels.

If your characters are speaking

Don't treat a manga page boundary as the end of a sentence. A character could speak for five seconds while the camera cuts to a listener and back, across two three-second groups.

For instance, a separate six-second dialogue scene might use this audio instruction:

> 0.5–5.5s: The guard says, in English, “I told you not to come here. You don't know what's waiting inside.” Speak quietly, with a short pause between the sentences. Keep the line continuous across the cut to the listener at 2.8s. Synchronize the guard's lips whenever visible; the listener stays silent and reacts. Do not restart the line at the next page.

Estimate the speaking time for the actual language and delivery; extend the timeline if the line doesn't fit naturally. Keep original dialogue rather than letting the model invent lines for silent characters.

Generate the video

Use HappyWan's multimodal reference generation mode. Attach the approved comic pages in order, the selected color character designs and relevant environment or prop images. Enter the corresponding prompt, set the duration and aspect ratio, and use 720p as specified by the skill.

Don't set the whole manga page as the first frame. It is a storyboard reference, not an image we want displayed in the finished animation.

