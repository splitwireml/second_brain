---
title: "Game Glossary: Multiplayer and Netcode"
created: "2026-12-16"
updated: "2026-12-16"
type: "concept"
tags: ["vibe-coding", "prompt-engineering", "terminology", "web-development"]
sources: ["raw/articles/xarticle-95-essential-game-dev-words-every-vibe-coder-shoul-2132415643630579765.md"]
---

# Game Glossary: Multiplayer and Netcode

## Execution contract and evidence boundary

Keep server authority, local prediction/reconciliation, remote interpolation, lag-compensated shot checks and rollback as distinct concepts, not proof of an implemented integrated netcode stack. The source contrasts WebSocket rooms with conditional WebRTC DataChannel use and requests fixed server ticks/smaller sync payloads. It supplies no protocol schema, tick value, security audit, deployment recipe or measured latency/bandwidth result.

All definitions and example prompts below are mechanically preserved from [[meta-alchemist]]'s December 14, 2026 local article; historical, capability and performance statements remain attributed and unverified. See [[playable-web-game-brief]] for the shared brief/polish loop and source context.

## Complete source definitions and prompt pairs

#6. Authoritative Server

In online games, the server holds the real score, health, and positions. Players only send button presses, which stops easy cheating and mix ups.

> Don't prompt: "Add online multiplayer so friends can fight each other."

> Prompt instead: "Use an Authoritative Server where players only send button inputs, and the server decides hits, health, and scores."

#12. Client-Side Prediction and Reconciliation

Online games feel slow if you wait for the server before moving. Prediction moves you right away, then gently lines you up if the server disagrees.

> Don't prompt: "Moving around in multiplayer feels super laggy."

> Prompt instead: "Add Client-Side Prediction so my character moves right when I press a key, then smoothly syncs with the server."

#23. Entity Interpolation

Showing other online players a tiny beat in the past so the game can glide smoothly between updates. Friends stop jumping around like ghosts.

> Don't prompt: "Other players look choppy and keep teleporting."

> Prompt instead: "Add Entity Interpolation for other online players so they glide smoothly between network updates instead of snapping around."

#46. Lag Compensation (Server Rewind)

Online players often have a small delay. The server peeks back a split second to check if their shot hit what they really saw.

> Don't prompt: "My friend with high ping keeps missing shots that looked dead on."

> Prompt instead: "Add Lag Compensation with a brief server rewind. Check online shots against what the shooter actually saw."

#68. Rollback Netcode

In fast two-player games, waiting on slow packets makes every button feel sticky. Rollback Netcode plays with zero wait, then fixes tiny slips behind the scenes.

> Don't prompt: "Our two-player match freezes whenever ping spikes."

> Prompt instead: "Use Rollback Netcode for online duels. Keep inputs instant on both screens and quietly fix tiny mismatches when late packets arrive."

#69. Rubber-Banding

In online games, Rubber-Banding snaps a lagging player backward and feels bad. In racing bots, light Rubber-Banding keeps races close until the last turn.

> Don't prompt: "Stop my player from snapping back online, and keep racing bots close."

> Prompt instead: "Fix online Rubber-Banding by blending small position fixes smoothly. For racing bots, add gentle catch-up speed that turns off near the finish."

#73. Snapshot and Delta Compression

Sending the whole map thirty times a second chokes home Wi-Fi. Snapshot and Delta Compression only sends the tiny pieces that moved since the last beat.

> Don't prompt: "My online room sends too much data and lags with 20 players."

> Prompt instead: "Use Snapshot and Delta Compression for online sync. Only send players and items that moved nearby so large matches stay light."

#77. Tick Rate

Tick Rate is how many times per second an online server updates the match. Keeping it steady stops busy lobbies from burning up the server.

> Don't prompt: "Make the online server update players and send positions to everyone."

> Prompt instead: "Run the online server on a steady Tick Rate. Step the match at a fixed pace and send clean updates on a regular beat."

#88. WebSocket vs. WebRTC DataChannel

WebSockets are simple, reliable, and great for almost every browser game. WebRTC DataChannel is for ultra-fast shooters where dropping one old packet beats waiting on it.

> Don't prompt: "What is the best way to sync multiplayer in a browser?"

> Prompt instead: "Start with WebSocket rooms for reliable, easy-to-host online play. Only switch live movement to WebRTC DataChannel if twitch speed demands it."

## Complete source prompt stacks

6. The Smooth Multiplayer Stack

```
Make online matches feel responsive and fair for every player:
- Run match rules and hit checks on an Authoritative Server on a steady Tick Rate.
- Add Client-Side Prediction so your own character moves the instant you press a key.
- Smooth out small sync fixes gently so players never feel harsh Rubber-Banding.
- Add Entity Interpolation so other players glide smoothly across your screen.
- Use Lag Compensation for fair shots at higher ping, and Delta Compression to keep packets small.
```
