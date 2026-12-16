---
title: "Game Glossary: Runtime and Performance"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: Runtime and Performance

## Execution contract and evidence boundary

Separate update timing from drawing and collision cost: delta time/fixed stepping/game-loop order address simulation, pools and zero-allocation loops address churn, spatial partitioning and broad/narrow phases reduce candidate checks, CCD covers fast motion, and batching/culling reduce draw work. The title Smooth 60 FPS is a requested goal, not a measured outcome; preserve the source's 20-millisecond spike flag and all example object counts.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#1. AABB (Axis-Aligned Bounding Box)

An invisible box drawn around a player, wall, or coin. It lets the game spot hits fast without heavy math.

> Don't prompt: "Make the player stop when they bump into walls."

> Prompt instead: "Use AABB hit boxes slightly smaller than each character. Add a debug key so I can see them."

#10. Broadphase vs. Narrowphase

A fast two-step hit check. Broadphase skips far-away items right away, so the game only checks exact hits on things that are close.

> Don't prompt: "My game slows down when lots of bullets are on screen."

> Prompt instead: "Split hit detection into Broadphase and Narrowphase checks so the game skips distant items and stays smooth with big crowds."

#15. Culling

Skipping draw work for anything the camera cannot see. Your game stays fast even on huge maps full of trees and props.

> Don't prompt: "My big map lags even though I only see a tiny part."

> Prompt instead: "Add Culling so the game skips drawing tiles, props, and enemies that sit outside the player's current screen view."

#19. Delta Time (dt)

The exact time since the last frame. Tying speed to Delta Time keeps your game fair on slow laptops and fast monitors alike.

> Don't prompt: "Move the character right when I hold D."

> Prompt instead: "Use clamped Delta Time for all movement. Keep move speed identical on slow laptops and fast screens."

#20. Draw Call Batching

Every time your game asks the screen to draw a new shape, it takes work. Batching groups matching items together so hundreds draw at once.

> Don't prompt: "Put 500 trees and rocks across the island."

> Prompt instead: "Use Draw Call Batching on matching trees and rocks. Draw them in groups so the whole forest runs smooth."

#26. Fixed Timestep

Running physics in tiny, even time slices no matter how fast the screen draws. Your jump height stays identical every single time, even during hiccups.

> Don't prompt: "Sometimes the player jumps higher or clips through floors when my browser lags."

> Prompt instead: "Use a Fixed Timestep for physics updates so jumps and collisions behave the exact same way even when frames dip."

#30. Game Loop

The clean three-step heartbeat of every frame: read inputs, update the world, then draw the screen. Keeping these steps separate stops weird timing glitches.

> Don't prompt: "Move the player whenever a key event fires."

> Prompt instead: "Organize the game around a clean Game Loop that reads held inputs first, updates the game second, and draws last."

#31. Garbage Collection Stutter

Tiny random freezes that happen when your game creates and trashes thousands of short-lived items per second. Reusing memory makes those hiccups vanish.

> Don't prompt: "My game runs smooth but freezes for a split second every few seconds."

> Prompt instead: "Fix Garbage Collection Stutter by reusing bullet, spark, and helper objects instead of creating new ones every single frame."

#41. Jank and Frame Pacing

A game can say 60 FPS and still feel rough if one frame stalls every second. Good Frame Pacing keeps every single frame steady and even.

> Don't prompt: "The counter says 60 FPS but scrolling still feels stuttery."

> Prompt instead: "Check Frame Pacing to remove Jank, preload art before play starts, and flag any frame spikes over 20 milliseconds."

#56. Object Pooling

Making and deleting hundreds of bullets each second makes games hitch. Object Pooling keeps a small reuse tray ready so combat stays smooth.

> Don't prompt: "Spawn sparks on every hit and fire fast bullets."

> Prompt instead: "Use Object Pooling for bullets, sparks, and popups. Reuse them from a fixed pool so fast action never hitches."

#64. Quadtree and Spatial Hash Grid

Checking every bullet against every enemy kills frame rate fast. A Quadtree or Spatial Hash Grid only checks things sitting in the same map zone.

> Don't prompt: "My game gets slow when 200 enemies and bullets are on screen."

> Prompt instead: "Use a Spatial Hash Grid to group nearby enemies and bullets. Only check hits inside close cells so big crowds stay smooth."

#79. Tunneling and CCD (Continuous Collision)

Tunneling happens when a super fast bullet skips straight past a thin wall between frames. CCD checks the full path in between so fast shots always hit.

> Don't prompt: "Fast bullets and dashes keep going right through thin walls!"

> Prompt instead: "Stop Tunneling with Continuous Collision Detection (CCD). Check the full path from last frame to now so fast shots never pass through walls."

#95. Zero-Allocation Hot Loop

Creating fresh throwaway items every single frame forces the browser to pause and clean up trash. A Zero-Allocation Hot Loop reuses scratch memory so phones stay silky smooth.

> Don't prompt: "Make my game run smoother on phones without random pauses."

> Prompt instead: "Clean up the main update loop into a Zero-Allocation Hot Loop. Reuse objects and pools instead of creating fresh throwaway data every frame."

## Complete source prompt stacks

4. The Smooth 60 FPS Stack

```
Make the game run silky smooth on both laptops and phones:
- Use Delta Time and a Fixed Timestep so game speed and jump height match on every screen.
- Put bullets, sparks, and popups into Object Pools to kill random Garbage Collection hitches.
- Keep the main update step a Zero-Allocation Hot Loop that reuses memory instead of making trash every frame.
- Use a Spatial Hash Grid to check nearby hits only, and use CCD so fast shots never skip through walls.
- Add Culling so off-screen rooms and props do not waste draw work.
```
