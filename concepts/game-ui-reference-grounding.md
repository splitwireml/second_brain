---
title: "Game UI Reference Grounding"
created: 2026-12-22
updated: 2026-12-22
type: concept
tags: [ui-design, prompt-engineering, mcp, workflow]
sources: [raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md, raw/articles/opengame-game-ui-readme-2026-12-22.md]
related_entity: [[opengame-game-ui-database]]
author: [[0xrishi]]
---

# Game UI Reference Grounding

## Mechanism

Ground a coding agent's game-interface brief in explicit **game / screen type / art style** references, rather than asking for generic polish. [[0xrishi]] presents [[opengame-game-ui-database]] as the retrieval layer; the embedded earlier post supplies game-specific interaction criteria. This is a source-described reference-and-brief mechanism, not a demonstrated autonomous game-building pipeline. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

## Exact starter prompt and interface

The author's archived prompt is below; the short endpoint resolves to `https://gui.opengame.io/mcp`. This ingest did not add a server to any agent configuration. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

```text
Add the OpenGame Game UI Database as an MCP server named "opengame-gui". It is a remote HTTP server at https://t.co/WSIUlr8url and needs no API key. Add it to your own MCP settings, then use it to find reference screens by game, screen type or art style whenever we design game UI.
```

The documented handoff is reference selection → image/set inspection → reference returned to the coding agent: `search_screens` or `search_sets` → `get_set` / `get_screen`, with `get_gameplay_video` for motion references and `list_types` for valid filter vocabulary. A whole set keeps 5–15 screen roles in one visual style. `get_my_library` reads a human-saved collection with an OpenGame token; public retrieval and personal-library access have different auth requirements. Exact client/CLI/API examples are in [[opengame-game-ui-database]]. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

## Game UI is not ordinary web/SaaS UI

The embedded **December 3, 2026** post gives these criteria for loading screens, onboarding, menus and HUD interactions: ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

- Aim for the **look, feel and sound of a console game**, not a generic browser page.
- Use tasteful **interaction SFX on hovers and click-throughs**.
- Replace flat text CTAs and SaaS/web-style buttons with **rich, tactile buttons with depth**.
- Put **cinematic in-game backgrounds** behind menus/loading screens instead of static images or gradients.
- Treat these opening interactions as the player's first impression; the author's claim about perceived polish is not an independently measured quality result.

These criteria complement [[ui-design]] and the explicit HUD, safe-area, nine-slice and layering vocabulary in [[game-glossary-camera-ui-and-space]]; the reference database does not implement those behaviors by itself.

## Preserve the provenance distinction

OpenGame's pictures and clips are generated inspirations, **not screenshots or footage of the named released games**. The author mentions models on fal; the repository names Nano Banana 2 and Veo 3.1 Fast. The author separately points to **GAMEFEELINGS**, associated with `@metapreston`, for actual game clips via `https://x.com/metapreston/status/2132962129892475372`; that linked post/product was not independently examined in this ingest. Do not collapse generated mood references and documentary gameplay references into the same evidence category. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

## What the sampled demo shows

At approximately **24.291 s**, the source video shows a `Perihelion Steps` reference detail view with an image strip and selected image. At approximately **42.510 s**, the illustrative workspace `neon-arena / Retro 3D shooter references` groups cards under **HUD**, **Title screen**, and **Loadout**; a selected `Cinder Gulch Bounty Duel` thumbnail appears in a composer reading `Let’s aim for`, with `Auto`, `Opus`, and `Extra high` visible. These are sampled visual observations, not proof of a working MCP exchange, actual model execution, live gameplay or playtesting. No speech transcript was produced. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

![Sampled author demo frames](../raw/assets/opengame-game-ui-2135016470954271008-demo.jpg)

## Evidence boundaries

- Thread source: five chained author posts plus one separately preserved embedded quote; community replies are not author claims.
- Official docs describe the interfaces; only anonymous public read endpoints were tested, not agent installation or game production.
- The post's “no limits” does not erase the README's **300 requests/minute/address** or authenticated-library requirement.
- No game engine, asset-to-code conversion, generated executable UI, end-to-end implementation prompt beyond the MCP starter, or measured usability/agent-quality result is established.

## Related

- [[opengame-game-ui-database]] — concrete retrieval interfaces and catalogue schema
- [[0xrishi]] — source author
- [[ui-design]] — reference-based interaction quality
- [[game-glossary-camera-ui-and-space]] — precise game UI implementation vocabulary
