---
title: Agent Swarm
created: 2026-05-04
updated: '2026-12-31'
type: concept
tags: [agent, ai-agent, multi-agent, architecture, coordination]
sources: ["raw/articles/thread-defileo-2050656413006053793.md", "raw/articles/xarticle-youre-not-slow-youre-single-threaded-a-complete-gu-2059320043478081976.md", "raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md", "raw/articles/thread-anshuc-2138314290339971079.md", "raw/articles/thread-anshuc-2138314292076458440.md"]
related_entity: [[moonshot-ai]]
---

# Agent Swarm

Multi-agent architecture pattern where a **coordinator agent** spins up dozens or hundreds of **sub-agents** working in parallel, each handling a piece of a larger task, with results reported back to and merged by the coordinator.

## Key Distinction from Single-Agent AI

Most AI systems operate as a single worker handling one task at a time sequentially. Agent swarm architectures fundamentally change this by enabling:

- **Parallel execution** — many independent subtasks run at once instead of waiting in one queue
- **Specialized roles** — each sub-agent handles a specific slice of the task
- **Coordinated synthesis** — the main agent merges outputs into a coherent result
- **Memory isolation** — workers keep scoped context so early findings do not get pushed out of a single giant thread

## Why Single-Agent Loops Stall

Rohit's framing is useful even outside Kimi: the real bottleneck is often not model IQ but a single-threaded layout.

- **Time fails first** — fifty independent subtasks run 50× slower in series than in parallel.
- **Memory fails second** — one context window becomes one overloaded desk.
- **Handoffs stay manual** — the human becomes project manager for the machine, splitting work and ferrying outputs between chats.

A swarm removes the human from most of that glue work by making coordination its own first-class job.

## Graph-first scale-up

The July 2026 [[0xwast3]] article adds a dependency-first refinement to the swarm pattern: parallelism is earned by proving that nodes do not consume one another's outputs. The coordinator should draw the graph, dispatch independent nodes, and reserve edges for real data or shared-resource dependencies rather than treating every "and then" as a wait.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

At larger sizes, direct fan-in is unsafe because all raw worker outputs can exceed the synthesizer's context. The source's remedy is layered fan-in: summarize bounded batches, then consolidate the summaries, while checking that the number of returned nodes matches the expected count so silent worker failures remain visible. This makes [[agent-swarm]] a graph-shaping problem, not merely a worker-count setting; [[graph-engineering]] captures the reusable method.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Spec-Driven Prompting

The critical unlock for agent swarms is treating prompts not as instructions but as **specifications**:

- Write a markdown brief defining the job, valid sources, output format, and conflict rules.
- Let the orchestrator turn that brief into worker assignments.
- Re-run weak slices surgically rather than restarting the whole job.

Prompts written at the wrong abstraction level cause the “fragile” behavior often blamed on swarms.

## Examples

- **Web agency** — sub-agents scrape directories, evaluate sites, generate mockups, draft outreach, and summarize the market in parallel.
- **Data scraping** — regional or company-level workers validate large datasets against live sources simultaneously.
- **Code optimization** — many search / implementation strategies run side by side while the coordinator keeps the best edits.
- **Competitive research** — one orchestrator decomposes dozens of companies or sources into independent worker jobs and returns a finished folder instead of a single long chat reply.

## Implementations

- **[[kimi-k2.6]]** — 300 sub-agents, 4,000 coordinated steps
- **[[claude-sub-agent-pattern]]** — coordinator + specialist worker pattern in Claude-centric stacks

## Related

- [[kimi-k2.6]] — primary high-scale implementation in the current wiki
- [[moonshot-ai]] — publisher of swarm-capable models
- [[defileo]] — author who first documented the K2.6 swarm architecture in the wiki
- [[rohit]] — later source emphasizing throughput, memory, and handoff bottlenecks

## Inventory-backed graphics swarm: Anshu's bounded case
[[anshuc]] reports 1500 Astra agents, 10B tokens and 24 hours for an unnamed Emerald graphics/emulation experiment. [[agent-remaster-swarm-workflow]] preserves the complete creator workflow: region/sprite/move inventory and dependency graph with % coverage; human/Astra Littleroot and first-battle exemplar; on-device [[pixal3d]] for humanoids; native Mac rather than iOS-simulator contention; Swift compile-latency critique/C/ObjC recommendation; merge vaguely-correct compiling work before detailed review, then file follow-ups. This is a throughput/verification tradeoff, not proof of concurrency, complete quality or a general safe merge policy. No graph/harness/runtime/worker trace is supplied. [[agent-remaster-model-and-token-evidence]] separates mixed-model totals, exceptional quota resets and disputed cost claims. ^[raw/articles/thread-anshuc-2138314290339971079.md]


Earlier sections above retain their original source attribution: ^[raw/articles/thread-anshuc-2138314290339971079.md]

## Priority-versus-age follow-up scheduling
[[anshuc]] reports the best of several tried approaches as P0-4 task priorities plus X% of agent slots for highest priority and (100-X)% for oldest tasks to avoid indefinite backlog; Piefayth reports recursive follow-ups and prioritizing/delegating a pile. [[agent-remaster-swarm-workflow]] retains both complete bodies, unanswered 1500-agent/computer/Codex/persistence-mode questions, TDD and simslim counterproposals. No concrete X, scheduler implementation, concurrency trace, stopping rule or measured fairness guarantee is supplied; deferred review remains a source-specific throughput tradeoff, not a universal merge policy. ^[raw/articles/thread-anshuc-2138314292076458440.md]
