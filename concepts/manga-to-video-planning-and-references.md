---
title: "Manga-to-Video Planning and References"
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: ["ai-video", "video-generation", "image-generation", "prompting", "workflow", "tutorial"]
sources: [raw/articles/thread-itsphotogptai-2132147901971550262.md]
---

# Manga-to-Video Planning and References

## Execution contract

Plan story duration and approval gates before generating; lock color references before the monochrome storyboard. The 14-second example, timings and visual references are source instructions, not a reproduced animation. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

This is a workflow-domain supplement to the existing director concept, not a separate umbrella or a fetched skill. PhotoGPT’s December 13, 2026 local tutorial is available in full; the linked Manga-to-Video Skill and Prompt Templates contents are unavailable. Both labels in the export point to the same literal document destination. No document, template, media, product capability, installed integration or result was independently verified.

[[manga-storyboard-generation]] → [[manga-to-video-animation-prompts]] → [[manga-to-video-continuity-and-review]]. Parent: [[ai-video-director-workflow]]; author/platform: [[photogpt]].

## Source-preserved tutorial (verbatim)

The following contiguous local source lines 25–134 retain the author’s instructions, examples, prompts, tables and caveats without correction. All first-person statements and feature/limit claims are attributed to PhotoGPT and unverified. ^[raw/articles/thread-itsphotogptai-2132147901971550262.md]

How to Create Your Own Anime From Just a Story Idea

Getting AI to generate a good-looking anime scene isn't that difficult anymore. The difficult part starts when you have a story in your head and want the animation to play out the way you imagined it.

Where should the character stand? When should the camera move? How do you make one action naturally lead to another?

Putting all of this into a long video prompt isn't always the best approach.

Notice the black-and-white manga panels below the animation. They show the important moments of the story, while the video model creates the movement between them.

Instead of describing an entire scene through words, we're giving the model something it can visually follow.

That's the idea behind the Manga-to-Video skill. You don't need to know how to draw manga or have experience in animation to get started. I'll walk you through the process, from a simple story idea to an animated sequence you can direct and refine.

## 1. Set up the Manga-to-Video skill

Open a new chat in an AI assistant that can work with documents and images. We'll use it to develop the story, plan the storyboard and write the generation prompts.

Attach these two files:

- [Manga-to-Video Skill:](https://docs.google.com/document/d/1ttvUhTmdQ-zmls1DNkJP0d-j_u89-z6McsNOIE21adM/edit?usp=sharing) The production workflow and creative instructions.

- [Prompt Templates](https://docs.google.com/document/d/1ttvUhTmdQ-zmls1DNkJP0d-j_u89-z6McsNOIE21adM/edit?usp=sharing): The structures for writing manga and animation prompts.

Your story doesn't have to be a finished script. Something as simple as this works:

> A young swordsman walks through an abandoned village at night. He hears something behind him, turns around and discovers a creature emerging from the shadows.

Here's the instruction I'd give the assistant alongside that story:

> Read both attached skill files and follow their workflow throughout this project.I want to turn my story into a full-color 2D anime sequence in 16:9.Story: [Insert your story]Help me resolve any important creative details, then estimate a suitable duration and prepare the story breakdown for review. Preserve my original plot and dialogue. Ask before making changes that affect either.For this stage, only prepare the breakdown. Don't generate images or write generation prompts yet.

If you have a script, use that instead. Attach any character designs or existing manga pages you're already happy with. There's no reason to recreate them just to follow the workflow.

I'd keep the project in one chat, but also save the approved breakdown and images separately. Those are the materials you'll need when moving between image and video generation tools.

## 2. Break down your story before generating anything

One of the easiest mistakes to make is deciding that you want a 30-second anime and then trying to fit your entire story into those 30 seconds.

A character throwing a punch might take less than a second, while a character hesitating before throwing that punch might need three seconds. Both can be equally important to the story.

Let the story determine the duration. For the swordsman example, I'll use a quiet 14-second scene with no dialogue. The sound comes from a dark alley behind him on his right, and he reaches for his sword when he sees the creature.

Here's how we could break it down:

| Story moment | Estimated duration |
| --- | --- |
| Swordsman walks through the abandoned village | 3s |
| He hears something and stops walking | 2s |
| He slowly turns towards the sound | 3s |
| A creature emerges from the shadows | 4s |
| He reaches for his sword | 2s |
| Total | 14s |

Now comes an important part of this skill: dividing the story into three-panel manga groups. Each group becomes one manga page.

As a starting point, use 2–2.5 seconds per group for dense action, 2.5–3 seconds for regular movement, and 3–4 seconds for slower performances, suspense or reactions. These aren't strict limits. A 45-second action scene might need 20 pages; a slower scene may need far fewer.

Look at these two moments. In the example video, the rooftop jump takes roughly 2.5 seconds, while the fire reveal occupies around 4.5 seconds. Giving both the same duration would change how the scene feels.

Ask your assistant to turn the estimated duration into a storyboard:

> Break down our finalized story using the timing and storyboard guidelines in the skill. For each manga group, specify the start and end time, plot covered, left/center/right panel compositions, camera approach, action between panels, dialogue, sound and pauses. Include the starting and ending states. Adjust the group count based on action density rather than dividing the duration equally. Present the breakdown for review without generating anything.

For our 14-second scene, the visual part of the breakdown could look like this:

| Page / time | Left panel | Center panel | Right panel |
| --- | --- | --- | --- |
| 01 · 0–3s | Wide view of the village and the swordsman entering the street | Medium shot of him walking | He passes the mouth of a dark alley, which is now behind him on his right |
| 02 · 3–5s | Side view, swordsman mid-stride | Close-up of his forward foot planting on the pavement | His eyes shift to the right, body still facing forward |
| 03 · 5–8s | He begins looking over his right shoulder | His shoulders and torso turn | He faces the alley, staring into the darkness |
| 04 · 8–12s | Creature's silhouette inside the alley | It takes a step into the moonlight | Creature fully revealed, facing the swordsman |
| 05 · 12–14s | Swordsman watches the creature | His right hand moves towards his waist | Fingers close around the sword handle; blade stays sheathed |

Keep a separate column or notes for motion and sound. For example, Page 02 needs the sound of a stone shifting behind him, his footsteps stopping and a short listening pause. Those details don't need their own drawings.

For stories with dialogue, estimate how long the lines take to speak, including pauses and breathing. If a character talks while walking, don't count the walking and speaking time twice.

Before approving the breakdown, read it as if you're watching the scene. If a reaction feels rushed or an important action is missing, change the timing or add a group now. It's much easier to fix five rows in a table than five generated images.

## 3. Create character references

Describing a protagonist as a young swordsman wearing a black robe still leaves a lot of decisions for the image model - his facial features, hairstyle, body proportions, clothing details and even the design of his sword.

Instead of letting the model make these decisions every time, make them once.

Ask your assistant:

> Identify which characters, locations and props in our approved breakdown need their own visual references. Reuse any designs I've already selected. For missing character designs, write individual color image prompts specifying facial features, hairstyle, build, clothing, colors and identifying details. Show each character in a natural standing pose against a clean background, with a readable face and full body. Identify any additional character states that need separate references.

Use Nano Banana 3 to generate the missing images. Select the versions you like and share them back with the assistant. Avoid using an image of two characters together as the only identity reference for both.

Protagonist: character design and expression sheet.

Antagonist: character design and expression sheet.

For the swordsman scene, four visual references are enough to establish the characters, location and sword design:

| Reference | What I'd lock in |
| --- | --- |
| Swordsman.png | Young adult, tied-back dark hair, black robe, charcoal sash, sheathed sword at the left hip |
| Creature.png | Tall, lean creature with pale gray skin, elongated limbs and amber eyes |
| Village.png | Stone street, abandoned wooden houses, narrow alley and cool moonlight |
| Sword.png (if needed) | Black-wrapped handle, round metal guard and dark sheath, especially for close-ups |

Keep the character references in color. The manga will be black and white, but the animation needs an unambiguous color design. If you only have monochrome artwork, specify the actual colors separately.

You don't need a separate reference for every tree, rock or background object. Create one only when the element's identity matters across shots. The same goes for alternate character states: if a robe gets torn halfway through the story and stays torn, record that change; if nothing changes, don't generate another design.

