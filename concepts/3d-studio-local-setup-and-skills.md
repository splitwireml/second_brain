---
title: 3D Studio Local Setup and Skills
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Local Setup and Skills

The proposed local eyes stack is Node + Playwright/Chromium + FFmpeg; live Blender MCP executes Python, so source save-before-run and BLENDER_MCP_SAFE_MODE=1 advice stays explicit. Persistent-mode menus, /persistent, /goal and 24-hour runtime are source claims, not confirmed interfaces. Shell pipelines and plugin commands below are preserved examples, not installation recommendations. The workshop itself calls no model: BRIEF.md is handed to Codex, T3 Code, Claude Code or another coding agent.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 01. Install the studio - Codex, Blender MCP, Unreal MCP

Everything below is free or already in your plan, except Unreal's disk space and whatever you spend on fal or Tripo credits.

> Codex + Persistent mode:

Update the ChatGPT desktop app or the Codex CLI. Then go to Settings → General → Persistent mode. It adds an ∞ button next to the model picker.

Pick GPT-6.3 Astra, press ∞, and a single request can run for up to 24 hours. In the CLI, /persistent or /goal does the same.

> The local render kit (what Astra needs to see its own work):

```python
# macOS
brew install node ffmpeg uv
npx playwright install chromium

# Windows
winget install OpenJS.NodeJS Gyan.FFmpeg astral-sh.uv
npx playwright install chromium

# check
node -v && ffmpeg -version | head -1 && uv --version
```

Node runs the scene, Playwright gives Astra a headless Chromium with WebGPU to take screenshots, FFmpeg stitches frames into video. That's the whole "eyes" stack @teddyaisi uses for 4K scenes.

> Blender 5.2 LTS + MCP:

```python
# install Blender 5.2 LTS from blender.org, then:
codex mcp add blender -- uvx mcp-for-blender
uvx mcp-for-blender install-addon

# or the one-line setup that finds Codex for you
curl -LsSf https://www.mcp-for-blender.com/install.sh | sh
```

The add-on starts its server when Blender opens, and Codex gets tools like get_scene_info and execute_blender_code.

 Which runs Python in your live Blender. Save before long runs, or set BLENDER_MCP_SAFE_MODE=1 to block risky scripts.

> Unreal Engine 5.9 + Unreal MCP:

5.9 shipped Dec 10 with an Experimental Unreal MCP that launches with the editor. Setup is in step 08.

> fal (images, video, 3D, audio behind one sign-in):

```python
codex mcp add fal --url https://mcp.fal.ai/mcp-relay
codex mcp login fal
# or inside the Codex CLI: /plugins → fal
```

> Higgsfield (image, video and 3D models):

```python
codex mcp add higgsfield --url https://mcp.higgsfield.ai/mcp
codex mcp login higgsfield
# or: /plugins → Higgsfield (it's in OpenAI's plugin marketplace)
```

Higgsfield is one of the plugins in OpenAI's own marketplace (v1.2.1), and its MCP gives Astra a second asset desk next to fal

> Or skip the wiring: start from my Astra 3D Studio

I packed the methods behind my game into an open repo: [github.com/0xCodez/astra-3d-studio](https://github.com/0xCodez/astra-3d-studio), with a live demo at [site](https://0xcodez.github.io/astra-3d-studio.)

It's an agent-ready 3D workshop: brief a scene in one sentence, study light, materials and physics, then build and render it in Three.js, Blender or Unreal Engine.

Everything in it is made from code: geometry, procedural materials, light, motion and sound. No generated images, no downloaded art. It ships five studies, each runnable and documented:

- Meridian No. 7 field lens: optics and materials, Blender Cycles → GLB

- Vesper opal lamp: light, Three.js

- Valley Station bell: physics and sound, Three.js + Web Audio

- Meridian silk standards: cloth and motion, Three.js (the flags from the Highwater arena)

- Brass gallery: scene assembly, Unreal Engine 5 → GLB

```python
git clone https://github.com/0xCodez/astra-3d-studio.git
cd astra-3d-studio
npm ci
npm run doctor        # what it found: Node, Three.js, a capture browser, Blender, Unreal
npm run dev           # five studies: Final / Clay / Wireframe, Open in 3D
```

- Then turn an idea into a scene:

```python
npm run brief -- "A brass tide dial with a blue enamel face and a turning moon" --slug tide-dial
npm run dev           # open /work/tide-dial/
npm run render -- work/tide-dial --out ../tide-dial-proof
```

npm run brief writes work/tide-dial/BRIEF.md with a calibration gyroscope and a review checklist. It calls no model itself: you hand the brief to Codex, T3 Code, Claude Code or any coding agent.

Every Three.js scene is deterministic, so ?t=1.5 always gives the same frame and ?pass=clay or ?pass=wire switches the pass.

npm run render writes all three passes at the same time code. That is exactly the "eyes" step 03 is about, already built. Only Node is required; Blender and Unreal are optional.

> Skills worth installing on day one:

```python
# OpenAI's Game Studio plugin (Three.js, R3F, Rapier, glTF, playtest)
/plugins → Game Studio

# Amir Mušić's skills
git clone https://github.com/amirmushichge/anime-game-builder.git .agents/skills/anime-game-builder
# blender-cinematic-loops: unzip the release into .agents/skills/

# Meng To's character pipeline (Tripo → rig → three.js)
npx skills add https://github.com/MengTo/Skills --skill image-to-rigged-character
```

Call a skill by name inside the prompt, like Use $blender-cinematic-loops to…. Start a new session after installing, or Codex won't see it.

[Embedded Tweet: https://x.com/i/status/2132582651802628355]

---


