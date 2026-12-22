---
title: "OpenGame Game UI Database"
created: 2026-12-22
updated: 2026-12-22
type: entity
tags: [product, mcp, api, cli]
sources: [raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md, raw/articles/opengame-game-ui-readme-2026-12-22.md, raw/articles/opengame-game-ui-catalogue-2026-12-22.md, raw/articles/opengame-game-ui-license-2026-12-22.md, raw/articles/opengame-game-ui-api-probes-2026-12-22.md]
---

# OpenGame Game UI Database

## What it is

A reference database announced by [[0xrishi]] for people and coding agents designing game interfaces. It supplies game-inspired screen sets and short generated gameplay-like clips, not a game engine, executable UI component kit, or documentary footage of released games. Site: https://opengame.io/gui; documentation/catalogue repository: https://github.com/opengamehq/game-ui-database. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

The repository identifies **Nano Banana 2** for original screen pictures and **Veo 3.1 Fast** for generated clips; the author mentions generation through [[fal-ai]]. These are publisher/author provenance statements, not independently audited generation traces. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

## Evidence and access boundaries — 2026-12-22

- Anonymous `GET /v1/types`, `GET /v1/sets?limit=1`, and `GET /v1/search?limit=1` returned HTTP 200 without an account, token or API key. Their returned totals were **15,112 screens**, **1,574 sets**, and **1,574 sets with video**. These are live service-reported totals, not an independent enumeration of every asset. ^[raw/articles/opengame-game-ui-api-probes-2026-12-22.md]
- The announcement's **15,000+ references / 1,500+ legendary games** is source wording. The verified response counts sets, not distinct inspiration-game titles; those quantities must not be equated. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-api-probes-2026-12-22.md]
- The post says **“no limits”**, but the README explicitly documents **300 requests per minute per address**. Preserve the discrepancy; the published rate limit was not load-tested. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]
- No-account/no-key access applies to the public catalogue. Personal saved-library retrieval is separate: `get_my_library`, `gui library`, and `GET /v1/library` use an OpenGame token/login; the endpoint requires read scope and `Authorization: Bearer`. No personal library or authentication flow was tested. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]
- MCP/client configuration and CLI examples below are **documented, not installed or executed**. Video frame inspection is not an end-to-end agent integration test. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md] ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

## MCP interface

Server name: `opengame-gui`; remote HTTP endpoint: `https://gui.opengame.io/mcp`. The endpoint resolved from the author's short link; a HEAD request returned 405, which is a method-specific observation, not proof that the MCP service is unavailable. No MCP initialization was performed. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

| Documented tool | Role |
|---|---|
| `search_screens` | Search game/name/label, type, style, genre, platform, era or point of view |
| `search_sets` | Retrieve whole same-style reference sets |
| `get_set` | All screens in one set, in order |
| `get_screen` | One screen's details and picture for agent inspection |
| `get_gameplay_video` | Clip variants at 1080p, 720p, small preview, plus poster |
| `get_my_library` | Saved sets/screens with the user's OpenGame token |
| `list_types` | Accepted filter values and counts |

Results expose image URLs at widths **1920, 960 and 480** and a human-facing page. The documented unknown-filter response suggests intended values so the agent can ask again. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

Repository client examples, archived rather than executed: ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

```sh
claude mcp add --transport http opengame-gui https://gui.opengame.io/mcp
gemini mcp add --transport http opengame-gui https://gui.opengame.io/mcp
```

Cursor `.cursor/mcp.json`:
```json
{ "mcpServers": { "opengame-gui": { "url": "https://gui.opengame.io/mcp" } } }
```

Codex `~/.codex/config.toml`:
```toml
[mcp_servers.opengame-gui]
url = "https://gui.opengame.io/mcp"
```

VS Code `.vscode/mcp.json`:
```json
{ "servers": { "opengame-gui": { "type": "http", "url": "https://gui.opengame.io/mcp" } } }
```

## CLI and read-only HTTP API

```sh
npx @opengamehq/cli gui search inventory --style pixel-art
npx @opengamehq/cli gui sets zelda
npx @opengamehq/cli gui get harbor-dash --out refs --video
```

`gui types` lists filter values; `gui videos` lists clips; `gui library` reads saved references after `opengame login`. Each list supplies a command for its next page. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

API base: `https://gui.opengame.io`. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

| GET endpoint | Documented result |
|---|---|
| `/v1/search` | Screens |
| `/v1/sets` | Sets |
| `/v1/sets/{set}` | One set and all its screens |
| `/v1/sets/{set}/{screen}` | One screen |
| `/v1/videos` | Sets with clips |
| `/v1/types` | Categories, screen types, styles, genres, platforms, eras, views |
| `/v1/library` | Personal library; read-scoped bearer token |
| `/catalogue.json` | Whole catalogue, described as about 2 MB / 0.7 MB compressed |

Filters: `q`, `type`, `category`, `style`, `genre`, `platform`, `era`, `view`; pagination: `limit`, `offset`. Comma-separated values such as `type=hud,inventory` accept keys or labels case-insensitively. Unrecognized values/parameters are returned through `not_understood`, `did_you_mean` and `hint`; those error branches were not exercised. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

```sh
curl "https://gui.opengame.io/v1/search?q=zelda&type=inventory"
curl "https://gui.opengame.io/v1/sets?style=pixel-art&era=1990s"
curl "https://gui.opengame.io/v1/sets/harbor-dash"
curl "https://gui.opengame.io/v1/types"
curl -s "https://gui.opengame.io/v1/search?q=zelda&type=inventory&limit=100" | jq -r '.results[].image'
```

## Asset and catalogue contracts

Docs describe **5–15 same-style screens per set**, **1920×1080 WebP** pictures, and one **six-second 1920×1080 clip with sound** per set. Declared taxonomy: 29 screen types in 8 categories, 10 styles, 10 genres, 7 platform families. Live `/v1/types` additionally returned 5 eras and 5 views. Asset dimensions and generation provenance were not exhaustively verified. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md] ^[raw/articles/opengame-game-ui-api-probes-2026-12-22.md]

Screen-type groups: Start (title, main menu, save/load, loading); In play (gameplay, HUD, dialogue, pause); Setup (mode/level, character/team, lobby, briefing/rules); Gear (loadout, inventory, garage/hangar, shop/crafting, customization); Growth (skills/abilities, party/roster, progression); World (maps, quests/objectives, journal/codex); Outcome (results, leaderboards/records, replay/photo); System (settings, tutorial/training, editors/management). Exact machine keys are available through `list_types` or `/v1/types`. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

Picture paths are `/i/<set>/<screen>.<hash>.1920.webp`, with `.960.webp` and `.480.webp` variants. A strip is `/i/<set>/strip.<hash>.160.webp`; videos are `/v/<set>/<hash>.1080.mp4`, `.720.mp4`, or silent `.480.mp4`; the first frame is `.poster.webp`. `?download=1` requests a named attachment. Hash-bearing names are documented as immutable cache addresses. ^[raw/articles/opengame-game-ui-readme-2026-12-22.md] ^[raw/articles/opengame-game-ui-catalogue-2026-12-22.md]

Catalogue keys: root `version`, `generatedAt`, `atlas`, `sets`; set `s` slug, `n` title, `r` inspiration game, `rs` inspiration slug, `f` franchise, `a` style, `g` genres, `d` look description, `y` year, `p` platforms, `v` view, `c` six-hex average colour, `k` strip hash, `m` clip, `x` ordered screens. Clip `m` contains `s` screen, `h` file hash, `d` seconds, `a` sound flag; screen objects use `s`, `t`, `l`, `h`. Strips are 160×90 per screen; the atlas is 80×45 per set, with its `columns`, `width`, `height`, hash `k` and file `/atlas.<atlas.k>.80.avif`. ^[raw/articles/opengame-game-ui-catalogue-2026-12-22.md]

## Project-stated licence

Database licence **v1.1, 20 December 2026** covers pictures, clips, catalogue and other data: free reference/model inputs/own products are permitted; paid resale or paid repackaging of the pictures/clips/catalogue is restricted, and substantial redistribution carries the licence and NOTICE. It does not grant third-party game or trademark rights. Repository code, where present, has a separate MIT licence. This records the project's stated terms, not an independent rights determination. ^[raw/articles/opengame-game-ui-license-2026-12-22.md]

## Related

- [[0xrishi]] — source author and embedded game-vs-web UI argument
- [[game-ui-reference-grounding]] — source mechanism, exact prompt and game-vs-web UI criteria
- [[ui-design]] — broader interaction/design reference cluster
- [[mcp]] — integration protocol, distinct from a proven working client installation
- [[fal-ai]] — generation platform mentioned in the announcement
