---
source_url: "https://x.com/meta_alchemist/status/2132415643630579765"
ingested: "2026-12-16"
sha256: "85772cea659c68144c83014d9b45ebd8e8d97cc03e4c0725de73d4237e92a598"
tweet_id: "2132415643630579765"
---
---
title: "95 Essential Game Dev Words Every Vibe Coder Should Know For  Better Prompting [FULL GUIDE]"
source: "x-bookmarks"
tweet_id: "2132415643630579765"
tweet_url: "https://x.com/meta_alchemist/status/2132415643630579765"
author_name: "Meta Alchemist"
author_handle: "@meta_alchemist"
tweet_date: "Mon Dec 14 10:01:22 +0000 2026"
bookmark_date: "2026-12-14"
content_type: "x_article"
character_count: 45369
retweet_count: 26
like_count: 184
external_urls:
  - "https://bg.vibevibe.fun)"
  - "https://bg.vibevibe.fun"
---

# 95 Essential Game Dev Words Every Vibe Coder Should Know For  Better Prompting [FULL GUIDE]

95 Essential Game Dev Words Every Vibe Coder Should Know For  Better Prompting [FULL GUIDE]

If you wanna vibe code better games, you just gotta learn more words. 

So that you can more specifically direct your LLMs, and get better results.

This guide will help you with that.

[Embedded Tweet: https://x.com/i/status/2132279637657235527]

I vibe coded Vibe Vibers Battlegrounds (https://bg.vibevibe.fun) on a livestream. We had a playable demo in 48 minutes. Getting it to feel polished took much longer of course, and these words will help you especially when you wanna make your game better.

In season one of Vibe Vibers Battlegrounds, 6,595 players logged 26,649 hours across 56,767 matches. Players bought 280 Battle Passes.

[Embedded Tweet: https://x.com/i/status/2128090734196850787]

You only get there when a game feels right.

Most people who vibe code a game quickly find out that it's not polished and smooth enough.

Here is the trick: AI does not make stiff/unpolished games because it cannot code. But it skips the key nuances in many parts. What's missing after prompt is playing your game a lot, and the right keywords to polish it.

That is why I put this A to Z list together. They will help you a ton.

Also the 6 simple prompt stacks will combine certain game dev pipeline loops together, to take your game to the next level.

Make sure to save this article, as it will help you in every single game you vibe code pretty much.

Here is what's inside this guide:

- All 95 key game words (#1 to #95) from A to Z, in plain English.

- 95 simple Don't prompt / Prompt instead pairs you can copy for any game, any genre, and any AI tool.

- 24 short visual clips so you can see the before and after right away.

- 6 simple prompt stacks at the end to fix feel, combat, speed, and looks in one go.

## How to Use This Guide in 3 Simple Steps

You do not need to memorize all 95 words. Keep this page open next to Claude, Cursor, Codex, or Lovable.

When something feels off in your game, follow these 3 steps:

1. Name the one word. Pick the exact game word for the fix you want, like Coyote Time or Hitstop.

2. Say what the player sees or feels. Use plain words, like "a brief freeze on big hits" or "let me jump a split second late."

3. Keep the rest safe. Tell the AI not to change your speed, score, or art, and let you toggle the change off to compare.

Here is how that looks in practice:

> Don't prompt: "Make sword hits feel way better."

> Prompt instead: "Add a short Hitstop pause when a hit lands, plus a bright flash and sparks so each blow feels heavy."

Short. Clear. No math or engine jargon. It works in 2D, 3D, mobile, or browser games.

Now let us walk through all 95 words from A to Z.

## A: Walls, Paths, Sound, and Fair Rules

#1. AABB (Axis-Aligned Bounding Box)

An invisible box drawn around a player, wall, or coin. It lets the game spot hits fast without heavy math.

> Don't prompt: "Make the player stop when they bump into walls."

> Prompt instead: "Use AABB hit boxes slightly smaller than each character. Add a debug key so I can see them."

#2. A* (A-Star Pathfinding)

A smart way for enemies to find the shortest path around walls. Without it, they walk straight into corners and get stuck.

> Don't prompt: "Make enemies chase me around the map."

> Prompt instead: "Add A* pathfinding so enemies walk cleanly around walls. Update their path a few times per second."

#3. Animation Blending and Root Motion

Blending fades smoothly from one move to the next, like running into a jump. Root Motion matches foot speed to ground speed so characters do not slide on ice.

> Don't prompt: "Make character animations look less stiff."

> Prompt instead: "Add smooth Animation Blending between idle, run, and jump. Match foot speed to move speed so characters never slide."

#4. Asset Atlas (Sprite Sheet)

One single image that holds all your icons or frames side by side. Loading one sheet is much faster than loading fifty small files.

> Don't prompt: "Load all the walk frames and coins."

> Prompt instead: "Pack the character frames and icons into one Asset Atlas sprite sheet so the game loads fast and animates smoothly."

#5. Audio Pooling and Pitch Randomization

Audio Pooling lets rapid sounds overlap without cutting off. Slight random pitch shifts keep footsteps and shots from sounding like a robot.

> Don't prompt: "Play a sound every time the player shoots."

> Prompt instead: "Use Audio Pooling with slight Pitch Randomization on shots and hits so fast sounds overlap cleanly and never sound robotic."

#6. Authoritative Server

In online games, the server holds the real score, health, and positions. Players only send button presses, which stops easy cheating and mix ups.

> Don't prompt: "Add online multiplayer so friends can fight each other."

> Prompt instead: "Use an Authoritative Server where players only send button inputs, and the server decides hits, health, and scores."

## B: Smart Enemies, Soft Glow, and Fast Checks

#7. Behavior Tree

A simple decision tree for enemies. It lets them pick between fleeing, taking cover, or attacking in a clean order.

> Don't prompt: "Make smart enemies that patrol, chase, and hide when hurt."

> Prompt instead: "Build enemy AI as a Behavior Tree. Check priorities in order: hide when hurt, fight if they see you, else patrol."

#8. Billboard

A flat label or effect in a 3D world that always turns to face your camera. Health bars and smoke stay clear from every angle.

> Don't prompt: "Put floating health bars over the 3D enemies."

> Prompt instead: "Make floating health bars and smoke puffs act as camera-facing Billboards so they always stay crisp and easy to read."

#9. Bloom and Tone Mapping

Bloom adds a soft glow around bright lights and lasers. Tone Mapping keeps bright colors rich so the screen never washes out to pure white.

> Don't prompt: "Make the glowing shots and lights look cooler."

> Prompt instead: "Add gentle Bloom and Tone Mapping so bright shots and pickups glow softly without washing out the screen or menus."

#10. Broadphase vs. Narrowphase

A fast two-step hit check. Broadphase skips far-away items right away, so the game only checks exact hits on things that are close.

> Don't prompt: "My game slows down when lots of bullets are on screen."

> Prompt instead: "Split hit detection into Broadphase and Narrowphase checks so the game skips distant items and stays smooth with big crowds."

## C: Great Cameras and the Secret to Good Jumps

#11. Camera Follow and Look-Ahead

A calm camera that ignores tiny wiggles in the center and drifts slightly ahead of where you run or aim. You see danger before you run into it.

> Don't prompt: "Make the camera follow the player."

> Prompt instead: "Use smooth Camera Follow with a small center dead zone. Add gentle Look-Ahead so players see traps coming."

#12. Client-Side Prediction and Reconciliation

Online games feel slow if you wait for the server before moving. Prediction moves you right away, then gently lines you up if the server disagrees.

> Don't prompt: "Moving around in multiplayer feels super laggy."

> Prompt instead: "Add Client-Side Prediction so my character moves right when I press a key, then smoothly syncs with the server."

#13. Collision Layers

Simple group tags that tell the game what can hit what. Your own shots pass safely through teammates and still hit walls and foes.

> Don't prompt: "Make player bullets hit enemies, not the player or coins."

> Prompt instead: "Set up Collision Layers for players, enemies, walls, shots, and pickups so friendly bullets pass cleanly through teammates."

#14. Coyote Time

A tiny grace window right after you walk off a ledge where jump still works. Named after cartoons where a character hovers for a beat before falling.

> Don't prompt: "Make jumping off ledges feel less unfair."

> Prompt instead: "Add Coyote Time so pressing jump a split second after walking off a ledge still triggers a normal jump."

#15. Culling

Skipping draw work for anything the camera cannot see. Your game stays fast even on huge maps full of trees and props.

> Don't prompt: "My big map lags even though I only see a tiny part."

> Prompt instead: "Add Culling so the game skips drawing tiles, props, and enemies that sit outside the player's current screen view."

## D: Same Speed on Every Screen

#16. Damping and Spring Physics

Moving menus, cameras, or recoil like a real spring instead of a stiff timer. Things bounce gently and stay smooth even when you interrupt them.

> Don't prompt: "Make the menu popups and weapon recoil feel bouncier."

> Prompt instead: "Drive menu popups and weapon recoil with Spring Physics so they snap in fast with a tiny, smooth bounce."

#17. Data-Driven Config (Balance Tables)

Keeping all stats like health, speed, and damage in one clean list instead of burying numbers in code. Tuning your whole game takes seconds.

> Don't prompt: "Add four new enemy types with different speeds and health."

> Prompt instead: "Put all enemy stats into one Data-Driven Config table so I can add or rebalance enemies without touching game logic."

#18. Deadzone and Radial Input

Ignoring tiny thumbstick bumps near center so characters stop drifting on their own. Radial clamping keeps gentle pushes smooth in every direction.

> Don't prompt: "Add gamepad and mobile joystick movement."

> Prompt instead: "Add a circular Deadzone to joystick movement so small thumb bumps never cause drift and slow walking still feels smooth."

#19. Delta Time (dt)

The exact time since the last frame. Tying speed to Delta Time keeps your game fair on slow laptops and fast monitors alike.

> Don't prompt: "Move the character right when I hold D."

> Prompt instead: "Use clamped Delta Time for all movement. Keep move speed identical on slow laptops and fast screens."

#20. Draw Call Batching

Every time your game asks the screen to draw a new shape, it takes work. Batching groups matching items together so hundreds draw at once.

> Don't prompt: "Put 500 trees and rocks across the island."

> Prompt instead: "Use Draw Call Batching on matching trees and rocks. Draw them in groups so the whole forest runs smooth."

## E: Smooth Motion and Clean Code

#21. Easing Functions

Motion curves that start fast and slow gently to a stop. They turn stiff, robotic sliding into crisp arcade polish.

> Don't prompt: "Slide the level-up card onto the screen."

> Prompt instead: "Use Easing Functions on menus and cards so they pop in fast with a soft settle and exit quickly."

#22. ECS (Entity Component System)

Building game items from small reusable traits, like Health or Flammable, instead of giant nested class trees. Mixing mechanics stays easy.

> Don't prompt: "Create classes for players, enemies, turrets, and barrels."

> Prompt instead: "Use a simple ECS style where objects mix small traits like health, movement, and explosive instead of deep class trees."

#23. Entity Interpolation

Showing other online players a tiny beat in the past so the game can glide smoothly between updates. Friends stop jumping around like ghosts.

> Don't prompt: "Other players look choppy and keep teleporting."

> Prompt instead: "Add Entity Interpolation for other online players so they glide smoothly between network updates instead of snapping around."

#24. Event Bus

A central message board inside your code. Combat just announces "enemy defeated," and sound, score, sparks, and shake each react on their own.

> Don't prompt: "When an enemy dies, play a sound, add score, and shake the screen."

> Prompt instead: "Add an Event Bus so combat announces hits and defeats, while audio, score, particles, and camera shake listen separately."

## F: Stopping Weird Action Bugs

#25. Finite State Machine (FSM)

Giving a character one clear state at a time, like Idle, Run, Jump, or Stunned. It stops bugs where a stunned player can still attack or dash.

> Don't prompt: "Let the player dash, attack, and get stunned."

> Prompt instead: "Put player actions into a Finite State Machine with clear states so getting stunned cleanly blocks attacking or dashing."

#26. Fixed Timestep

Running physics in tiny, even time slices no matter how fast the screen draws. Your jump height stays identical every single time, even during hiccups.

> Don't prompt: "Sometimes the player jumps higher or clips through floors when my browser lags."

> Prompt instead: "Use a Fixed Timestep for physics updates so jumps and collisions behave the exact same way even when frames dip."

#27. Fog and Atmospheric Depth

Softly fading far objects into the sky color. Your foreground stands out fast, and distant map edges never pop in out of nowhere.

> Don't prompt: "Make the background look less noisy and add atmosphere."

> Prompt instead: "Add soft Distance Fog matched to the sky color. Fade distant scenery gently so the action stays clear."

#28. FOV Punch and Camera Zoom

Zooming out or widening the view slightly during a dash or speed boost. Players feel a real rush of speed right in their stomach.

> Don't prompt: "Make the sprint and dash feel faster."

> Prompt instead: "Add a brief FOV Punch that widens the view during dashes and eases back smoothly when the boost ends."

## G: Making Games Feel Alive

#29. Game Feel (Juice)

Stacking small sensory rewards on every action: a brief pause, a flash, a sound, and sparks. It turns a dry test into a toy you want to keep clicking.

> Don't prompt: "The combat works, make it feel more fun."

> Prompt instead: "Add a Game Feel juice pass to hits with a brief flash, sparks, slight screen shake, and punchy hit sounds."

#30. Game Loop

The clean three-step heartbeat of every frame: read inputs, update the world, then draw the screen. Keeping these steps separate stops weird timing glitches.

> Don't prompt: "Move the player whenever a key event fires."

> Prompt instead: "Organize the game around a clean Game Loop that reads held inputs first, updates the game second, and draws last."

#31. Garbage Collection Stutter

Tiny random freezes that happen when your game creates and trashes thousands of short-lived items per second. Reusing memory makes those hiccups vanish.

> Don't prompt: "My game runs smooth but freezes for a split second every few seconds."

> Prompt instead: "Fix Garbage Collection Stutter by reusing bullet, spark, and helper objects instead of creating new ones every single frame."

#32. Grayboxing

Testing your whole level layout with plain gray blocks before making any art. You catch bad jump gaps and broken sightlines in minutes, not days.

> Don't prompt: "Build a full temple map with glowing runes, pillars, and fog."

> Prompt instead: "Start with a Grayboxing map made of plain colored blocks. Let us test jump gaps and sightlines before adding art."

## H: Fair Hits and Crunchy Impact

#33. Heightmap Terrain

A simple grid of height numbers that turns a flat floor into rolling hills and valleys. Walking smoothly up and down slopes becomes fast and easy.

> Don't prompt: "Make a hilly island the player can walk over smoothly."

> Prompt instead: "Build the ground as Heightmap Terrain with a fast height lookup so characters walk smoothly up and down hills."

#34. Hitbox vs. Hurtbox

Splitting danger zones from body zones. Make the player's vulnerable Hurtbox a little smaller than their art so near-misses feel heroic, not cheap.

> Don't prompt: "Hurt the player when enemies touch them, and hurt enemies on sword swings."

> Prompt instead: "Use separate Hitbox and Hurtbox shapes, with a forgiving smaller player Hurtbox and an attack Hitbox active only mid-swing."

#35. Hitstop (Freeze Frames)

Freezing the action for a tiny fraction of a second right when a big hit lands. It is the fastest way to make attacks feel heavy and strong.

> Don't prompt: "Make heavy hits feel stronger."

> Prompt instead: "Add a brief Hitstop freeze when heavy hits or finishes land, while keeping camera shake and sparks moving."

#36. HUD and Diegetic UI

HUD is the score and icons in the screen corners. Diegetic UI puts gauges right next to your character, like a small stamina ring under their feet.

> Don't prompt: "Show stamina, reload progress, and boss health on screen."

> Prompt instead: "Keep the HUD minimal in the corners, and show stamina and reload as Diegetic UI right beside the player character."

## I: Forgiveness and Huge Crowds

#37. I-Frames (Invulnerability Frames)

A brief blink window after taking damage, or during a dodge roll, where you cannot get hit again. It stops enemies from draining your whole health bar in one second.

> Don't prompt: "Make the player lose health on touch and dodge through bullets."

> Prompt instead: "Add I-Frames after taking damage with a clear blink effect, plus brief dodge-roll I-Frames so players never melt instantly."

#38. Input Buffering

Remembering a button press for a split second before you land or finish a move, then firing it right away. Your controls never feel like they ate your tap.

> Don't prompt: "Make jumping right as I touch the ground feel more responsive."

> Prompt instead: "Add Input Buffering so pressing jump or attack just before landing fires right away on the first ready frame."

#39. Instanced Rendering

Drawing thousands of copies of one shape, like grass blades or stars, in a single pass. Your world looks lush without slowing down phones or laptops.

> Don't prompt: "Add 1,500 grass tufts and glowing crystals across the map."

> Prompt instead: "Use Instanced Rendering for repeated grass, trees, and crystals so hundreds of copies draw together at smooth speed."

#40. Isometric and Orthographic View

A clean angled camera with parallel lines and zero wide-angle distortion. It gives action and strategy games that crisp, toy-like tabletop look.

> Don't prompt: "Give the game an angled top-down look like Hades."

> Prompt instead: "Set up an Isometric Orthographic camera angle with clean mouse-to-ground clicking so the arena reads like a sharp tabletop board."

## J: Killing Stutter and Floaty Jumps

#41. Jank and Frame Pacing

A game can say 60 FPS and still feel rough if one frame stalls every second. Good Frame Pacing keeps every single frame steady and even.

> Don't prompt: "The counter says 60 FPS but scrolling still feels stuttery."

> Prompt instead: "Check Frame Pacing to remove Jank, preload art before play starts, and flag any frame spikes over 20 milliseconds."

#42. Jump Arc and Asymmetric Gravity

Real gravity feels painfully slow in games. Great platformers rise cleanly, hang lightly at the top, and fall twice as fast so landings feel crisp.

> Don't prompt: "Add jumping with gravity."

> Prompt instead: "Tune the Jump Arc with Asymmetric Gravity. Fall faster than you rise, with a tiny hang at the peak."

## K: Clean Respawns and Real Impact

#43. Kill Plane and Trigger Volume

A Trigger Volume is an invisible zone that starts an event, like a checkpoint or boss fight. A Kill Plane catches anything that falls off the map and resets it cleanly.

> Don't prompt: "Respawn me if I fall off, and start the boss in the big room."

> Prompt instead: "Add a Kill Plane below the map for clean respawns and invisible Trigger Volumes for checkpoints and boss room entry."

#44. Kinematic vs. Dynamic Body

Kinematic bodies follow your controls directly, like players and lifts. Dynamic bodies tumble and bounce from forces, like crates and barrels.

> Don't prompt: "Put physics on the player, elevators, and wooden crates."

> Prompt instead: "Make the player and lifts Kinematic Bodies for crisp control. Keep crates as Dynamic Bodies players can kick around."

#45. Knockback and Hitstun

Knockback shoves a target back when struck. Hitstun briefly stops them from swinging back, so landing a hit feels strong and stops their attack.

> Don't prompt: "Make enemies react when I hit them."

> Prompt instead: "Add directional Knockback and brief Hitstun on melee hits so struck enemies slide back and their current swing gets interrupted."

## L: Fair Online Shots and Smooth Drains

#46. Lag Compensation (Server Rewind)

Online players often have a small delay. The server peeks back a split second to check if their shot hit what they really saw.

> Don't prompt: "My friend with high ping keeps missing shots that looked dead on."

> Prompt instead: "Add Lag Compensation with a brief server rewind. Check online shots against what the shooter actually saw."

#47. Lerp and Frame-Independent Damp

Smoothly gliding a camera or health bar toward a new value. Making it frame-independent keeps that glide identical on every monitor.

> Don't prompt: "Make the camera and health bar glide smoothly."

> Prompt instead: "Use Frame-Independent Damp on the camera and health bar. Keep the glide speed identical on every screen."

#48. LOD (Level of Detail)

Swapping detailed objects up close for simpler shapes far away. Big open maps stay crisp near you without bogging down the frame rate.

> Don't prompt: "My 3D map drops frames when I look across the whole island."

> Prompt instead: "Add three-tier LOD models for trees and buildings. Show simpler shapes far away while keeping nearby ones sharp."

#49. Loot Table and Weighted RNG

A clean reward table using simple weights instead of messy percentage branches. Adding a pity timer guarantees players get a rare drop after dry streaks.

> Don't prompt: "Make chests drop random common, rare, and legendary items."

> Prompt instead: "Use a Weighted RNG Loot Table for chest drops. Add a pity timer that guarantees a rare item after dry runs."

## M: Sharp Pixels, Wall Slides, and Bright Glow

#50. Mipmaps and Texture Filtering

Texture Filtering picks if art stays crisp and blocky or looks soft and smooth. Mipmaps keep far floors from flickering like TV static.

> Don't prompt: "My pixel art looks blurry and the far floor flickers."

> Prompt instead: "Use crisp Nearest Texture Filtering for my pixel art. Turn on Mipmaps for far floors so they stay smooth."

#51. Move-and-Slide

Move-and-Slide lets your player glide along walls when they move at an angle. Without it, you stick to walls like tape.

> Don't prompt: "Stop the player from walking through walls."

> Prompt instead: "Use Move-and-Slide for walls. Let the player glide past corners and doors instead of getting stuck."

#52. Multiplicative and Additive Blending

Additive Blending stacks bright light so sparks and lasers glow hot. Multiplicative Blending adds clean dark shadows over a scene.

> Don't prompt: "Make the lasers and fires glow brighter on the dark floor."

> Prompt instead: "Use Additive Blending on sparks and lasers so overlaps glow bright. Use Multiplicative Blending for soft floor shadows."

## N: Smart Paths, Clean Menus, and Real Worlds

#53. NavMesh (Navigation Mesh)

A NavMesh marks every floor, ramp, and bridge a bot can walk on. Bots cut clean paths around pillars instead of walking in stiff steps.

> Don't prompt: "Let enemies walk around pillars and up ramps smoothly."

> Prompt instead: "Give enemies a NavMesh over walkable floors and ramps. Let them steer cleanly around pillars instead of zig-zagging."

#54. Nine-Slice (9-Slice) UI Scaling

Nine-Slice splits a menu frame into nine parts. The four corners stay sharp while only the middle stretches to fit any button size.

> Don't prompt: "Use this box art for all our buttons and popups."

> Prompt instead: "Use Nine-Slice scaling on all menu panels and buttons. Keep the corners sharp at every screen and box size."

#55. Noise (Perlin and Simplex)

Plain random numbers look like messy TV snow. Perlin and Simplex Noise make smooth hills, islands, clouds, and waves that flow together.

> Don't prompt: "Make a random island with water, sand, grass, and hills."

> Prompt instead: "Build the map with Perlin Noise so water, sand, grass, and hills blend into real shapes, not random dots."

## O: Smooth Pools, Jump-Through Ledges, and Clean Shadows

#56. Object Pooling

Making and deleting hundreds of bullets each second makes games hitch. Object Pooling keeps a small reuse tray ready so combat stays smooth.

> Don't prompt: "Spawn sparks on every hit and fire fast bullets."

> Prompt instead: "Use Object Pooling for bullets, sparks, and popups. Reuse them from a fixed pool so fast action never hitches."

#57. One-Way Platform

A One-Way Platform lets you jump right up through a ledge from below. You still land on top, and you can press down to drop back off.

> Don't prompt: "Add ledges the player can jump up through and stand on."

> Prompt instead: "Make these ledges One-Way Platforms. Let the player jump up through them, land on top, and press down plus jump to drop."

#58. Outline and Shadow Bias

A crisp Outline helps your hero pop off busy floors. Shadow Bias is a tiny tweak that removes ugly zebra stripes from 3D shadows.

> Don't prompt: "The shadows look striped and enemies blend into the floor."

> Prompt instead: "Tune Shadow Bias to remove striped shadow lines. Add a clean Outline and ground shadow under every hero and enemy."

## P: Layered Depth, Trails, Real Surfaces, and Shareable Runs

#59. Parallax Scrolling

Parallax moves far backgrounds slower than the ground under your feet. Even a flat 2D world feels deep and alive right away.

> Don't prompt: "Add a layered city sky behind the player."

> Prompt instead: "Add four-layer Parallax Scrolling behind the player. Move the far sky slow, mid buildings faster, and the ground at full speed."

#60. Particle Emitter and Trail Renderer

A Particle Emitter bursts dust on landing and sparks on hits. A Trail Renderer draws a sleek ribbon behind fast swings, dashes, and shots.

> Don't prompt: "Add cool effects when the player jumps, swings, and shoots."

> Prompt instead: "Add a Particle Emitter for jump dust and hit sparks. Add a soft Trail Renderer behind fast swings and shots."

#61. PBR (Physically Based Rendering)

PBR gives 3D stuff simple real-world dials for shiny metal or rough stone. Your scene stops looking like cheap plastic under every light.

> Don't prompt: "Make the metal armor and stone walls look more real."

> Prompt instead: "Use PBR materials across the scene. Keep stone rough and dull, make metal bright and reflective, and let cores glow."

#62. Procedural Generation and Seeded RNG

Procedural Generation builds fresh levels every run. Adding a Seeded RNG lets two players type the same short code to play the exact same map.

> Don't prompt: "Make a random dungeon layout every time I play."

> Prompt instead: "Use Procedural Generation with a Seeded RNG code. Show the seed on screen so friends can replay the exact same run."

#63. Projectile Leading and Homing

Projectile Leading aims slightly ahead of a moving player so turrets feel smart. Homing curves a shot slowly so skilled players can still dodge it.

> Don't prompt: "Make enemy turrets aim better and add tracking rockets."

> Prompt instead: "Give turrets light Projectile Leading so they aim ahead of movement. Give rockets slow-turning Homing so players can still dodge them."

## Q: Fast Crowd Checks and Smooth 3D Turns

#64. Quadtree and Spatial Hash Grid

Checking every bullet against every enemy kills frame rate fast. A Quadtree or Spatial Hash Grid only checks things sitting in the same map zone.

> Don't prompt: "My game gets slow when 200 enemies and bullets are on screen."

> Prompt instead: "Use a Spatial Hash Grid to group nearby enemies and bullets. Only check hits inside close cells so big crowds stay smooth."

#65. Quaternion (Stopping Spin Glitches)

Plain 3D angles can lock up or spin wild when you look straight up. A Quaternion keeps every 3D ship, turret, and camera turning smoothly.

> Don't prompt: "Turn the ship and 3D camera smoothly toward the target."

> Prompt instead: "Use a Quaternion for 3D turns so the ship and camera always take the shortest smooth path with no sudden flip."

## R: Sightlines, Edge Glow, Rollback, and Smooth Catch-Up

#66. Raycasting and Spherecast

Raycasting shoots a quick unseen line to test sightlines or instant shots. A Spherecast sweeps a wide ball so wide swings and ground checks never miss.

> Don't prompt: "Check if the guard can see the player, and make the laser hit fast."

> Prompt instead: "Use Raycasting to block guard sight behind walls and land instant laser shots. Use a wider Spherecast for clean ground checks."

#67. Rim Light (Edge Glow)

Rim Light puts a soft glow around the outer edge of a hero or item. Players spot friends, foes, and loot in a split second.

> Don't prompt: "Make players and pickups easier to spot in the dark room."

> Prompt instead: "Add a soft Rim Light around every hero, foe, and pickup. Color it by team or item type so shapes pop fast."

#68. Rollback Netcode

In fast two-player games, waiting on slow packets makes every button feel sticky. Rollback Netcode plays with zero wait, then fixes tiny slips behind the scenes.

> Don't prompt: "Our two-player match freezes whenever ping spikes."

> Prompt instead: "Use Rollback Netcode for online duels. Keep inputs instant on both screens and quietly fix tiny mismatches when late packets arrive."

#69. Rubber-Banding

In online games, Rubber-Banding snaps a lagging player backward and feels bad. In racing bots, light Rubber-Banding keeps races close until the last turn.

> Don't prompt: "Stop my player from snapping back online, and keep racing bots close."

> Prompt instead: "Fix online Rubber-Banding by blending small position fixes smoothly. For racing bots, add gentle catch-up speed that turns off near the finish."

## S: Attached Gear, Camera Shake, Squash, and Living Swarms

#70. Scene Graph (Local vs. World Space)

A Scene Graph links parts like a hand to a body or a gun to a ship. Attached gear moves with you, while fired shots break free into the world.

> Don't prompt: "Stick a turret on the tank and fire shots from the barrel."

> Prompt instead: "Attach the turret as a child in the Scene Graph so it rides with the tank. Spawn fired shots freely in world space."

#71. Screen Shake (Trauma-Based)

Random jiggle feels cheap and hurts your eyes. Trauma-Based Screen Shake scales smoothly from a light tap on small hits to a big punch on boss blasts.

> Don't prompt: "Shake the screen when stuff blows up."

> Prompt instead: "Add Trauma-Based Screen Shake that builds on impact and fades fast. Keep small hits crisp, big blasts punchy, and include an off switch."

#72. Shader (Custom GPU Effects)

A Shader is a tiny fast effect that runs straight on your graphics chip. It lets water ripple, shields pulse, and beaten foes burn into ash smoothly.

> Don't prompt: "Make dead enemies fade into glowing ash and make the water wave."

> Prompt instead: "Use a simple Shader to dissolve beaten foes with a bright ember edge, and gently wave the water surface at full speed."

#73. Snapshot and Delta Compression

Sending the whole map thirty times a second chokes home Wi-Fi. Snapshot and Delta Compression only sends the tiny pieces that moved since the last beat.

> Don't prompt: "My online room sends too much data and lags with 20 players."

> Prompt instead: "Use Snapshot and Delta Compression for online sync. Only send players and items that moved nearby so large matches stay light."

#74. Squash and Stretch

Squash and Stretch makes a hero pull tall on takeoff and squish wide on landing. Even a plain square feels bouncy, playful, and alive.

> Don't prompt: "Make the jumping character feel more alive and bouncy."

> Prompt instead: "Add Squash and Stretch anchored at the character's feet. Stretch tall on jump, squash wide on landing, and spring back to normal."

#75. Steering Behaviors (Boids and Flocking)

Without spacing rules, twenty chasing enemies stack into one ugly blob. Steering Behaviors keep crowds spaced out, flowing, and flanking around you.

> Don't prompt: "Stop chasing enemies from stacking on top of each other."

> Prompt instead: "Add Steering Behaviors with Separation so chasing enemies keep personal space, fan out around cover, and never stack into one blob."

## T: Fair Boss Warnings, Server Ticks, Smart Tiles, and Solid Walls

#76. Telegraphing and Anticipation

Telegraphing gives players a clear half-second cue before a heavy hit lands. A windup glow or floor ring makes every dodge feel fair and fun.

> Don't prompt: "Make the boss lunge and slam the ground for big damage."

> Prompt instead: "Add clear Telegraphing to boss hits: a short crouch, glowing floor danger zone, and sound cue before the strike, then a brief rest."

#77. Tick Rate

Tick Rate is how many times per second an online server updates the match. Keeping it steady stops busy lobbies from burning up the server.

> Don't prompt: "Make the online server update players and send positions to everyone."

> Prompt instead: "Run the online server on a steady Tick Rate. Step the match at a fixed pace and send clean updates on a regular beat."

#78. Tilemap and Auto-Tiling

A Tilemap builds big 2D levels out of neat square blocks. Auto-Tiling checks neighboring tiles and picks the right corners and edges for you.

> Don't prompt: "Draw the dungeon walls from a grid and make the edges look nice."

> Prompt instead: "Build the level as a Tilemap with Auto-Tiling so walls pick the right corners, caps, and edges automatically."

#79. Tunneling and CCD (Continuous Collision)

Tunneling happens when a super fast bullet skips straight past a thin wall between frames. CCD checks the full path in between so fast shots always hit.

> Don't prompt: "Fast bullets and dashes keep going right through thin walls!"

> Prompt instead: "Stop Tunneling with Continuous Collision Detection (CCD). Check the full path from last frame to now so fast shots never pass through walls."

## U: Clean Phone Layouts, Fair Diagonals, and Flowing Surfaces

#80. UI Safe Area and Responsive Scaling

Phones have notches, rounded corners, and wildly different screen shapes. A UI Safe Area keeps buttons crisp and easy to tap on every phone and monitor.

> Don't prompt: "Make the game fit the whole window and work on phones."

> Prompt instead: "Add Responsive Scaling and a UI Safe Area so art stays crisp on high-res screens and buttons stay clear of phone notches."

#81. Unit Vector (Diagonal Normalization)

If you do not cap diagonal movement, holding up and right makes players move 41% faster. Turning movement into a Unit Vector keeps every direction the same speed.

> Don't prompt: "Let the player move in eight directions with WASD."

> Prompt instead: "Normalize movement into a Unit Vector so walking diagonally moves at the exact same speed as walking straight."

#82. UV Mapping and Scrolling UVs

UV Mapping wraps a flat picture onto a 3D shape. Scrolling UVs slides that picture along to make rivers, belts, and glowing shields flow for free.

> Don't prompt: "Make the lava rivers and moving belts look like they flow."

> Prompt instead: "Use Scrolling UVs on belts, lava, and energy walls so their textures flow smoothly without moving any extra objects."

## V: Short Hops, Snappy Weight, and Instant Hit Proof

#83. Variable Jump Height

Tap jump for a quick little hop. Hold jump for a full high leap. Cutting upward speed when the player lets go gives tight air control.

> Don't prompt: "Let the player do small hops or big jumps."

> Prompt instead: "Add Variable Jump Height. Let a quick tap do a small hop and a longer hold reach full jump height."

#84. Velocity, Acceleration, and Friction

Starting and stopping in a single frame feels stiff like a robot. Adding quick Acceleration and crisp Friction gives your hero snappy weight without feeling icy.

> Don't prompt: "Make movement feel snappy with a bit of weight."

> Prompt instead: "Tune movement with fast Acceleration, crisp stopping Friction, extra turn speed when reversing, and lighter control in midair."

#85. VFX Hit Flash and Damage Numbers

Flashing a hit foe bright white for a split second tells you the shot landed. Floating Damage Numbers make big hits and crits feel electric.

> Don't prompt: "Show when enemies take damage and how much I hit for."

> Prompt instead: "Add a brief white VFX Hit Flash on every hit. Pop clean floating Damage Numbers that arc up, with bold gold numbers on crits."

## W: Smart Wave Pacing, Guard Loops, and Online Connections

#86. Wave Spawner and AI Director

Dropping one enemy every two seconds gets dull fast. A Wave Spawner and AI Director mix squads into tense peaks and brief breathers so every run feels alive.

> Don't prompt: "Spawn more enemies as time goes on."

> Prompt instead: "Build a Wave Spawner with an AI Director. Alternate busy combat bursts with short breathers, cap active foes, and show a spawn warning first."

#87. Waypoint and Patrol Graph

A Waypoint loop gives guards clean routes around halls and corners. Players can watch a guard pause, look around, and plan a smart sneak or ambush.

> Don't prompt: "Make guards walk around the map looking for me."

> Prompt instead: "Give guards a Waypoint Patrol route. Let them walk node to node, pause to scan ahead, chase on sight, and return if they lose you."

#88. WebSocket vs. WebRTC DataChannel

WebSockets are simple, reliable, and great for almost every browser game. WebRTC DataChannel is for ultra-fast shooters where dropping one old packet beats waiting on it.

> Don't prompt: "What is the best way to sync multiplayer in a browser?"

> Prompt instead: "Start with WebSocket rooms for reliable, easy-to-host online play. Only switch live movement to WebRTC DataChannel if twitch speed demands it."

## X: Hooked Leveling and Fixing Backwards 3D Models

#89. XP Curve and Progression Pacing

An XP Curve sets how fast players level up. Early levels should pop fast in the first minute to hook you, then climb smoothly without a brick grind wall.

> Don't prompt: "Add an XP bar that gets harder each level."

> Prompt instead: "Add a smooth XP Curve where the first two levels pop fast, later levels climb gently, and each level-up offers three fun upgrade choices."

#90. X/Y/Z Handedness and Up-Axis

Different game tools disagree on which way is up or forward. Naming your axis rules upfront stops backwards controls and upside-down models.

> Don't prompt: "Add 3D WASD movement and attach the sword facing forward."

> Prompt instead: "Lock one X/Y/Z Up-Axis rule across the whole project. Make sure forward movement, camera look, and attached weapons all face the same way."

## Y: Camera Angles and Walking Behind Trees

#91. Yaw, Pitch, and Roll

Yaw turns left and right. Pitch looks up and down, and should stop before flipping over. Roll tilts sideways for fun ship banking or dash lean.

> Don't prompt: "Add mouse look and make the ship tilt when turning."

> Prompt instead: "Use Yaw to turn left and right, clamp Pitch so looking up or down never flips, and add a gentle Roll tilt when turning fast."

#92. Y-Sorting (2.5D Depth Order)

Y-Sorting draws characters and trees from top to bottom using their feet. Walk above a tree to step behind it. Walk below it to step cleanly in front.

> Don't prompt: "Make the player walk behind trees when above them and in front when below."

> Prompt instead: "Use Y-Sorting based on each object's foot line so characters pass naturally behind and in front of trees, pillars, and props."

## Z: No Flickering Decals, Clean Layers, and Silky Loops

#93. Z-Buffer and Z-Fighting

Z-Fighting happens when two flat 3D surfaces sit at the exact same height. They fight over which one is in front and flicker in ugly stripes.

> Don't prompt: "My floor rugs and blast marks keep flickering when I move the camera."

> Prompt instead: "Fix Z-Fighting by lifting floor decals a tiny bit above the ground so flat marks and rugs never flicker when the camera moves."

#94. Z-Index and Render Layering

Naming clear draw layers beats guessing giant random numbers. Put ground first, then shadows, characters, effects, and menus on top every single time.

> Don't prompt: "Fix my damage numbers hiding behind trees and shadows covering the player."

> Prompt instead: "Set up named Render Layers in strict order: background, ground, shadows, characters, effects, and UI on top so nothing ever overlaps wrong."

#95. Zero-Allocation Hot Loop

Creating fresh throwaway items every single frame forces the browser to pause and clean up trash. A Zero-Allocation Hot Loop reuses scratch memory so phones stay silky smooth.

> Don't prompt: "Make my game run smoother on phones without random pauses."

> Prompt instead: "Clean up the main update loop into a Zero-Allocation Hot Loop. Reuse objects and pools instead of creating fresh throwaway data every frame."

## 6 Copy-Paste Prompt Stacks (Use in Any Game)

One keyword fixes one thing. Putting five together in one clear prompt makes an AI build feel like a real game on the first try.

Pick the stack that fits your game. Paste it in, play the result, and tweak from there.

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

2. The Instant Game Feel ("Juice") Stack

```
Run a Game Feel pass on every attack and hit:
- Add a brief Hitstop pause on heavy strikes so hits feel weighty.
- Add Trauma-Based Screen Shake that scales with hit power and includes an off switch.
- Flash hit foes bright white with a VFX Hit Flash and pop clear floating Damage Numbers.
- Add directional Knockback and brief Hitstun so hits interrupt enemy windups.
- Add a pooled Particle Emitter for hit sparks and a sleek Trail Renderer behind fast swings.
- Play sound effects through an Audio Pool with slight Pitch Randomization so hits never sound robotic.
```

3. The Fair Combat Stack

```
Make combat clear, readable, and fair for the player:
- Run player and enemy actions through a clean Finite State Machine so stunned characters cannot attack or dash.
- Separate Hitboxes and Hurtboxes so the player's body feels forgiving while attack swings feel crisp.
- Use Collision Layers so player shots hit foes and walls but never hit teammates or pickups.
- Add brief I-Frames with a clear blink after taking damage so players never die in one frame.
- Give heavy enemy attacks clear Telegraphing with a short windup glow and danger zone before impact.
```

4. The Smooth 60 FPS Stack

```
Make the game run silky smooth on both laptops and phones:
- Use Delta Time and a Fixed Timestep so game speed and jump height match on every screen.
- Put bullets, sparks, and popups into Object Pools to kill random Garbage Collection hitches.
- Keep the main update step a Zero-Allocation Hot Loop that reuses memory instead of making trash every frame.
- Use a Spatial Hash Grid to check nearby hits only, and use CCD so fast shots never skip through walls.
- Add Culling so off-screen rooms and props do not waste draw work.
```

5. The Instant-Beauty Visual Stack

```
Upgrade visual clarity so characters and action pop right off the screen:
- Use PBR materials with clear matte stone, shiny metal, and bright glowing pickups.
- Add subtle Bloom and clean Tone Mapping so bright sparks glow without washing out the screen.
- Add soft Distance Fog so far backgrounds fade back and foreground action stays sharp.
- Add a crisp Rim Light and clean ground shadow under every hero, enemy, and item.
- Tune Shadow Bias to stop striped shadows, and lift floor decals slightly to prevent Z-Fighting.
```

6. The Smooth Multiplayer Stack

```
Make online matches feel responsive and fair for every player:
- Run match rules and hit checks on an Authoritative Server on a steady Tick Rate.
- Add Client-Side Prediction so your own character moves the instant you press a key.
- Smooth out small sync fixes gently so players never feel harsh Rubber-Banding.
- Add Entity Interpolation so other players glide smoothly across your screen.
- Use Lag Compensation for fair shots at higher ping, and Delta Compression to keep packets small.
```

## Play All 24 Interactive Labs Free

Reading a keyword is a great start. Playing with it makes it stick for good.

You can toggle Hitstop on and off yourself. You can race a slow screen against a fast screen with Delta Time. You can drag characters behind walls and watch Raycasts snap in real time.

We put the full 95-term interactive Gaming Dictionary online for free. It has an instant A to Z sidebar, category filters, all 24 live browser labs, and one-click Copy Prompt buttons on every card.

- Feel These Systems in a Live Game: Jump into a match of Vibe Vibers Battlegrounds at https://bg.vibevibe.fun. Play with the vibe vibers crew and feel every hitbox, camera, rim light, and netcode trick live in your browser.

Don't forget to bookmark this guide before your next builds.

Hope you build really dope games, good luck!
