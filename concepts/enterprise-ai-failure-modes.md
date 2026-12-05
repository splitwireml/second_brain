---
title: Enterprise AI Failure Modes
created: 2026-05-03
updated: 2026-12-05
type: concept
tags: [agent, ai-agent, automation, enterprise]
sources: [raw/articles/if-ai-is-so-great-why-isnt-it-working-varick-2026-04-30.md, raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]
related_entity: [[varick-agents]]
author: [[vas]]
---

# Enterprise AI Failure Modes

## Overview

Despite dramatic improvements in LLM capabilities (GPT-o3 through GPT 5.5, Claude Opus 4.7, Gemini 3), enterprise AI failure rates remain flat at ~80-95% across multiple research firms (BCG, Deloitte, RAND, IBM, McKinsey). The bottleneck is not the models — it is the **process** underneath.

Source: [[varick-agents]] analysis by [[vas]] (@vasuman), April 2026 X Article.

## The Four Failure Modes

### 1. Skipping the Audit

The single biggest predictor of AI pilot failure: building before understanding the actual workflow.

Most companies scope from a documented SOP, build for that, ship, then discover the actual workflow differs in 30-70% of cases (the **conformance gap**). In exception-heavy workflows (AP exception handling, supply chain disruption), the gap routinely exceeds 70%.

The fix: 4+ weeks of workflow auditing before touching a model.

### 2. Over-relying on LLMs

LLMs are applied to parts of the work that don't need them — extracting values from documents, routing based on numbers, simple comparisons.

Production systems that work are 85% code / 15% LLM. The LLM goes where **judgment** lives: extracting structured data from unstructured invoices, classifying exceptions, drafting explanations for reviewers. Everything else is database queries, comparisons, deterministic logic.

### 3. Agent Sprawl

Every employee with AI access builds their own agent. Multiply across a 200-person ops org and you get 50-100+ disconnected AI workflows, each with its own ingestion pipeline, approval logic, logging, model config, and prompts.

When a model gets deprecated or an API changes, all 50-100 break simultaneously. No one is on call. Security, compliance, and governance are nonexistent across the fleet.

The fix: a **single orchestration layer** with shared infrastructure for ingestion, approvals, audit logging, and model routing.

### 4. Treating AI as a Side-Project

Traditional software, once built, stays built. AI requires continuous tuning: models deprecate, pricing changes, rate limits tighten. The April 2026 Claude Code degradation (Max subscribers hitting quota in 19 minutes instead of 5 hours) is an example of what happens when you build on fragile assumptions.

Successful deployments treat AI as **continuously evolving infrastructure** with a dedicated team for ongoing optimization.

## Why Software Engineering Works

AI works at scale for software engineers because engineering work is:
- **Bounded** — scope lives inside a file or module
- **Checkable** — compilers and tests run in seconds
- **Structured** — code in version control, deterministic pipeline
- **Verifiable** — pull requests as discrete reviewable artifacts

Enterprise functions (finance close, sales ops, ops) are exception-heavy, undocumented, and span multiple non-interoperable systems. The AI failure mode is not technical — it is operational.

## Related Concepts

- [[varick-agents]] — the company documenting these failure modes
- [[agent-teams]] — multi-agent architecture; relevant to the "single orchestration layer" fix
- [[building-effective-agents]] — Anthropic paper; Varick cites its "simplest solution" guidance
- [[vibe-coding-in-production]] — related anti-pattern in production AI usage
- [[ai-agent-automation]] — broader AI agent automation context

## October 2026 extension: department-led transformation

In “Where to Begin With AI Transformation” (October 19, 2026), [[vas]] (@vasuman), identifying himself as CEO of [[varick-agents]], turns the failure taxonomy into a discovery→value agreement→process redesign→deployment→expansion framework. He claims experience from Fortune 50 enterprises to strong PE-backed companies and says discovery contains close to all the value. This is Varick's commercially interested account, not independently verified enterprise evidence. All October claims below derive from this one local article. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

### Scope, organizational boundaries, and claimed stakes

- Reject a uniform promise of 90% efficiency gains. Vas recounts an unnamed client firing Deloitte after 3 months of poor discovery, criticizes both consultants and “applied AI companies” that interview without knowing what to ask, and estimates fewer than 1,000 people worldwide can combine efficient, accurate discovery with successful implementation. These are his assertions, not measured population or vendor findings.
- Transformation is described as invasive and client-specific: bad work wastes months and breaks migrations; good work can double margins and make a team of 150 operate like 300. Neither outcome is guaranteed or demonstrated by audited accounts here.
- Start discovery inside a department, but agents must span its dependencies: Finance involves Sales, Operations and HR; Sales Ops involves Finance and Marketing; HR involves IT. His assertion that there is no department-specific agent is an organizational-design position, not a technical impossibility claim established by the export.
- Inspect every system of record, process flow, rule, agent and person. A procure-to-pay process crosses accounts payable, procurement and receiving; payroll exceptions can delay the monthly close. Optimizing only AP exceptions misses upstream procurement/receiving problems. Individual SLAs can be met while handoffs make the total process take 3 weeks. He calls these upstream and downstream dependencies.
- Rank departments on **volume** (process runs per month), **cost** (CFO baseline) and **reach** (departments touched). His usual order is finance, sales operations, HR/procurement/operations, then legal/marketing; he reports around 40% of Varick projects in the office of the CFO and 25% in Sales operations. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

### Diagnose one of three starting positions

1. **Not started:** security, legal or a new ERP migration blocks progress. Vas rejects “we just have to get our data in order” as a prerequisite: use transformation to expose/remedy data gaps. He contrasts this with 20,000 idle seats, hypothetical billing of $10M/month, or a “center of excellence” restricting work to 40 'best use cases' ranked over 6 months. These are rhetorical examples, not a named customer's invoice.
2. **Copilot plateau (his most common case):** Copilot or ChatGPT Enterprise deployed in the last 2 years; training and hundreds of employee agents increase usage for months, then plateau, with meeting summaries but no P&L change. He cites McKinsey's **2026 State of AI survey** for 80% saying AI improved productivity versus only 37% reporting any earnings impact. Those are source-described survey claims; the linked report was not retrieved.
3. **Stuck pilots (his worst case):** after 9 months, pilots remain non-production because they were built within one team, without process mapping or a pre-agreed metric. Happy-path demos fail on the first exception with no value assigned to fixing it; company-wide fatigue then makes restarting difficult. His claims that AI works for competitors and they will crush laggards are advocacy, not verified competitive evidence. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

Vas distinguishes **10-20% faster** prompted copilot work, bounded by user prompting ability and at best 8 hours/day (9-5), from his claimed **60-90% improvements in efficiency** when background agents operate in existing systems and contact humans only for exceptions. His illustration is a 12,000 person company with 1,200 Copilot users who are 15% faster for a third of their day: he calls this 24 minutes/day back, without changing jobs or the cost line. He contrasts a 40 person AP department automating 75% of work with a 30 person cost-line reduction. These are the article's illustrative numbers, not recalculated savings or evidence of actual layoffs. Its TLDR separately describes background agents doing 60-90% of supplied workflows; that coverage wording is not silently treated as the same metric as efficiency improvement. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

### Seven-step operating sequence and distribution-company example

Vas describes an unnamed global distribution company one year after a copilot rollout to 12,000 employees, with 3 stalled pilots and a CEO seeking board results in 16 weeks. No client identity, event-log extract, financial statement, evaluation dataset or independent validation accompanies the account. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

1. **Pick the highest-scoring department.** Finance wins on process volume and reach: a 20-day month-end close, 700 AP exceptions/month, and 4 departments involved. Sales operations is second; legal is lowest because of low process volume.
2. **Agree on value and write it down.** CEO, CFO and controller select KPIs in 3 categories: time and/or cost; revenue **after token spend**; and risk. Record baselines in a one-pager: 20 days to close, 700 exceptions/month and $31/invoice versus the assumed $5. Vas says this is the one-pager the CEO takes to the board in week 16.
3. **Map the as-is process.** Compare documentation with ERP event logs **and** interviews with people who do the work. The documented process had 11 steps; fieldwork found 20 in the ERP plus 4 more in email. Half of the extra steps stemmed from intercompany invoices lacking a purchase order, omitted from documentation. Neither interviews nor logs alone are presented as sufficient.
4. **Design the to-be process.** At every step ask whether to delete it, replace it with code or use an agent. Of the example's 20 finance steps, **7 deleted + 4 code + 6 agents + 3 human**; auditors require the last 3 to remain human, and people also receive agent exceptions. Do not merely automate the as-is. Vas cites McKinsey's 2026 survey for almost 75% of companies making money with AI fundamentally changing processes, versus only about 25% of others; these remain his description of the external report.
5. **Build on existing systems.** No migration or new login for employees. Agents are mostly code; a model handles only unpredictable input, such as a new invoice layout or general-ledger coding based on the previous 1,000 invoices. Persist everything learned about the company in a **company brain**, so a second department starts with that knowledge. The article names no model/version, storage product/schema, integration API, agent framework, prompt, command or permission implementation. See [[company-brain]] for the shared-knowledge concept, not an implied Sentra implementation.
6. **Shadow, compare, then authorize action.** For the first 2 weeks, run full volume in shadow mode **without action**; review every agent/human disagreement. From week 3, permit actions only where all checks are coded and the team is **99%+ sure**, normally around 50% of cases. By week 12, he says agents handle about 90%, with humans retaining the rest. The confidence wording is not a specified calibrated probability, measured accuracy or a supplied gate implementation; shadow mode is not permission to write to production.
7. **Develop internal builders during every step.** Identify the 5-10% already improving their own work with AI; give a day's training and run a leaderboard on **time saved with skill files**, not tokens consumed. Have them build agents for the next department. Everyone else receives background agents rather than a mandate to become an AI builder. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

Vas reports that after 4 months the example closes in **8 days** and AP handles **fewer than 50 exceptions/month**, then repeats the same steps in sales operations. His TLDR describes this as **16 weeks**, with a person doing **3 of the 20 steps**, versus a prior **20-day** close and **700 exceptions/month**. Preserve both timeline phrasings. The earlier as-is inventory of **20 ERP + 4 email** is not reconciled with the later **20 finance steps** allocation; no disposition of the 4 email steps is supplied. The anecdote reports process outcomes, not realized cost-line savings, return on investment or causal experimental proof. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

### Adapt entry, not the seven-step framework

- **No rollout yet:** start at step 1, do not roll out company-wide, and involve security, legal and finance in **week 1**. Vas attributes to **SailPoint**, as of **October 2026**, that **79%** of organizations have production AI agents but only **2%** use identity-security tools built for them. This local article does not independently establish adoption, security coverage or safe deployment.
- **Seats already deployed:** keep Copilot seats because people remain quicker; inspect usage, identify the **top 10%** as the step-7 builder cohort, then choose a department. This usage-ranking heuristic is distinct from his general **5-10%** builder estimate and from the leaderboard metric of time saved.
- **Pilots underway:** assign each a number as in step 2, kill pilots that cannot be valued, fold the rest into the selected department and map the full process as in step 3. A pilot may cover only **1 step**, saving **8 minutes** in a **22-day** process. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

### Delivery incentives, operator/engineer partnership and evidence limits

Vas argues that seat vendors can sell visible progress, big consultancies sell workshops/interviews and **40 use cases** through a **1-5 scoring grid**, and labs sell engineers rather than the organizational discovery needed. He says **OpenAI** launched its **deployment company in May**, backed by **19 partners** supplying **$4 billion**, and **Microsoft** launched **Frontier Company in July**, backed by **$2.5 billion** and around **6,000 embedded engineers and industry experts**. These are his external-launch descriptions, not independently checked dates, funding or staffing; no year is added to the month-only launch wording. **Anthropic** appears in the cited CIO.com article's destination/title, not as a separately described deployment-company launch. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

The local source quotes the **CIO of Vistance Networks**, writing in **CIO.com on October 13, 2026**:

> We are spending millions sending AI experts to learn business. We should be sending business operators to learn AI.

Vas calls that half right: business operators alone cannot complete the work, especially shadow-mode rollout and a **SOX audit**; operators and engineers are both needed. The quote is preserved from the local article, not verified against CIO.com. The embedded tweet **2105083554631942541** is only a reference in the export; its contents are unavailable and supply no additional evidence. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

For **Varick** (@varickagents), Vas describes department-level pods of operators and engineers, discovery, CFO agreement on numbers and agents built over existing systems, claiming about **4 weeks per agent from build to production**. His stated offering includes strategy/training, process mapping/reengineering, building/deploying agents, then optimizing/expanding them. The article ends with a book-a-call CTA to `https://varickagents.com` and a newsletter CTA to `https://www.varickagents.com/newsletter`; those body destinations are preserved without resolving them. Discovery is not sold as a universal product. This is a provider's framework and anonymous case study, not independent due diligence on Varick, Deloitte, McKinsey, SailPoint, OpenAI, Microsoft or the cited CIO. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]

Relationship to [[enterprise-ai-readiness-gap]]: organizational self-knowledge remains important, but Vas explicitly makes data cleanup and process discovery part of transformation rather than a reason to delay starting. His retained auditor steps and exception escalations are a concrete [[human-in-the-loop]] boundary, not a claim of full autonomy. No external link, embedded tweet, model capability, security tool or financial result was verified during local ingestion. ^[raw/articles/xarticle-where-to-begin-with-ai-transformation-2112287872615387215.md]
