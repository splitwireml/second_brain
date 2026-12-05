---
title: HTML as Agent Output Format
created: 2026-05-10
updated: 2026-12-05
type: concept
tags: [agent, claude-code, html, information-density]
sources: [raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
related_entity: [[trq212]]
author: [[trq212]]
---

# HTML as Agent Output Format

Argument for using HTML instead of Markdown as the primary output format for AI agents (particularly Claude Code). The article advocates that HTML's superior information density, visual clarity, and interactive capabilities make it more effective for communicating complex, multi-file agent outputs.

## Key Claims

**Why HTML over Markdown:**
- Information density: HTML can represent tabular data, CSS design data, SVG illustrations, code snippets, interactive elements, workflows, spatial data, and images — markdown cannot
- Visual clarity: HTML documents are easier to navigate (tabs, illustrations, links), can be mobile responsive, and are easier to read than 100+ line markdown files
- Ease of sharing: Markdown doesn't render natively in browsers; HTML files can be uploaded to S3 and shared as links
- Two-way interaction: HTML allows sliders, knobs, copy buttons, and other UI elements that let users modify content and export changes back as prompts

**Tradeoffs acknowledged:**
- HTML takes 2-4x longer to generate than markdown
- HTML diffs are noisy and hard to version-control
- HTML is less token-efficient, but the expressiveness and higher read-rate justify it

## Use Cases Documented

1. **Specs, Planning & Exploration** — Multi-file HTML web for brainstorming → mockups → implementation plans; verification agents get broader context
2. **Code Review & Understanding** — Render diffs with annotations, flowcharts, modules; superior to GitHub diff view; attach HTML code explainer to every PR
3. **Design & Prototypes** — Claude Design is HTML-based; sketch designs in HTML then write in React/Swift/etc.; prototype interactions with sliders/knobs
4. **Reports, Research & Learning** — Synthesize across Slack, codebase, git history, internet into readable HTML with SVG diagrams
5. **Custom Editing Interfaces** — Build throwaway purpose-built editors (e.g., draggable Kanban cards, feature flag editors, prompt editors) with export buttons to copy results back into Claude Code

## Author

[[trq212]] — posts on Claude Code workflows and HTML as agent output format

## Model-driven explanation machines (Elvar, 2026-10-18)

[[elvar-official]]'s [[anatomy]] workflow specializes HTML's interactive-learning use case: one standalone laptop/tablet page contains a recognisable machine, sequential buttons, working-part cutaway, one pure model driving all numbers, per-step hints/sound words and one big idea. [[model-driven-interactive-explanations]] retains every one of its ten complete prompts, physics-number uncertainty contract, manual/auto state, critic stills/pixel-jump scan, deterministic `window.seek(t)`/`?render` recording, generated audio, isolated parallel builds, site publication and dose-slider reruns. The HTML is a generated standalone artifact, not evidence of the separate OpenUI/AG-UI/A2UI runtime protocols. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

This source reports 27.0-second/36 g espresso self-checks and a 36-second, 2,160-frame, 4.5 MB output; neither implementation nor output was independently run or inspected. Preserve the article's prerequisites and licence/dependency claims as archived claims, with exact commands on [[anatomy]], not current setup advice. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
