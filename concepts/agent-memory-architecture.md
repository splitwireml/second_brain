---
title: Agent Memory Architecture
created: 2026-04-29
updated: 2026-12-05
type: concept
tags: [agent, memory, architecture, knowledge-management]
sources: [raw/articles/xarticle-why-karpathys-second-brain-breaks-at-agent-scale-h-2049082538686382397.md, raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md, raw/articles/xarticle-a-beginners-guide-to-metacognition-2079624266707054825.md, raw/articles/xarticle-how-to-build-and-scale-a-one-person-business-with--2081017272924361162.md, raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md, raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
related_entity: [[mercury-agent]]

---

# Agent Memory Architecture

The design principles for memory systems that serve autonomous agents running continuously, as distinct from human-facing knowledge bases.

## Relationship to Other Agent Memory Systems

This page focuses on the **principles** of agent-scale memory. For concrete implementations:

- [[context-os]] — [[tony-simons]]'s 11-layer implementation on [[hermes-agent]], including SOUL.md identity, holographic fact_store, LCM compression
- [[personal-ai-infrastructure]] — [[noisy]]'s PAI Life OS (12k+ stars, 45 skills, 171 workflows) built on [[claude-code]]
- [[personal-ai-agent-architecture]] — [[seelffff]]'s simpler two-layer setup combining desktop AI + memory + tools
- [[soul-md-agent-framework]] — the SOUL.md identity file that serves as the top layer in Tony Simons' Context OS

## Human vs Agent Memory Requirements

| Dimension | Human Second Brain | Agent Memory |
|-----------|-------------------|--------------|
| Primary goal | Readability, reflection, learning | Fast retrieval, persistent state, low token cost |
| Update frequency | Occasional (manual) | Continuous (after every task/tool call/decision) |
| Retrieval mode | Browse pages, infer | Query facts directly |
| Conflict handling | Manual correction | Automated rules (newer wins, confidence scoring) |
| Decay | Manual archiving | Automatic weakening/expiration |

## Why Markdown Wikis Break at Agent Scale

1. **Fact extraction overhead** — loading a 500-line page to find one preference is wasteful
2. **Token budget inflation** — irrelevant content in context increases cost and latency
3. **Stale information parity** — old notes ranking equally with fresh data causes reasoning errors
4. **No prioritization metadata** — storage is easy; knowing what matters now is hard
5. **Write pattern mismatch** — human note-taking is sporadic; agent memory is high-frequency

## Hybrid Architecture

The practical direction is **both** formats, separated by purpose:

- **Markdown for humans** — reports, summaries, journals, identity files, browsing
- **Structured memory for agents** — facts, entities, relationships, preferences, task state, indexes, timestamps, confidence scores

This gives humans readability and agents efficiency without forcing one format to serve both masters.

## Core Properties

- **Selective injection** — relevance-filtered context, not memory dumps
- **Structured retrieval** — queryable state, not page-scanning inference
- **Scoring metadata** — confidence, freshness, importance, reinforcement
- **Conflict resolution** — deterministic rules for contradictory facts
- **Decay** — time-based weakening and archival
- **Budgeted always-on context** — keep the permanently injected layer aggressively small, because instruction files that load every session compete directly with task context.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]

## Human memory as memoization

Will Chen's article applies the same scarcity model to the human half of a human–AI system: working memory, energy, and context switches are finite, while AI can generate candidate branches faster than a person can verify them. Writing a thought down is treated as memoization because retrieval is cheaper than reconstructing the reasoning; branch caps and external notes therefore protect human attention in much the same way selective injection protects an agent's context budget. The analogy is source framing, not a claim that human memory and agent memory are interchangeable.^[raw/articles/xarticle-a-beginners-guide-to-metacognition-2079624266707054825.md]

## Push vs Pull Memory

Matt Van Horn's June 2026 article makes a useful operational distinction that sharpens the earlier theory.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]

- **Push memory** is loaded automatically at session start: `CLAUDE.md`, auto-memory, or any always-on instruction layer. Its failure mode is not just cost but silent degradation: oversized files get truncated, stale rules keep steering decisions, and skill-specific lessons poison unrelated sessions.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]
- **Pull memory** sits outside the prompt and gets queried only when needed: search, structured stores, or external knowledge layers like gbrain, supermemory, Mem0, Letta, Zep, and Cognee. This preserves recall without bloating every run.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]

The practical rule is scarcity at the push layer and retrieval at the pull layer: keep the always-loaded surface short enough to actually steer, and move durable but scoped lessons into skills, repos, or queryable stores instead of journaling them into global memory.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]

## Operational Hygiene

- **Skill-specific lessons should ship as skill updates**, not private memory notes, so the fix becomes versioned behavior instead of stale tribal knowledge.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]
- **Finished work should be archived, not kept hot**, because shipped PRs and completed tasks are provenance, not steering context.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]
- **Project-level instruction files should avoid duplication**: using `CLAUDE.md` as a thin importer for `AGENTS.md` keeps cross-agent conventions synchronized and reduces instruction drift.^[raw/articles/xarticle-your-ais-memory-is-quietly-making-it-dumber-i-cut--2070966613994795489.md]

## Machina's bounded-memory rule set

Machina's source offers a deliberately low-tech memory ladder for a working agent: level 1 files loaded at startup, level 2 a meaning-retrieval store such as mem0 when the material outgrows context, and level 3 a graph of entities and facts with time windows when “what changed when” is the real question. The recommendation is to stop at the lowest level that solves the problem; most one-person businesses remain at level 1. ^[raw/articles/xarticle-how-to-build-and-scale-a-one-person-business-with--2081017272924361162.md]

The source's controls are a few-hundred-line cap for always-loaded memory, on-demand loading for the rest, review dates for entries, and old facts marked as replaced when a new version is written. It reports one production store logging 10,000 entries in a month with about 200 worth keeping, illustrating why forgetting and review are part of memory design. Identity files remain separate from job memory so saved facts cannot rewrite agent identity; a specialist instead gets a bounded memory, a knowledge-base slice, and a schedule/gate. ^[raw/articles/xarticle-how-to-build-and-scale-a-one-person-business-with--2081017272924361162.md]

## Related

- [[karpathy-llm-wiki]] — human-facing pattern that inspired this analysis
- [[knowledge-graph-rag]] — graph-based structured memory approach
- [[hermes-omi-obsidian-workflow]] — human-centric three-layer memory stack
- [[karpathy-claude-md]] — always-on instruction budgeting and behavior contracts for `CLAUDE.md`
- [[ai-memory-systems]] — broader ecosystem of persistent memory tooling
- [[mercury-agent]] — open-source implementation of these principles
- [[metacognition-human-ai-systems]]
- [[will-chen]]

## Marfin: context and memory as a dual-loop architecture

In the August 14, 2026 article, [[marfinxx]] treats context as volatile RAM and memory as persistent SSD/database storage. Context without memory produces an amnesiac agent that relearns its environment every run; memory without context becomes an uncurated retrieval swamp with conflicting facts. The source proposes synchronizing the two through a Dual-Loop Cognitive Architecture, claims persistent cross-session memory with up to 60% less active-token consumption, and labels the execution deterministic. These are source claims; no benchmark, runtime implementation or determinism proof is provided. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

```
Naive Approach:
[Raw Logs + Entire Codebase + Old Chats] ──> [LLM Context Window] ──> Context Rot & High Cost

The Unified Cognitive Stack:
[Persistent Memory Substrate] ──(Selective Retrieval)──> [Dynamic Context Engine] ──> [Deterministic Execution]
         ▲                                                               │
         └──────────────────(Async Consolidation Loop)───────────────────┘
```

### Four distinct memory tiers

| Memory Tier | Operational Role | Storage Substrate | Update Mechanism | Lifespan |
| :--- | :--- | :--- | :--- | :--- |
| **Working Memory** | Active prompt context, live scratchpad, tool outputs | GPU RAM / KV-Cache | Autoregressive token generation | Single inference turn |
| **Short-Term Episodic** | Chronological record of recent user turns and tool logs | In-memory KV store / SQLite | Synchronous append per turn | Single working session |
| **Long-Term Semantic** | Consolidated domain facts, user preferences, system models | Hybrid Vector DB + Knowledge Graph | Asynchronous offline reflection | Persistent cross-session |
| **Procedural Memory** | Validated tool workflows, self-correction rules, execution skills | Versioned policy files / Git repo | Reflection trajectory updates | Permanent system lifecycle |

This is Marfin’s four-tier operational hierarchy: working prompt/scratchpad/tool output lives for one inference turn; synchronously appended recent turns and tool logs form session-scoped short-term episodic memory; asynchronous offline reflection consolidates persistent semantic facts, preferences and system models; reflection trajectory updates produce validated procedural workflows, self-correction rules and execution skills in versioned policy files/Git for the permanent system lifecycle. It is not PAI’s work/knowledge/people/learning taxonomy, Machina’s three-level stopping rule, or Tony Simons’ 11-layer [[context-os]]. The described substrates are role-level alternatives, not evidence of one installed product stack. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

### Fast execution / slow maintenance: diagrams as source dataflow

```
┌────────────────────────────────────────────────────────────────────────┐
│ FAST INNER LOOP (Real-Time Turn Execution - Sub-Second Latency)       │
│                                                                        │
│  User Query ──> [Hybrid Search: Vector + Graph + Keyword]              │
│                         │                                              │
│                         ▼                                              │
│                 [MMR Diversity Re-Ranking]                             │
│                         │                                              │
│                         ▼                                              │
│                 [Scope AST & Budget Allocator]                         │
│                         │                                              │
│                         ▼                                              │
│  Fixed Prefix ──> [Structured KV-Cache Prompt] ──> [LLM Inference]    │
│                                                          │             │
│                                                          ▼             │
│                                                  [Tool Execution]      │
└──────────────────────────────────────────────────────────┬─────────────┘
                                                           │ Raw Traces
┌──────────────────────────────────────────────────────────▼─────────────┐
│ SLOW OUTER LOOP (Asynchronous Background Maintenance - Zero User Wait) │
│                                                                        │
│  Raw Traces ──> [Atomic Fact Extractor: ADD / UPDATE / DELETE]         │
│                        │                                               │
│                        ▼                                               │
│                 [Knowledge Graph Entity Linking]                       │
│                        │                                               │
│                        ▼                                               │
│                 [Ebbinghaus Decay Scoring & Eviction]                  │
│                        │                                               │
│                        ▼                                               │
│                 [Consolidated Long-Term Memory Substrate]              │
└────────────────────────────────────────────────────────────────────────┘
```

The fast inner loop runs during live interaction, described as milliseconds or sub-second latency: User Query → Hybrid Search (Vector + Graph + Keyword; prose specifies Dense Vector + BM25 Keyword + Knowledge Graph traversal) → MMR Diversity Re-Ranking → Scope AST & Budget Allocator → Structured KV-Cache Prompt, with a separate Fixed Prefix feeding that prompt → LLM Inference → Tool Execution. Only top-K relevant nodes and a compressed memory slice enter the prompt. Tool execution emits Raw Traces into the slow outer loop. Claims of no inference/tool latency overhead remain unmeasured. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

The slow outer loop is asynchronous background maintenance, described as running when the agent is idle with zero user wait: Raw Traces → Atomic Fact Extractor (diagram labels ADD / UPDATE / DELETE) → Knowledge Graph Entity Linking → Ebbinghaus Decay Scoring & Eviction → Consolidated Long-Term Memory Substrate. The CRUD prose separately includes NOOP for noise. The outer loop analyzes raw execution logs, updates entity relations, recomputes decay scores, prunes obsolete memory and resolves contradictions without delaying replies. Consolidated memory returns by selective retrieval to the dynamic context engine on subsequent turns/sessions, not by retaining the entire chat in the active window. The blueprint’s extraction trigger is specifically end-of-session; no scheduler, queue, idle detector, concurrency protocol or transaction policy is supplied. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

### Source-described ecosystem, not a combined deployment

Marfin lists Frontier Reasoning Models Fable 5, Claude Opus 5, GPT-5.6, Gemini 3.7 Flash and DeepSeek-V4 as providing native prefix caching, low-latency reasoning traces and high-fidelity tool dispatch. The article separately names Claude Fable 5 in its opening and Claude Sonnet 5 / Gemini 3.1 Pro in its caching section; these literal names are preserved without assuming availability or equivalence. Letta (formerly MemGPT) is described as operating-system-level management with core, archival and recall tiers; Zep Memory as a temporal knowledge graph for automated fact invalidation and relationship tracking; Cognee & Microsoft GraphRAG as graph-native pipelines connecting unstructured text to semantic entities; Aider & Claude Code as repository-mapping, scope-elision and KV-cache-optimization tools. A-MEM, Zep and Memory-R1 are cited for atomic-note CRUD. These examples are not instructions to connect all products, nor independent verification of their internals. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

The five source rules are: context is RAM and memory is SSD; cache the prefix and vary the tail; compress with ASTs/scope elision before injection instead of dumping raw logs; actively curate rather than accumulate raw volume; and decouple fast reasoning from asynchronous consolidation. Its claim that 50 curated atomic facts outperform 50,000 unmanaged conversational fragments has no supplied dataset or measurement. Detailed prompt ordering, AST example and retrieval parameter are in [[production-ai-systems-foundations]]; extraction JSON and forgetting are in [[agent-memory-systems]]. Keep this architecture distinct from Mercury Agent, Hermes/Context OS, PAI and the five-layer model-agnostic harness: the article establishes no implementation integration with them. ^[raw/articles/xarticle-autonomous-agent-architecture-unifying-context-eng-2088234998654472340.md]

## Reference-graph recall for a continuous Router

The November 1, 2026 [[deepseek-harness]] architectural proposal treats the context window as a cache: Inline imminent information; Spill oversized/rare information externally with a pointer. [[event-driven-agent-routing-context]] retains the complete three-stage contract: current object ID/summary → related IDs and spatial/temporal locality (first 50 characters, adjacent/replied-to IM messages, neighboring review comments) → capped content plus continuation pointer. No spill budget, memory database or read-tool API is specified. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

Its Chain of Recall assigns unique IDs to Triggers, Threads and Worker Sessions; each fetched object exposes next-hop IDs/summaries under the same Inline & Spill rule. Current-message Thread → related Worker → another code-review Thread is the concrete example. [[continuous-router-worker-agents]] owns global recent-task continuity while subscriptions bypass full-history loading. This is not Marfin's asynchronous consolidation/decay design or a solved long-term memory system: after months, memory is explicitly the bottleneck. [[super-agent-scheduling-evidence-boundaries]] retains shared-instance context versus isolated A2A/permission boundaries and unsolved credential hiding; [[persistent-agent-runtime-control]] separately locates durable session state in a database rather than endpoint daemons. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
