---
source_url: "https://gui.opengame.io/v1/types"
ingested: 2026-12-22
sha256: b1f08bb31e2f94388467cb1464d196b7ab8cc8f998b821fa11ad761a776bcdfa
---

# Anonymous read-only API responses

Complete captured response objects, URLs and fetch timestamps; no account/key used.

```json
[
  {
    "url": "https://gui.opengame.io/v1/types",
    "status": 200,
    "body": {
      "sets": 1574,
      "screens": 15112,
      "sets_with_video": 1574,
      "categories": [
        {
          "category": "start",
          "label": "Start",
          "types": [
            {
              "type": "title",
              "label": "Title screen",
              "screens": 1507
            },
            {
              "type": "main-menu",
              "label": "Main menu",
              "screens": 991
            },
            {
              "type": "save",
              "label": "Save and load",
              "screens": 97
            },
            {
              "type": "loading",
              "label": "Loading",
              "screens": 906
            }
          ]
        },
        {
          "category": "play",
          "label": "In play",
          "types": [
            {
              "type": "gameplay",
              "label": "Gameplay",
              "screens": 1690
            },
            {
              "type": "hud",
              "label": "HUD",
              "screens": 2727
            },
            {
              "type": "dialogue",
              "label": "Dialogue",
              "screens": 222
            },
            {
              "type": "pause",
              "label": "Pause",
              "screens": 522
            }
          ]
        },
        {
          "category": "setup",
          "label": "Setup",
          "types": [
            {
              "type": "mode-select",
              "label": "Mode and level select",
              "screens": 533
            },
            {
              "type": "character-select",
              "label": "Character and team select",
              "screens": 197
            },
            {
              "type": "lobby",
              "label": "Lobby",
              "screens": 105
            },
            {
              "type": "briefing",
              "label": "Briefing and rules",
              "screens": 171
            }
          ]
        },
        {
          "category": "gear",
          "label": "Gear",
          "types": [
            {
              "type": "loadout",
              "label": "Loadout",
              "screens": 497
            },
            {
              "type": "inventory",
              "label": "Inventory",
              "screens": 229
            },
            {
              "type": "garage",
              "label": "Garage and hangar",
              "screens": 164
            },
            {
              "type": "shop",
              "label": "Shop and crafting",
              "screens": 135
            },
            {
              "type": "customize",
              "label": "Customization",
              "screens": 55
            }
          ]
        },
        {
          "category": "growth",
          "label": "Growth",
          "types": [
            {
              "type": "skills",
              "label": "Skills and abilities",
              "screens": 210
            },
            {
              "type": "roster",
              "label": "Party and roster",
              "screens": 247
            },
            {
              "type": "progression",
              "label": "Progression",
              "screens": 89
            }
          ]
        },
        {
          "category": "world",
          "label": "World",
          "types": [
            {
              "type": "map",
              "label": "Maps",
              "screens": 807
            },
            {
              "type": "quests",
              "label": "Quests and objectives",
              "screens": 103
            },
            {
              "type": "journal",
              "label": "Journal and codex",
              "screens": 177
            }
          ]
        },
        {
          "category": "outcome",
          "label": "Outcome",
          "types": [
            {
              "type": "results",
              "label": "Results",
              "screens": 1006
            },
            {
              "type": "records",
              "label": "Leaderboards and records",
              "screens": 62
            },
            {
              "type": "replay",
              "label": "Replay and photo",
              "screens": 36
            }
          ]
        },
        {
          "category": "system",
          "label": "System",
          "types": [
            {
              "type": "settings",
              "label": "Settings",
              "screens": 1495
            },
            {
              "type": "tutorial",
              "label": "Tutorial and training",
              "screens": 66
            },
            {
              "type": "build",
              "label": "Editors and management",
              "screens": 66
            }
          ]
        }
      ],
      "styles": [
        {
          "style": "stylized-3d",
          "label": "Stylized 3D"
        },
        {
          "style": "realistic",
          "label": "Realistic"
        },
        {
          "style": "fantasy",
          "label": "Fantasy"
        },
        {
          "style": "retro-3d",
          "label": "Retro 3D"
        },
        {
          "style": "pixel-art",
          "label": "Pixel art"
        },
        {
          "style": "dark-and-gritty",
          "label": "Dark and gritty"
        },
        {
          "style": "hand-drawn-2d",
          "label": "Hand-drawn 2D"
        },
        {
          "style": "sci-fi",
          "label": "Sci-fi"
        },
        {
          "style": "minimalist-and-abstract",
          "label": "Minimalist"
        },
        {
          "style": "voxel",
          "label": "Voxel"
        }
      ],
      "genres": [
        {
          "genre": "action-adventure",
          "label": "Action adventure"
        },
        {
          "genre": "shooter-survival",
          "label": "Shooter and survival"
        },
        {
          "genre": "rpg",
          "label": "RPG"
        },
        {
          "genre": "racing-sports",
          "label": "Racing and sports"
        },
        {
          "genre": "platformer",
          "label": "Platformer"
        },
        {
          "genre": "puzzle-casual",
          "label": "Puzzle and casual"
        },
        {
          "genre": "strategy",
          "label": "Strategy"
        },
        {
          "genre": "party-social-sandbox",
          "label": "Party and sandbox"
        },
        {
          "genre": "simulation-management",
          "label": "Simulation"
        },
        {
          "genre": "fighting",
          "label": "Fighting"
        }
      ],
      "platforms": [
        "PC",
        "PlayStation",
        "Xbox",
        "Nintendo",
        "Sega",
        "VR",
        "Arcade and mobile"
      ],
      "eras": [
        "1980s",
        "1990s",
        "2000s",
        "2010s",
        "2020s"
      ],
      "views": [
        "First person",
        "Third person",
        "Top down",
        "Side on",
        "Mixed"
      ]
    },
    "fetched_at_utc": "2026-12-22T03:36:10.472523+00:00"
  },
  {
    "url": "https://gui.opengame.io/v1/sets?limit=1",
    "status": 200,
    "body": {
      "total_sets": 1574,
      "offset": 0,
      "limit": 1,
      "results": [
        {
          "set": "alpine-outpost",
          "title": "Alpine Outpost",
          "inspired_by": "Timberborn",
          "franchise": null,
          "style": "stylized-3d",
          "style_label": "Stylized 3D",
          "genres": [
            "simulation-management",
            "strategy"
          ],
          "year": 2021,
          "platforms": [
            "PC"
          ],
          "view": "Top down",
          "look": "Faceted stylized 3D lumberpunk colony sim",
          "screens": 11,
          "screens_generated_with": "Nano Banana 2",
          "strip": "https://gui.opengame.io/i/alpine-outpost/strip.ae8e24be8ed54834.160.webp",
          "page": "https://opengame.io/gui?set=alpine-outpost",
          "video": {
            "mp4": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.1080.mp4?via=api",
            "mp4_720": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.720.mp4",
            "preview": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.480.mp4",
            "poster": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.poster.webp",
            "seconds": 6,
            "width": 1920,
            "height": 1080,
            "audio": true,
            "from_screen": "spinning-waterwheel-village-and-lumbermill-showcase",
            "page": "https://opengame.io/gui/set/alpine-outpost",
            "generated_with": "Veo 3.1 Fast"
          },
          "matching_screens": 11
        }
      ],
      "license": "Free to use, except reselling the pictures themselves. All rights in the games named as inspiration belong to their owners. https://github.com/opengamehq/game-ui-database/blob/main/LICENSE.md"
    },
    "fetched_at_utc": "2026-12-22T03:36:10.695721+00:00"
  },
  {
    "url": "https://gui.opengame.io/v1/search?limit=1",
    "status": 200,
    "body": {
      "total_screens": 15112,
      "total_sets": 1574,
      "offset": 0,
      "limit": 1,
      "results": [
        {
          "set": "alpine-outpost",
          "title": "Alpine Outpost",
          "inspired_by": "Timberborn",
          "style": "stylized-3d",
          "year": 2021,
          "video": {
            "mp4": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.1080.mp4?via=api",
            "mp4_720": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.720.mp4",
            "preview": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.480.mp4",
            "poster": "https://gui.opengame.io/v/alpine-outpost/799e8c6a67c5fa08.poster.webp",
            "seconds": 6,
            "width": 1920,
            "height": 1080,
            "audio": true,
            "from_screen": "spinning-waterwheel-village-and-lumbermill-showcase",
            "page": "https://opengame.io/gui/set/alpine-outpost",
            "generated_with": "Veo 3.1 Fast"
          },
          "screen": "painted-pine-river-valley-timber-loading-screen",
          "label": "Painted Pine-River Valley Timber Loading Screen",
          "type": "loading",
          "type_label": "Loading",
          "category": "start",
          "width": 1920,
          "height": 1080,
          "image": "https://gui.opengame.io/i/alpine-outpost/painted-pine-river-valley-timber-loading-screen.f34e37dc3b885658.1920.webp?via=api",
          "image_960": "https://gui.opengame.io/i/alpine-outpost/painted-pine-river-valley-timber-loading-screen.f34e37dc3b885658.960.webp",
          "image_480": "https://gui.opengame.io/i/alpine-outpost/painted-pine-river-valley-timber-loading-screen.f34e37dc3b885658.480.webp",
          "page": "https://opengame.io/gui?set=alpine-outpost&screen=painted-pine-river-valley-timber-loading-screen",
          "generated_with": "Nano Banana 2"
        }
      ],
      "license": "Free to use, except reselling the pictures themselves. All rights in the games named as inspiration belong to their owners. https://github.com/opengamehq/game-ui-database/blob/main/LICENSE.md"
    },
    "fetched_at_utc": "2026-12-22T03:36:10.709190+00:00"
  }
]
```
