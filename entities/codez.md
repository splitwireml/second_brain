---
title: Codez
created: 2026-06-11
updated: 2026-12-19
type: entity
tags: [person, x-creator, claude-code, workflow]
sources: [raw/articles/xarticle-how-to-master-dynamic-workflows-in-claude-code-6-p-2062127385923776831.md, raw/articles/xarticle-httpstcoukxbevt5vl-2058156429559636069.md, raw/articles/xarticle-httpstcowvztfcuh4u-2079165300625330317.md, raw/articles/thread-0xMovez-2133949526553567667.md]
---

# Codez

X creator (@0xCodez) writing practical breakdowns of [[claude-code]] usage patterns, especially dynamic workflows as a way to turn one long prompt chain into a reusable multi-agent harness.

## Overview

This article frames dynamic workflows as a runtime harness layer on top of [[claude-code]]: Claude writes JavaScript orchestration code, spawns isolated subagents, and chooses the right model or isolation level per step. The emphasis is less on novelty and more on when to use workflows instead of staying inside one context window.

## Key Content

- [[dynamic-workflows-in-claude-code]] — six recurring workflow patterns and a 14-step mental model for routing, fan-out, verification, tournaments, and loop-until-done execution
- Highlights the three default-harness failure modes: agentic laziness, self-preferential bias, and goal drift
- Connects workflow execution to operational controls like [[goal-primitive]], token budgets, and saving reusable workflow templates as Skills

## 2026-06-11 Update

A second bookmarked X article from Codez failed to export, so the wiki stores it as [[xarticle-httpstcoukxbevt5vl-2058156429559636069]] to preserve the source trail inside the same creator cluster.

## 2026-07-22 Update

Another bookmarked X Article from Codez also failed to export; the local capture preserves metadata and a shortened URL only, extending the existing export-failure provenance cluster without inferring the destination or article topic.

## Related

- [[claude-code]]
- [[anthropic]]
- [[dynamic-workflows-in-claude-code]]
- [[goal-primitive]]

## Movez’s 3D-workshop attribution — December 18, 2026

[[0xmovez]] describes [[astra-3d-studio]] as “my” code-only agent workshop but points to the 0xCodez GitHub account. Codez’s captured reply says they are sending the article to Astra; Movez responds with a “Pixart studio” joke. Neither establishes legal authorship, maintainership, shared identity or verified implementation. Keep the repository attribution separate from the existing Claude dynamic-workflow articles. The workshop’s claimed five studies, six-owner file contracts, deterministic three-pass render and optional Blender/Unreal bridge are documented on its entity page and [[3d-studio-local-setup-and-skills]]; [[3d-studio-creator-clarifications-and-critical-replies]] preserves the surrounding creator replies. ^[raw/articles/thread-0xMovez-2133949526553567667.md]
