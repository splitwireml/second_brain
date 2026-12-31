---
title: Graph Engineering
created: 2026-07-25
updated: '2026-12-31'
type: concept
tags: [agent, ai-agent, multi-agent, orchestration, architecture, agent-systems, workflow, tools]
sources: ["raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md", "raw/articles/github-block-buzz-readme-2026-08-07.md", "raw/articles/github-block-buzz-workflow-schema-2026-08-07.md", "raw/articles/thread-anshuc-2138314290339971079.md", "raw/articles/thread-anshuc-2138314292076458440.md"]
related_entity: [[0xwast3]]
---

# Graph Engineering

Graph engineering is a dependency-first way to design multi-agent workflows as explicit directed graphs instead of defaulting to a sequential chain. The reusable question is not whether two tasks appear next to each other in a prompt, but whether one task actually needs the other's output.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Loops versus graphs

A loop is one unit of improvement — try, check, adjust, and retry. A graph is a network of such units whose nodes own one job and whose edges represent real dependencies. A chain is therefore a valid but often wasteful graph: removing fake edges exposes independent work without removing verification.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Nodes and real edges

- **Node** — one agent, one job, one input, and one output.
- **Data edge** — the downstream node genuinely consumes upstream output.
- **Resource edge** — apparently independent nodes still need ordering because they share a file, rate-limited API, or other mutable resource.
- **No edge** — independent work can run concurrently.

This distinction prevents "and then" from becoming an accidental latency tax and makes shared-resource conflicts visible before dispatch.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Layered fan-in

At scale, the coordinator should fan out independent nodes and fan them back in through bounded layers rather than pushing every raw result into one context window. Summarize groups of workers first, then consolidate those summaries. Each barrier should compare the number of returned results with the expected count and surface missing nodes instead of silently producing a partial report.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Failure boundaries

The source identifies three recurring breaks: context collapse at large fan-in, false independence caused by shared resources, and silent worker failure hidden by an apparently complete synthesis. The orchestrator's job is to decompose the task, identify the edges, dispatch the graph, and enforce completeness checks; it should not become another worker doing the work itself.^[raw/articles/xarticle-graph-engineering-how-to-run-1000-ai-agents-in-par-2079899723947712845.md]

## Buzz as a graph substrate, not a graph executor

[[buzz]] contributes the durable substrate a graph coordinator often lacks: signed worker identities, channel-scoped context, searchable events, workflow triggers, and an audit trail. Its current YAML workflow engine is explicitly ordered and sequential, however. Conditions can skip steps and outputs can feed later templates, but the schema has no first-class node dependency declarations, parallel fan-out, fan-in barriers, missing-result checks, or graph scheduler. An external graph orchestrator can use Buzz as its event bus and evidence ledger while retaining dependency state and scheduling elsewhere.^[raw/articles/github-block-buzz-readme-2026-08-07.md][raw/articles/github-block-buzz-workflow-schema-2026-08-07.md]

## Related

- [[multi-agent-orchestration]]
- [[agent-swarm]]
- [[agent-teams]]
- [[dynamic-workflows-in-claude-code]]
- [[loop-engineering]]
- [[human-in-the-loop]]
- [[0xwast3]]
- [[buzz]]
- [[buzz-for-graph-loop-pipelines]]

## Inventory and visible coverage in a remaster swarm
[[anshuc]] says Astra inventoried every region, sprite and move and made a huge dependency graph so the human could inspect % coverage; he claims this prevented progress misrepresentation. [[agent-remaster-swarm-workflow]] retains that claim plus exemplar-style calibration, shared-iOS-simulator contention, native Mac builds and merge-first/follow-up policy. This adds domain-inventory completeness as a proposed graph-accountability surface, not an inspected graph or proof every sprite/tile/move was correct. The root's 1500 agents/10B tokens/24 hours and reset-dependent mixed-model economics remain separate claims in [[agent-remaster-model-and-token-evidence]]; no node schema, actual coverage denominator or scheduler is supplied. ^[raw/articles/thread-anshuc-2138314290339971079.md]


Earlier sections above retain their original source attribution: ^[raw/articles/thread-anshuc-2138314290339971079.md]

## Coverage correctness versus progress and queue age
The separate [[anshuc]] workflow export adds Clear Inference's report of an audit finding no missing days but 9 other gaps and a question about falsely covered regions; that audit is their own anecdote, not a validation or failure measurement of Anshu's graph. Anshu's separate P0-4, X% highest-priority/(100-X)% oldest-task scheduler proposal addresses follow-up backlog, not dependency correctness or an audited coverage denominator. [[agent-remaster-swarm-workflow]] retains complete bodies and unanswered scope/runtime questions. Earlier no-scheduler wording above refers to the first export; no executable scheduler, selected X, graph schema, fairness proof or test is supplied by this reply either. ^[raw/articles/thread-anshuc-2138314292076458440.md]
