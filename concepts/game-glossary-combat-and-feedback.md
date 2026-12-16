---
title: "Game Glossary: Combat and Feedback"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: Combat and Feedback

## Execution contract and evidence boundary

Separate action legality and fair hit detection from sensory feedback: state machines, collision layers, hurtboxes, I-Frames and telegraphs govern combat, while hitstop, shake, sound, trails and flashes communicate it. Preserve the source's off switch and pooled audio/particles; neither a visual effect nor a prompt proves fair or performant combat.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#5. Audio Pooling and Pitch Randomization

Audio Pooling lets rapid sounds overlap without cutting off. Slight random pitch shifts keep footsteps and shots from sounding like a robot.

> Don't prompt: "Play a sound every time the player shoots."

> Prompt instead: "Use Audio Pooling with slight Pitch Randomization on shots and hits so fast sounds overlap cleanly and never sound robotic."

#13. Collision Layers

Simple group tags that tell the game what can hit what. Your own shots pass safely through teammates and still hit walls and foes.

> Don't prompt: "Make player bullets hit enemies, not the player or coins."

> Prompt instead: "Set up Collision Layers for players, enemies, walls, shots, and pickups so friendly bullets pass cleanly through teammates."

#25. Finite State Machine (FSM)

Giving a character one clear state at a time, like Idle, Run, Jump, or Stunned. It stops bugs where a stunned player can still attack or dash.

> Don't prompt: "Let the player dash, attack, and get stunned."

> Prompt instead: "Put player actions into a Finite State Machine with clear states so getting stunned cleanly blocks attacking or dashing."

#29. Game Feel (Juice)

Stacking small sensory rewards on every action: a brief pause, a flash, a sound, and sparks. It turns a dry test into a toy you want to keep clicking.

> Don't prompt: "The combat works, make it feel more fun."

> Prompt instead: "Add a Game Feel juice pass to hits with a brief flash, sparks, slight screen shake, and punchy hit sounds."

#34. Hitbox vs. Hurtbox

Splitting danger zones from body zones. Make the player's vulnerable Hurtbox a little smaller than their art so near-misses feel heroic, not cheap.

> Don't prompt: "Hurt the player when enemies touch them, and hurt enemies on sword swings."

> Prompt instead: "Use separate Hitbox and Hurtbox shapes, with a forgiving smaller player Hurtbox and an attack Hitbox active only mid-swing."

#35. Hitstop (Freeze Frames)

Freezing the action for a tiny fraction of a second right when a big hit lands. It is the fastest way to make attacks feel heavy and strong.

> Don't prompt: "Make heavy hits feel stronger."

> Prompt instead: "Add a brief Hitstop freeze when heavy hits or finishes land, while keeping camera shake and sparks moving."

#37. I-Frames (Invulnerability Frames)

A brief blink window after taking damage, or during a dodge roll, where you cannot get hit again. It stops enemies from draining your whole health bar in one second.

> Don't prompt: "Make the player lose health on touch and dodge through bullets."

> Prompt instead: "Add I-Frames after taking damage with a clear blink effect, plus brief dodge-roll I-Frames so players never melt instantly."

#45. Knockback and Hitstun

Knockback shoves a target back when struck. Hitstun briefly stops them from swinging back, so landing a hit feels strong and stops their attack.

> Don't prompt: "Make enemies react when I hit them."

> Prompt instead: "Add directional Knockback and brief Hitstun on melee hits so struck enemies slide back and their current swing gets interrupted."

#60. Particle Emitter and Trail Renderer

A Particle Emitter bursts dust on landing and sparks on hits. A Trail Renderer draws a sleek ribbon behind fast swings, dashes, and shots.

> Don't prompt: "Add cool effects when the player jumps, swings, and shoots."

> Prompt instead: "Add a Particle Emitter for jump dust and hit sparks. Add a soft Trail Renderer behind fast swings and shots."

#63. Projectile Leading and Homing

Projectile Leading aims slightly ahead of a moving player so turrets feel smart. Homing curves a shot slowly so skilled players can still dodge it.

> Don't prompt: "Make enemy turrets aim better and add tracking rockets."

> Prompt instead: "Give turrets light Projectile Leading so they aim ahead of movement. Give rockets slow-turning Homing so players can still dodge them."

#66. Raycasting and Spherecast

Raycasting shoots a quick unseen line to test sightlines or instant shots. A Spherecast sweeps a wide ball so wide swings and ground checks never miss.

> Don't prompt: "Check if the guard can see the player, and make the laser hit fast."

> Prompt instead: "Use Raycasting to block guard sight behind walls and land instant laser shots. Use a wider Spherecast for clean ground checks."

#71. Screen Shake (Trauma-Based)

Random jiggle feels cheap and hurts your eyes. Trauma-Based Screen Shake scales smoothly from a light tap on small hits to a big punch on boss blasts.

> Don't prompt: "Shake the screen when stuff blows up."

> Prompt instead: "Add Trauma-Based Screen Shake that builds on impact and fades fast. Keep small hits crisp, big blasts punchy, and include an off switch."

#76. Telegraphing and Anticipation

Telegraphing gives players a clear half-second cue before a heavy hit lands. A windup glow or floor ring makes every dodge feel fair and fun.

> Don't prompt: "Make the boss lunge and slam the ground for big damage."

> Prompt instead: "Add clear Telegraphing to boss hits: a short crouch, glowing floor danger zone, and sound cue before the strike, then a brief rest."

#85. VFX Hit Flash and Damage Numbers

Flashing a hit foe bright white for a split second tells you the shot landed. Floating Damage Numbers make big hits and crits feel electric.

> Don't prompt: "Show when enemies take damage and how much I hit for."

> Prompt instead: "Add a brief white VFX Hit Flash on every hit. Pop clean floating Damage Numbers that arc up, with bold gold numbers on crits."

#86. Wave Spawner and AI Director

Dropping one enemy every two seconds gets dull fast. A Wave Spawner and AI Director mix squads into tense peaks and brief breathers so every run feels alive.

> Don't prompt: "Spawn more enemies as time goes on."

> Prompt instead: "Build a Wave Spawner with an AI Director. Alternate busy combat bursts with short breathers, cap active foes, and show a spawn warning first."

## Complete source prompt stacks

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
