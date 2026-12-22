---
title: UI Design
created: 2026-05-31
updated: 2026-12-22
type: concept
tags: [design, design-tool, product-design, ui-design, user-experience, ai-design]
sources: [raw/articles/thread-yigitakinkaya-2075510941131678039.md, raw/articles/thread-Sari__vz-2075663676992831839.md, raw/articles/triverra-ai-travel-companion-hero-prompt.md, raw/articles/thread-tranmautritam-2080583043929223469.md, raw/articles/thread-zeuuss_01-2081837342726214087.md, raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md, raw/articles/opengame-game-ui-readme-2026-12-22.md]
---

# UI Design

Visual design of user interfaces — layout, typography, color, components, and interaction patterns. In the AI era, the quality challenge is not only making a page function but giving it enough design direction to avoid interchangeable defaults.

## Agent-assisted UI quality

A local July 10, 2026 X bookmark describes [[hallmark]], an open-source design skill that can be added to Claude Code, Cursor, or Codex with `npx skills add nutlope/hallmark`. The source says the skill teaches design rules and interface principles from the start, targeting UI and landing-page generation and countering what it calls “slop design”: working but visually generic pages that resemble other AI-produced sites.^[raw/articles/thread-yigitakinkaya-2075510941131678039.md]

Because the local source is a short post and no external inspection was authorized for this ingest, the installation, compatibility, and quality claims remain source-reported.^[raw/articles/thread-yigitakinkaya-2075510941131678039.md]

## Practical Resource Stack

A local 2026-07-10 bookmark from [[sari-vz]] recommends Impeccable, Taste Skill, UI/UX Pro Max, Awesome Design.md, React Icons, a component-generation resource for [[claude-code]] and [[codex]], and Laws of UX. The list combines design skills, component/reference libraries, and UX principles for AI-assisted interface work; it is source-reported rather than independently ranked. ^[raw/articles/thread-Sari__vz-2075663676992831839.md]

## Source-described interaction pattern

The [[triverra]] brief treats interaction polish as part of the component specification: a glassmorphic navigation system, shared-layout active dot, ambient motion, staggered entrance states, masked duplicate-label swaps, and dual-arrow cross-fades. These are requested behaviors, not independently tested quality results. ^[raw/articles/triverra-ai-travel-companion-hero-prompt.md]

## Curated design-inspiration directories

A July 24, 2026 thread from [[tran-mau-tri-tam]] offers a saveable reference list for when design ideas run out: social-post design, daily web-design inspiration, minimal websites, OG images, presentation decks, logo collections, branding/editorial projects, brand-guideline libraries, and recent design work. The thread's replies add further gallery, onboarding, and design-resource suggestions. These are source-reported recommendations; the links were preserved without resolution or independent ranking.^[raw/articles/thread-tranmautritam-2080583043929223469.md]

## Playable game HUD and interaction brief

The July 27, 2026 [[zeuuss-01]] source treats a playable browser game as a concrete UI specification. For **Sands of the Lost Carpet**, the HUD places score top-right, coin counter, a BOOST energy bar, 3 hit-point hearts top-left, and a distance meter. The start screen shows the title + “Tap to Fly”; the game-over screen shows score + “Retry” button; the brief also calls for rising difficulty, a coin pickup sound, and a boost whoosh. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

The interaction model keeps desktop and mobile controls explicit: Left / Right (A-D or arrow keys, or tilt/drag on touch) steer the carpet; Up / Down (W-S or swipe) climb / dive; Space / tap triggers BOOST, a short speed burst limited by an energy meter. The game loop is auto-forward flight, with a 3-hit-or-crash run boundary, and the requested delivery bar is “smooth, juicy, and instantly playable in the browser.” ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

The visual brief constrains the interface context as well as the mechanics: vibrant stylized-cartoon art, a saturated gold-teal-magenta palette, warm sunset light, glowing bloom, particle sparkles, a collapsing golden treasure cavern, and a lush oasis valley with turquoise river, waterfalls, and a domed palace-city at sunset. Original assets and characters only are permitted; the source bans logos, brand marks, real game titles, and Disney designs. These are requested design behaviors and constraints, not independently tested usability or performance results. ^[raw/articles/thread-zeuuss_01-2081837342726214087.md]

## Game-interface reference grounding

[[0xrishi]]'s OpenGame announcement and embedded earlier post distinguish game UI from generic web/SaaS defaults: loading/onboarding/menu/HUD interactions, hover/click SFX, tactile buttons with depth, and cinematic in-game menu/loading backgrounds instead of flat CTAs or static gradients. These are source-proposed polish criteria, not measured quality results. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md]

[[game-ui-reference-grounding]] preserves the exact MCP starter prompt and reference-to-agent handoff. [[opengame-game-ui-database]] supplies generated same-style screen sets, image inspection and motion references via MCP/CLI/API; it is not a working game UI implementation or actual released-game footage. Its README documents Nano Banana 2/Veo 3.1 Fast provenance, a public read API, token-scoped personal libraries, and a 300-request/minute/address limit despite the post's “no limits” wording. ^[raw/articles/thread-0xrishi-opengame-game-ui-2135016470954271008.md] ^[raw/articles/opengame-game-ui-readme-2026-12-22.md]

## Related Concepts

- [[html-native-design-skill]] — agent-driven visual production with HTML/CSS/JS
- [[ai-design-workflow]] — structured AI-assisted design-system workflow
- [[vibe-coding]] — natural-language-driven software building
- [[product-design]] — broader product UI discipline
- [[user-experience]] — UX component
- [[hallmark]] — source-described design skill
- [[ai-travel-companion-landing-hero]] — concrete interaction-heavy hero example
