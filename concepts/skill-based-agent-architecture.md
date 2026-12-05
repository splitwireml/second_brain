---
title: Skill-Based Agent Architecture
created: 2026-05-31
updated: 2026-12-05
type: concept
tags: [agent, workflow, agent-tool, architecture, skills]
sources: [raw/articles/xarticle-the-anatomy-of-a-claude-skill-how-a-40-line-markdo-2057763612341723572.md, raw/articles/xarticle-gradient-descent-for-skillmd-files-sounds-interest-2059113412278227328.md, raw/articles/xarticle-the-dark-arts-of-skill-engineering-2077114326985687525.md, raw/articles/post-0xMorlex-spacexai-engineer-lauren-made-all-54-of-her-skills-2111071792500490393.md, raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
---

# Skill-Based Agent Architecture

An agent design pattern where the LLM calls named skills and tools instead of improvising each task from scratch. Skills package durable procedure: a small metadata surface for discovery, then progressively loaded detail only when the task actually needs it.

## Core Shape

Nav Toor's anatomy of a production-grade skill breaks the pattern into six parts:

1. **Frontmatter** — name, description, and trigger metadata that help the model decide whether to load the skill
2. **Trigger** — a narrow task signal that tells the agent when the skill applies
3. **Instructions** — the operating rules, output constraints, and non-negotiables
4. **References** — support files that add depth only when called
5. **Scripts** — optional executable helpers that let the skill do work, not just describe it
6. **Examples** — concrete input/output demonstrations that make behavior snap into place faster than prose alone

## Progressive Disclosure

The cost model depends on staged loading:

- **Level 0** — the model sees only name and description for the whole library
- **Level 1** — the matching skill's full `SKILL.md` loads when the trigger fires
- **Level 2** — heavyweight references or scripts load on demand

This lets an agent keep a wide skill library without paying the context cost for every file on every turn.

## SkillOpt Extension

Muratcan Koylan's SkillOpt summary adds a stronger claim: skills are not just reusable docs, they can be treated as **trainable context parameters**. The practical lessons carried into this wiki are:

- **Verifier quality is the gate** — self-editing loops only matter when a held-out evaluator rejects ties and weak edits
- **Bounded diffs beat rewrites** — 4–8 edits per step acts like a learning-rate cap for markdown skills
- **Compact skills win** — the best-performing skills stay short and high-signal rather than bloating into documentation dumps
- **Portability matters** — optimized procedural context can transfer across runtimes better than the runtime-specific harness that produced it

## Harness-Extension Lessons

The local skill-engineering article reframes the skill as a harness extension, not a saved prompt. The extension earns its keep by forcing behavior the model would not reliably choose on its own: two blind reviewers can counter self-approval, divergence procedures can escape safe defaults, and internal routing can load one expert reference instead of a conflicting wall of prose.^[raw/articles/xarticle-the-dark-arts-of-skill-engineering-2077114326985687525.md]

The same source treats state, scripts, hooks, browser input, and compilation as first-class parts of the architecture. Snapshots let commands resume across sessions; stdout can deliver computed next steps; hooks can validate uninvoked edits; browser events can become agent input; and one source can compile into different harness/model builds. The article's Impeccable examples are source-reported.^[raw/articles/xarticle-the-dark-arts-of-skill-engineering-2077114326985687525.md]

Finally, gates must be explicit enough for the weakest model the skill intends to support. This extends the existing verifier and portability principles: a skill is production infrastructure when it has observable checks, durable state, and runtime-aware delivery, not merely polished prose. These are source-described techniques, not independently tested claims.^[raw/articles/xarticle-the-dark-arts-of-skill-engineering-2077114326985687525.md]

## Design Implications

- Narrow skills age better than broad “handle all social media” blobs.
- Example-driven skills outperform instruction-only skills.
- Reference files should hold knowledge used occasionally; always-needed rules belong in the main skill body.
- Skills should be patched like living infrastructure, not treated as static prompts.
- The hard problem in self-improving skill systems is still verification for open-ended tasks like writing, design, and strategy.

## Public skill libraries: visible roles versus unavailable implementations

[[0xmorlex]]'s October 16, 2026 post provides a short role-based skill-library example: starting, building, reviewing, understanding and writing skills, alongside decision-level principles. Morlex calls Lauren a “SpaceXAI engineer” and claims all 54 skills are public and can be added to Grok Bot “in one click.” These are source-attributed affiliation, availability and runtime claims, not verified implementation or compatibility evidence. The complete visible post is preserved below; `/poteto-mode` is the source's exact spelling, not a corrected or executed command.^[raw/articles/post-0xMorlex-spacexai-engineer-lauren-made-all-54-of-her-skills-2111071792500490393.md]

```text
SpaceXAI engineer, Lauren made all 54 of her skills public, and now you can add them to Grok Bot in one click

absolutely amazing...

the full list is in the image:

·  3 to start: /poteto-mode runs everything else
·  8 to build: arena, swarm, architect, blast-radius
·  6 to review: interrogate, no-comments, verification
·  8 to understand: how, why, teach, bro
·  5 to write: unslop, technical-writing
·  24 principles her agents read before every decision

save the list, then add it to your Grok Bot
```

The advertised sequence is to save the list, then add it to Grok Bot; `/poteto-mode` is described as running everything else, and 24 principles are said to be read before every decision. The source lists category counts but names only some skills in each category. It says the full list is in an image; no image is present in the local export, so the remaining skills and principle texts cannot be recovered from this source. Preserve the advertised 54 and the category/principle counts as written rather than assuming their accounting relationship. No skill files, repository, installation command, import interface, parameters, review algorithm, orchestration mechanics or actual execution results are supplied; the other sources' harness implementations must not be projected onto this collection.^[raw/articles/post-0xMorlex-spacexai-engineer-lauren-made-all-54-of-her-skills-2111071792500490393.md]

## Related

- [[agent-skills-framework]]
- [[claude-skills-service-business]]
- [[claude-code]]
- [[hermes-skills-workflow]]
- [[paul-bakaus]]
- [[impeccable]]
- [[model-agnostic-agent-harness]]
- [[loop-engineering]]

## Specialized artifact skills: model-driven explanation machines

[[elvar-official]] describes [[anatomy]] by **wheresryan22** as a Claude Code skill with **8 bundled example machines**, **MIT licence**, **free/no dependencies**, while separately requiring Claude Code, **Node.js 22.20 or newer**, Google Chrome, and video-only ffmpeg/Python 3. These are source claims, not a code/licence/dependency audit. Its value as reusable procedure is the concrete contract: pure model before drawing, one model for all displayed values, ordered live-step gating, cutaway and one big idea, followed by headless stills and temporal jump checks rather than self-approval alone. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

[[model-driven-interactive-explanations]] preserves the ten full prompts and all output/interaction constraints, including `window.seek(t)`/`?render` deterministic recording and one-agent-per-machine folder isolation with **no shared-file edits** and **self-checked stills before reporting**. Those are this source's authoring/verification rules, not inferred skill internals or a borrowed multi-agent framework. No source command was executed; installation and all reported validation/performance results remain untested here. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
