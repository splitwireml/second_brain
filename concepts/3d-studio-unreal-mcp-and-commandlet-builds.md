---
title: 3D Studio Unreal MCP and Commandlet Builds
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Unreal MCP and Commandlet Builds

Unreal MCP is described as Experimental, loopback-only with no authentication, serialized on the game thread; these limits are mandatory boundaries, not permission to expose the service remotely. Preserve localhost 8000 /mcp and the write-once .codex/config.toml route. The brass-gallery Python bridge plans without launching Unreal, then builds a fresh content-only project via commandlet. Web export is separately Experimental, source-build-only and mobile-renderer-based; browser delivery is not established by the editor demo.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 08. Build an open world in Unreal Engine 5.9 with Unreal MCP

Unreal 5.9 landed Dec 10, the day before Astra, and it's built for agents. Unreal MCP launches with the editor and keeps sessions connected across restarts.

> Connect Codex:

1. Edit → Plugins: enable Unreal MCP (on by default) and All Toolsets, restart

2. Edit → Editor Preferences → Agentic Workflows → Model Context Protocol: Auto Start Server is on, port 8000, path /mcp

3. Under MCP Client pick Codex and press Generate Client Config, or run the console command below

4. Start Codex from the project folder and ask "What actors do I have selected?"

```python
# Unreal console
ModelContextProtocol.GenerateClientConfig Codex
# writes [mcp_servers.unreal-mcp] to .codex/config.toml (write-once)

# or add it by hand from your terminal
codex mcp add unreal-mcp --url http://127.0.0.1:8000/mcp
```

The toolsets cover actors, Blueprints, materials, MetaSounds, PCG, Niagara, Sequencer, profiling and automation tests, and Astra sees viewport screenshots.

Limits: Experimental, loopback only with no auth, and tool calls run one at a time on the game thread.

> What the Unreal builds have in common:

- @xikhar: MetaHuman + GASP for walking and running, every other animation custom, no external 3D assets in his GTA-style test

- @kevin_t_ngo: 18 hours, Astra + Unreal + Blender + fal, the rain scene took longest because drops had to soak into the glove fabric

- @echtzeittokyo: about 4 full days, smooth on a 4090, almost all of a $200 plan's weekly limit

[Embedded Tweet: https://x.com/i/status/2132880266549174458]

[Embedded Tweet: https://x.com/i/status/2132139799821820360]

@xikhar's own take after his second Unreal test: he "lazy-prompted" it on a $200 plan plus fal and Unreal, with no external 3D assets.

[Embedded Tweet: https://x.com/i/status/2132653719141646577]

> Unreal without opening the editor: the brass gallery

The Unreal study in my Astra 3D Studio is small on purpose: a one-metre brass clock under a stone arch, three movable rect lights and a 30 mm Cine Camera, all from Unreal's built-in cube, cylinder and sphere.

What matters is how it's built. A Python bridge plans the whole map without Unreal, then builds it in a fresh content-only project through an editor commandlet:

```python
python3 -B adapters/unreal/bridge.py plan --full   # every actor and finish, read-only
python3 -B adapters/unreal/bridge.py discover      # finds your editor, no launch
python3 -B adapters/unreal/bridge.py build --out "$(mktemp -d)/map" --run --glb
```

> The Unreal kickoff:

```python
You're connected to my Unreal 5.9 editor through unreal-mcp, Blender
through blender MCP and fal. Build [place, time, one event] as a playable
level.

Blockout first with simple meshes, then take viewport screenshots from
the player start, a high wide and a close-up. Wait for my notes.
Hero props: generate reference with fal, mesh with Tripo, clean in Blender,
import as Nanite. Characters: MetaHuman with GASP locomotion.
Use PCG for scatter, Sequencer for a 30-second flythrough.
After every pass: screenshots + stat unit numbers. You have 6 hours.
```

One honest gap: 5.9's web export is Experimental, needs a source build and uses the mobile renderer. For the browser, Three.js is still the shorter road.

---


