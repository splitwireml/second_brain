---
title: Akshay Pachaar
created: 2026-04-23
updated: 2026-12-05
type: entity
tags: [person, content-creator, x-creator]
sources: [raw/articles/akshay-pachaar-wiki-vs-graph-falkordb-2026-04-23.md, raw/articles/thread-akshay-pachaar-2049916107923034300-2026-04-30.md, raw/articles/xarticle-httpstcovw9eyoiy4z-2058976178908885210.md, raw/articles/xarticle-build-a-jev-judge-2102087107410002345.md, raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]
---

## Overview

X/Twitter creator (@akshay_pachaar) focused on LLM systems, knowledge management, and the intersection of structured knowledge (wikis, graphs) and language models. Posts technical explainers on LLM optimization, prompt engineering, and compound AI systems.

## Content

- [[falkordb]] — covered the graph database and its sparse-matrix architecture
- [[knowledge-graph-rag]] — the concept extending Karpathy's LLM wiki foundation
- [[gepa]] — posted a thread explaining GEPA (Generative Evolutionary Prompt Algorithm), a prompt optimization method that beats GRPO with 35× fewer rollouts

## 2026-06-11 Update

A later bookmarked X article from Akshay failed to export, so the wiki stores it as [[xarticle-httpstcovw9eyoiy4z-2058976178908885210]] to preserve the source trail inside the same creator cluster and make a future recovery easy.

## 2026-10-18: Harness² and production repair

Akshay's October 18 post introduces [[harness-squared]] as a Google-open-sourced, weight-unchanged harness-refinement system: propose edits, compare candidate runs, compose a harness, then carry the selected setup and cross-run lessons into the next task. It names Gemini 3.5 Flash, GLM-5, OpenCode and Codex, with qualitative benchmark-improvement claims only. The reusable pattern extends [[model-agnostic-agent-harness]] and [[continual-learning-for-agents]].^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

The post also points back to his production-agent repair idea and says @Cometml's [[opik]] connects a failing trace to a proposed fix and a regression test. The quoted piece and repository contents are absent from this local export; neither implementation nor benchmark results are verified here.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

## Related

- [[karpathy-llm-wiki]] — Karpathy's original wiki idea that Akshay's thread extends
- [[xarticle-httpstcovw9eyoiy4z-2058976178908885210]] — export-failure placeholder for the missing May 25 source

## Additional notes (merged from akshay_pachaar)

X creator (@akshay_pachaar); posts about LLMs, AI Agents, and Machine Learning.
- [You're doing RAG wrong](https://x.com/i/status/2052743644411765230) (May 8, 2026) — 344 likes, 34 RTs

## 2026-09-22: Jev-as-a-judge

Akshay's local X Article “Build a Jev Judge” describes a post-run refund-support evaluator: [[jev]] makes bounded semantic judgments over request, policy, tool-result, and final-answer state; [[opik]] remains the surrounding experiment/observability layer. The source separates deterministic checks such as `issue_refund` success from semantic checking of whether the answer falsely claims completion, and keeps pre-execution enforcement outside this tutorial's scope.^[raw/articles/xarticle-build-a-jev-judge-2102087107410002345.md]

- [[jev]]
- [[opik]]
- [[eval-engineering]]
