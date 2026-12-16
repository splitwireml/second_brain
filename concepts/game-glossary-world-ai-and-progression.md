---
title: "Game Glossary: World, AI and Progression"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: World, AI and Progression

## Execution contract and evidence boundary

Keep world construction, navigation, decision priorities and progression data distinct. Graybox and test sightlines before adding art; seeded generation supports replay, while weighted rewards/pity timers and the XP curve address progression. The source offers vocabulary and requested behavior, not a supplied map generator, balance table, behavior-tree implementation or measured retention result.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#2. A* (A-Star Pathfinding)

A smart way for enemies to find the shortest path around walls. Without it, they walk straight into corners and get stuck.

> Don't prompt: "Make enemies chase me around the map."

> Prompt instead: "Add A* pathfinding so enemies walk cleanly around walls. Update their path a few times per second."

#7. Behavior Tree

A simple decision tree for enemies. It lets them pick between fleeing, taking cover, or attacking in a clean order.

> Don't prompt: "Make smart enemies that patrol, chase, and hide when hurt."

> Prompt instead: "Build enemy AI as a Behavior Tree. Check priorities in order: hide when hurt, fight if they see you, else patrol."

#17. Data-Driven Config (Balance Tables)

Keeping all stats like health, speed, and damage in one clean list instead of burying numbers in code. Tuning your whole game takes seconds.

> Don't prompt: "Add four new enemy types with different speeds and health."

> Prompt instead: "Put all enemy stats into one Data-Driven Config table so I can add or rebalance enemies without touching game logic."

#22. ECS (Entity Component System)

Building game items from small reusable traits, like Health or Flammable, instead of giant nested class trees. Mixing mechanics stays easy.

> Don't prompt: "Create classes for players, enemies, turrets, and barrels."

> Prompt instead: "Use a simple ECS style where objects mix small traits like health, movement, and explosive instead of deep class trees."

#24. Event Bus

A central message board inside your code. Combat just announces "enemy defeated," and sound, score, sparks, and shake each react on their own.

> Don't prompt: "When an enemy dies, play a sound, add score, and shake the screen."

> Prompt instead: "Add an Event Bus so combat announces hits and defeats, while audio, score, particles, and camera shake listen separately."

#32. Grayboxing

Testing your whole level layout with plain gray blocks before making any art. You catch bad jump gaps and broken sightlines in minutes, not days.

> Don't prompt: "Build a full temple map with glowing runes, pillars, and fog."

> Prompt instead: "Start with a Grayboxing map made of plain colored blocks. Let us test jump gaps and sightlines before adding art."

#33. Heightmap Terrain

A simple grid of height numbers that turns a flat floor into rolling hills and valleys. Walking smoothly up and down slopes becomes fast and easy.

> Don't prompt: "Make a hilly island the player can walk over smoothly."

> Prompt instead: "Build the ground as Heightmap Terrain with a fast height lookup so characters walk smoothly up and down hills."

#43. Kill Plane and Trigger Volume

A Trigger Volume is an invisible zone that starts an event, like a checkpoint or boss fight. A Kill Plane catches anything that falls off the map and resets it cleanly.

> Don't prompt: "Respawn me if I fall off, and start the boss in the big room."

> Prompt instead: "Add a Kill Plane below the map for clean respawns and invisible Trigger Volumes for checkpoints and boss room entry."

#49. Loot Table and Weighted RNG

A clean reward table using simple weights instead of messy percentage branches. Adding a pity timer guarantees players get a rare drop after dry streaks.

> Don't prompt: "Make chests drop random common, rare, and legendary items."

> Prompt instead: "Use a Weighted RNG Loot Table for chest drops. Add a pity timer that guarantees a rare item after dry runs."

#53. NavMesh (Navigation Mesh)

A NavMesh marks every floor, ramp, and bridge a bot can walk on. Bots cut clean paths around pillars instead of walking in stiff steps.

> Don't prompt: "Let enemies walk around pillars and up ramps smoothly."

> Prompt instead: "Give enemies a NavMesh over walkable floors and ramps. Let them steer cleanly around pillars instead of zig-zagging."

#55. Noise (Perlin and Simplex)

Plain random numbers look like messy TV snow. Perlin and Simplex Noise make smooth hills, islands, clouds, and waves that flow together.

> Don't prompt: "Make a random island with water, sand, grass, and hills."

> Prompt instead: "Build the map with Perlin Noise so water, sand, grass, and hills blend into real shapes, not random dots."

#62. Procedural Generation and Seeded RNG

Procedural Generation builds fresh levels every run. Adding a Seeded RNG lets two players type the same short code to play the exact same map.

> Don't prompt: "Make a random dungeon layout every time I play."

> Prompt instead: "Use Procedural Generation with a Seeded RNG code. Show the seed on screen so friends can replay the exact same run."

#75. Steering Behaviors (Boids and Flocking)

Without spacing rules, twenty chasing enemies stack into one ugly blob. Steering Behaviors keep crowds spaced out, flowing, and flanking around you.

> Don't prompt: "Stop chasing enemies from stacking on top of each other."

> Prompt instead: "Add Steering Behaviors with Separation so chasing enemies keep personal space, fan out around cover, and never stack into one blob."

#78. Tilemap and Auto-Tiling

A Tilemap builds big 2D levels out of neat square blocks. Auto-Tiling checks neighboring tiles and picks the right corners and edges for you.

> Don't prompt: "Draw the dungeon walls from a grid and make the edges look nice."

> Prompt instead: "Build the level as a Tilemap with Auto-Tiling so walls pick the right corners, caps, and edges automatically."

#87. Waypoint and Patrol Graph

A Waypoint loop gives guards clean routes around halls and corners. Players can watch a guard pause, look around, and plan a smart sneak or ambush.

> Don't prompt: "Make guards walk around the map looking for me."

> Prompt instead: "Give guards a Waypoint Patrol route. Let them walk node to node, pause to scan ahead, chase on sight, and return if they lose you."

#89. XP Curve and Progression Pacing

An XP Curve sets how fast players level up. Early levels should pop fast in the first minute to hook you, then climb smoothly without a brick grind wall.

> Don't prompt: "Add an XP bar that gets harder each level."

> Prompt instead: "Add a smooth XP Curve where the first two levels pop fast, later levels climb gently, and each level-up offers three fun upgrade choices."
