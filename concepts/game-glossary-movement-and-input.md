---
title: "Game Glossary: Movement and Input"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: Movement and Input

## Execution contract and evidence boundary

Treat the named movement terms as a controlled tuning brief: preserve speed and other game rules, compare with the change toggled off, and play-test takeoff, landing, ledges, walls and joystick drift. The stack combines movement, forgiveness and visual deformation; it supplies no engine-specific implementation or numeric tuning constants.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#14. Coyote Time

A tiny grace window right after you walk off a ledge where jump still works. Named after cartoons where a character hovers for a beat before falling.

> Don't prompt: "Make jumping off ledges feel less unfair."

> Prompt instead: "Add Coyote Time so pressing jump a split second after walking off a ledge still triggers a normal jump."

#16. Damping and Spring Physics

Moving menus, cameras, or recoil like a real spring instead of a stiff timer. Things bounce gently and stay smooth even when you interrupt them.

> Don't prompt: "Make the menu popups and weapon recoil feel bouncier."

> Prompt instead: "Drive menu popups and weapon recoil with Spring Physics so they snap in fast with a tiny, smooth bounce."

#18. Deadzone and Radial Input

Ignoring tiny thumbstick bumps near center so characters stop drifting on their own. Radial clamping keeps gentle pushes smooth in every direction.

> Don't prompt: "Add gamepad and mobile joystick movement."

> Prompt instead: "Add a circular Deadzone to joystick movement so small thumb bumps never cause drift and slow walking still feels smooth."

#38. Input Buffering

Remembering a button press for a split second before you land or finish a move, then firing it right away. Your controls never feel like they ate your tap.

> Don't prompt: "Make jumping right as I touch the ground feel more responsive."

> Prompt instead: "Add Input Buffering so pressing jump or attack just before landing fires right away on the first ready frame."

#42. Jump Arc and Asymmetric Gravity

Real gravity feels painfully slow in games. Great platformers rise cleanly, hang lightly at the top, and fall twice as fast so landings feel crisp.

> Don't prompt: "Add jumping with gravity."

> Prompt instead: "Tune the Jump Arc with Asymmetric Gravity. Fall faster than you rise, with a tiny hang at the peak."

#44. Kinematic vs. Dynamic Body

Kinematic bodies follow your controls directly, like players and lifts. Dynamic bodies tumble and bounce from forces, like crates and barrels.

> Don't prompt: "Put physics on the player, elevators, and wooden crates."

> Prompt instead: "Make the player and lifts Kinematic Bodies for crisp control. Keep crates as Dynamic Bodies players can kick around."

#47. Lerp and Frame-Independent Damp

Smoothly gliding a camera or health bar toward a new value. Making it frame-independent keeps that glide identical on every monitor.

> Don't prompt: "Make the camera and health bar glide smoothly."

> Prompt instead: "Use Frame-Independent Damp on the camera and health bar. Keep the glide speed identical on every screen."

#51. Move-and-Slide

Move-and-Slide lets your player glide along walls when they move at an angle. Without it, you stick to walls like tape.

> Don't prompt: "Stop the player from walking through walls."

> Prompt instead: "Use Move-and-Slide for walls. Let the player glide past corners and doors instead of getting stuck."

#57. One-Way Platform

A One-Way Platform lets you jump right up through a ledge from below. You still land on top, and you can press down to drop back off.

> Don't prompt: "Add ledges the player can jump up through and stand on."

> Prompt instead: "Make these ledges One-Way Platforms. Let the player jump up through them, land on top, and press down plus jump to drop."

#74. Squash and Stretch

Squash and Stretch makes a hero pull tall on takeoff and squish wide on landing. Even a plain square feels bouncy, playful, and alive.

> Don't prompt: "Make the jumping character feel more alive and bouncy."

> Prompt instead: "Add Squash and Stretch anchored at the character's feet. Stretch tall on jump, squash wide on landing, and spring back to normal."

#81. Unit Vector (Diagonal Normalization)

If you do not cap diagonal movement, holding up and right makes players move 41% faster. Turning movement into a Unit Vector keeps every direction the same speed.

> Don't prompt: "Let the player move in eight directions with WASD."

> Prompt instead: "Normalize movement into a Unit Vector so walking diagonally moves at the exact same speed as walking straight."

#83. Variable Jump Height

Tap jump for a quick little hop. Hold jump for a full high leap. Cutting upward speed when the player lets go gives tight air control.

> Don't prompt: "Let the player do small hops or big jumps."

> Prompt instead: "Add Variable Jump Height. Let a quick tap do a small hop and a longer hold reach full jump height."

#84. Velocity, Acceleration, and Friction

Starting and stopping in a single frame feels stiff like a robot. Adding quick Acceleration and crisp Friction gives your hero snappy weight without feeling icy.

> Don't prompt: "Make movement feel snappy with a bit of weight."

> Prompt instead: "Tune movement with fast Acceleration, crisp stopping Friction, extra turn speed when reversing, and lighter control in midair."

## Complete source prompt stacks

1. The Crisp Platformer Stack

```
Upgrade player movement so jumping feels tight and fun:
- Use fast Acceleration and crisp stopping Friction, with slightly lighter control in midair.
- Give the Jump Arc light upward lift and heavier falling gravity so jumps never feel floaty.
- Add Variable Jump Height so quick taps do short hops and holds reach full height.
- Add brief Coyote Time after leaving a ledge and Input Buffering just before landing.
- Support One-Way Platforms you can jump up through and drop down from.
- Add Squash and Stretch anchored at the feet on takeoff and landing.
```
