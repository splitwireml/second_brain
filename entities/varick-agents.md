---
title: Varick Agents
created: 2026-05-03
updated: 2026-12-05
type: entity
tags: [company, agent, ai-company, enterprise]
sources: [raw/articles/if-ai-is-so-great-why-isnt-it-working-varick-2026-04-30.md, raw/articles/xarticle-httpstco4itbcdfjck-2059397823674958265.md, raw/articles/xarticle-how-to-become-an-applied-ai-engineer-2074519552277336571.md, raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]
---

# Varick Agents

Enterprise AI deployment company founded by [[vas]] (@vasuman). Specializes in bringing AI into large enterprises to do real work without forcing massive migrations off systems of record.

## Position

Varick's core thesis: **the models are not the bottleneck**. Enterprise AI failures trace to process problems, not model capability. The company embeds operational fieldwork inside enterprises — auditing workflows, decomposing work into deterministic vs. judgment components, and building production agents on a single orchestration platform.

## Key Claims

- 18 months deploying AI agents inside enterprise teams (finance, sales, ops, engineering, marketing) at companies doing $500M to $5B+
- Varick is taking on new clients doing over $2B in revenue starting June 1, 2026
- Hiring as of the April 2026 X Article

## The "AI Isn't Working" Article

[[vas]]'s April 30 2026 X Article became a widely-discussed analysis of why enterprise AI adoption fails at 95%+ rates despite model improvements:

### Key Statistics Cited

- MIT NANDA GenAI Divide (August 2025): 5% of integrated AI pilots pull millions in value; 95% have nothing to show
- BCG: 4% have hit AI value at scale
- Deloitte: 6% achieve AI ROI within a year
- RAND: 80%+ of AI projects fail (twice the rate of normal IT projects)
- IBM: 75% of AI initiatives haven't delivered expected ROI
- McKinsey: 78% report regular AI use; 80%+ report zero EBIT impact

### Why AI Works for Engineers But Not Enterprise

Software engineering has four properties that make AI succeed:
- **Bounded**: functions take inputs and return outputs, scope is explicit
- **Checkable**: compilers and tests provide fast feedback (seconds)
- **Structured**: code lives in files, version control, deterministic build pipeline
- **Verifiable**: pull requests are discrete artifacts reviewable in 10 minutes

Enterprise functions (finance, sales, ops) are exception-heavy, undocumented, and span multiple non-interoperable systems. The conformance gap between documented SOP and actual workflow routinely runs 30-70%.

### The Four Enterprise AI Failure Modes

1. **Skip the audit** — build before understanding the actual workflow; conformance gap causes 30-70% exception rates
2. **Throw everything at LLMs** — 90% LLM calls instead of deterministic code; expensive, slow, hallucinates
3. **Agent sprawl** — individual employees build disconnected agents (50-100+ across a 200-person org), no shared spine, breaking in production
4. **Treat AI as a side-project** — budget like traditional software instead of continuously-evolving infrastructure

### What the 5% That Works Does

1. Audits 4+ weeks before building
2. Decomposes work until most is deterministic; LLM goes ONLY where judgment required
3. Builds a single orchestration layer (shared context, shared audit logs)
4. Stays model-agnostic (abstractions at task level)
5. Treats deployment as continuously evolving infrastructure with dedicated tuning team

## 2026-07-09 Update

A July 2026 X article by [[eyad-khrais]] extends [[varick-agents]]' hiring/public-education material into an applied AI engineering role definition: build evals for outcome and trajectory, engineer the model harness around tools/context/state/guardrails, and treat multi-agent production systems as distributed systems with single-writer ownership, idempotency keys, and explicit handoffs.

## 2026-06-11 Update

A May 26 bookmark for [[varick-agents]] failed to export locally, so the wiki keeps [[xarticle-httpstco4itbcdfjck-2059397823674958265]] as a placeholder tied to the existing enterprise-AI cluster for future recovery.

## Related

- [[building-effective-agents]] — Anthropic paper on agentic AI; Varick cites its "find simplest solution" punchline
- [[agent-teams]] — multi-agent collaboration; Varick's orchestration layer relates to agent team architecture
- [[enterprise-ai-failure-modes]] — the failure taxonomy Varick's April article helped popularize in the wiki
- [[minimax-m27]] — open-weight model with agentic capabilities

## October 2026 department-led deployment account

[[vas]], identifying himself as Varick's CEO, describes a pod of operators and engineers starting with department-level discovery, agreeing figures with the CFO and building agents over existing systems rather than forcing a migration or new employee login. The offered scope runs from strategy and training through process mapping/reengineering, agent build/deployment and optimization/expansion. He claims about 4 weeks per agent from build to production, around 40% of projects in the office of the CFO and 25% in Sales operations; these are provider claims, not independently checked delivery statistics. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

[[enterprise-ai-failure-modes]] contains the full three-state diagnosis, seven-step transformation framework and anonymous global-distribution case. The article reports a 20-day close becoming 8 days and 700 monthly AP exceptions becoming fewer than 50 after 4 months (also described as 16 weeks), with 3 human steps remaining from 20 finance steps plus escalated exceptions. Those process outcomes do not establish realized headcount savings, ROI or causal experimental evidence. The company-brain handoff to later departments is covered in [[company-brain]]; no named model, integration API or storage implementation is supplied. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]
