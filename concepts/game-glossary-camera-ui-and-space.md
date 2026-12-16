---
title: "Game Glossary: Camera, UI and Space"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: Camera, UI and Space

## Execution contract and evidence boundary

Use explicit camera, coordinate and draw-order contracts: follow/look-ahead and FOV affect the view; local/world space and handedness/up-axis affect attachment and control; UI safe areas, nine-slice scaling, Y-sorting and render layers govern readability. The source gives no engine API, camera limits, device matrix or measured accessibility/compatibility results.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#8. Billboard

A flat label or effect in a 3D world that always turns to face your camera. Health bars and smoke stay clear from every angle.

> Don't prompt: "Put floating health bars over the 3D enemies."

> Prompt instead: "Make floating health bars and smoke puffs act as camera-facing Billboards so they always stay crisp and easy to read."

#11. Camera Follow and Look-Ahead

A calm camera that ignores tiny wiggles in the center and drifts slightly ahead of where you run or aim. You see danger before you run into it.

> Don't prompt: "Make the camera follow the player."

> Prompt instead: "Use smooth Camera Follow with a small center dead zone. Add gentle Look-Ahead so players see traps coming."

#21. Easing Functions

Motion curves that start fast and slow gently to a stop. They turn stiff, robotic sliding into crisp arcade polish.

> Don't prompt: "Slide the level-up card onto the screen."

> Prompt instead: "Use Easing Functions on menus and cards so they pop in fast with a soft settle and exit quickly."

#28. FOV Punch and Camera Zoom

Zooming out or widening the view slightly during a dash or speed boost. Players feel a real rush of speed right in their stomach.

> Don't prompt: "Make the sprint and dash feel faster."

> Prompt instead: "Add a brief FOV Punch that widens the view during dashes and eases back smoothly when the boost ends."

#36. HUD and Diegetic UI

HUD is the score and icons in the screen corners. Diegetic UI puts gauges right next to your character, like a small stamina ring under their feet.

> Don't prompt: "Show stamina, reload progress, and boss health on screen."

> Prompt instead: "Keep the HUD minimal in the corners, and show stamina and reload as Diegetic UI right beside the player character."

#40. Isometric and Orthographic View

A clean angled camera with parallel lines and zero wide-angle distortion. It gives action and strategy games that crisp, toy-like tabletop look.

> Don't prompt: "Give the game an angled top-down look like Hades."

> Prompt instead: "Set up an Isometric Orthographic camera angle with clean mouse-to-ground clicking so the arena reads like a sharp tabletop board."

#54. Nine-Slice (9-Slice) UI Scaling

Nine-Slice splits a menu frame into nine parts. The four corners stay sharp while only the middle stretches to fit any button size.

> Don't prompt: "Use this box art for all our buttons and popups."

> Prompt instead: "Use Nine-Slice scaling on all menu panels and buttons. Keep the corners sharp at every screen and box size."

#65. Quaternion (Stopping Spin Glitches)

Plain 3D angles can lock up or spin wild when you look straight up. A Quaternion keeps every 3D ship, turret, and camera turning smoothly.

> Don't prompt: "Turn the ship and 3D camera smoothly toward the target."

> Prompt instead: "Use a Quaternion for 3D turns so the ship and camera always take the shortest smooth path with no sudden flip."

#70. Scene Graph (Local vs. World Space)

A Scene Graph links parts like a hand to a body or a gun to a ship. Attached gear moves with you, while fired shots break free into the world.

> Don't prompt: "Stick a turret on the tank and fire shots from the barrel."

> Prompt instead: "Attach the turret as a child in the Scene Graph so it rides with the tank. Spawn fired shots freely in world space."

#80. UI Safe Area and Responsive Scaling

Phones have notches, rounded corners, and wildly different screen shapes. A UI Safe Area keeps buttons crisp and easy to tap on every phone and monitor.

> Don't prompt: "Make the game fit the whole window and work on phones."

> Prompt instead: "Add Responsive Scaling and a UI Safe Area so art stays crisp on high-res screens and buttons stay clear of phone notches."

#90. X/Y/Z Handedness and Up-Axis

Different game tools disagree on which way is up or forward. Naming your axis rules upfront stops backwards controls and upside-down models.

> Don't prompt: "Add 3D WASD movement and attach the sword facing forward."

> Prompt instead: "Lock one X/Y/Z Up-Axis rule across the whole project. Make sure forward movement, camera look, and attached weapons all face the same way."

#91. Yaw, Pitch, and Roll

Yaw turns left and right. Pitch looks up and down, and should stop before flipping over. Roll tilts sideways for fun ship banking or dash lean.

> Don't prompt: "Add mouse look and make the ship tilt when turning."

> Prompt instead: "Use Yaw to turn left and right, clamp Pitch so looking up or down never flips, and add a gentle Roll tilt when turning fast."

#92. Y-Sorting (2.5D Depth Order)

Y-Sorting draws characters and trees from top to bottom using their feet. Walk above a tree to step behind it. Walk below it to step cleanly in front.

> Don't prompt: "Make the player walk behind trees when above them and in front when below."

> Prompt instead: "Use Y-Sorting based on each object's foot line so characters pass naturally behind and in front of trees, pillars, and props."

#94. Z-Index and Render Layering

Naming clear draw layers beats guessing giant random numbers. Put ground first, then shadows, characters, effects, and menus on top every single time.

> Don't prompt: "Fix my damage numbers hiding behind trees and shadows covering the player."

> Prompt instead: "Set up named Render Layers in strict order: background, ground, shadows, characters, effects, and UI on top so nothing ever overlaps wrong."
