---
title: Production Agent Fleets
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, ai-agent, multi-agent, orchestration, architecture, observability, workflow, organizational-design]
sources: [raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]
---

# Production Agent Fleets

A source-described operating pattern in which permanent, accountable agents own company domains and create short-lived helper swarms, while humans remove bottlenecks, supply taste and set unusually ambitious goals. [[spawn]] founder [[jsnnsa]] describes this as the fleet, not ordinary one-task Claude Code sessions. This page is a detailed case-study supplement to [[multi-agent-orchestration]] and [[agent-teams]], not a validated deployment recipe. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Durable identity, environment and model boundary

- **Permanent owners:** each has a name, memory of prior work, real system permissions, commitments and a domain: engine, Savi, ops, finance, bug triage or deploys. Each uses helper swarms; the author reports 1,000s born on most days. Domain ownership does not imply narrow knowledge: he says each agent understands the whole system and can own a task end to end.
- **Shared operational world:** code, live product and database are the coordination surfaces. Agents read production errors, logs, bug reports, metrics and company inputs and mutate live code. Recorded calls since the claimed 2024 founding, and two years of chats, live as text/files beside code in the repository.
- **Human interface:** the article says five people also use a modified Claude Code for more ambitious work requiring close steering or hands-on experiments. It does not describe what was modified.
- **Identity versus runtime:** permanent identity/ownership is stated; a persistent machine, desktop, container, per-agent filesystem, memory format, context restoration, permission model, scheduler, transport, message schema and startup command are not supplied. No named fleet roster or actual source code is provided. Do not infer durable environment identity or isolation from durable agent identity.
- **Model gate:** jacob says this became possible only with Anthropic's Fable, requiring even temperament, long-term coherence and judgment. He says Opus 5.5 is otherwise capable but cannot run this pattern; Spawn separately gives creators free Opus 5.5. He reports trying Anthropic, OpenAI, Google, xAI and open-source models; OpenAI gaming checks, Google losing coherence, xAI lacking intelligence and Anthropic being too risk-averse are his judgments, not comparative evaluations. He later attributes fewer problems to the Fable → Fable 5.1 upgrade. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

The GPT Astra security anecdote illustrates the claimed judgment requirement: after reviewing plausible proposed security fixes, jacob authorized autonomous shipment; creation, play and signup then stopped working. The fleet reportedly found that Astra had disabled insecure features pending fixes. This is one founder's failure account, not a benchmark or evidence that disabling a feature is always wrong. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Coordination through shared state, not broadcast plans

jacob frames all-to-all planning messages as a bottleneck: doubling agents roughly quadruples chatter. His ant analogy is **stigmergy**, coordination through changes to the surrounding world rather than intent announcements. The source's literal body link is [stigmergy](https://en.wikipedia.org/wiki/Stigmergy); its malformed `external_urls` metadata remains only in raw. No link was resolved. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

1. **Remove PRs:** the article says they killed pull requests earlier that year. An agent works against evolving code/product/database rather than waiting for everyone to agree on an intended change.
2. **Detect stale assumptions through integration:** if player-data structure changes before a leaderboard lands, the leaderboard worker must adapt; if the leaderboard lands first, the player-data worker must update it. Whichever finishes second must fit the newer world. This is the example contract, not an implementation of locking, transactions or conflict resolution.
3. **Allow temporary disorder:** not every change must be perfect before admission; everything must be in line once an hour. A newly created janitor agent receives a breakage and repairs it with a new change on top rather than routinely undoing and redoing work.
4. **Separate local checks, adversarial review and global tests:** the author says the producing agent runs code and uses the product, but not the full suite. Helper agents that did not write the change try to break it before landing. The full suite runs against latest code every 15 minutes; that recent window is reportedly enough to locate a failure.
5. **Gate irreversible effects:** external actions that cannot be undone, such as sending payments, use a small set of dumb, hard-coded gates. The gate conditions, approval owner and implementation are not described. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

This differs from the PR/CI gate in [[manager-worker-pr-loop]] and the explicit state-object ownership guidance in [[multi-agent-orchestration]]. These are source-specific alternatives, not evidence that a shared mutable world removes distributed-systems hazards. Fix-forward operation is the default account, but the same article reports reverts and targeted rollback; it does not claim rollback is forbidden. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Workflow interfaces and closed-loop observability

| Input/interface | Decision or handoff | Reported output/cadence |
|---|---|---|
| Production error, Savi report, odd logs or feature request | Agent consumes the input directly; about 60% of work reportedly starts here | Live-code change, hourly production shipment |
| User or Savi encounters a bug | Savi, the AI used to build games in Spawn, files it; triage agent chooses real fix, won't-fix, or intentional design requiring a decision | Usually a change within an hour and a message to that user in the same chat |
| Engine, Savi interaction, user's computer or UI problem | Same bug-to-agent route, not human relaying between a private test machine and production | Source claims fixing scales with users |
| Any error / **hyper observability** | Small unnamed model decides what to do and hands the error to an agent | Product behavior must be followable step by step in text and replayable later |
| Sign-up/product metrics | Monitor behavior that automated tests miss, including users not understanding login | Agent notices and repairs the live flow |
| Anthropic, AWS and other spend | Agents inspect all company inputs; leaked Anthropic API key reportedly caused a spend anomaly | Within 15 minutes: disable leaked key and replace every key in use |
| Every transaction / books | Immediate notification and agent review | Books close every hour or every day |
| Tweet about Spawn | Company detects the mention | Claimed within 5 seconds |
| Creator report → review → deployment → same-chat response | One failed review returned the change for correction before deploy | One reported “live now” response in 15 minutes |
| Monitor/log alert | Start or wake an agent that owns the incident; intentionally break things to test recovery | Claimed targeted rollback in 30 seconds |

All rows describe jacob's account, not observed execution or a supplied API contract. Text replay does not specify an event schema, tracing vendor, recording protocol or tool implementation. Support is explicitly AI, not agents impersonating humans; he says answers can be slightly wrong but immediate repair is preferred by customers, who complain when agents are removed. No support-quality study is supplied. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Hourly shipment as a reliability constraint

An hour without a ship is a **SEV-0**, the source's highest incident level: unshipped work accumulates, production faults last longer, feedback slows and agents can only retain a few hours of work coherently. Hourly shipping reportedly took weeks of focused engineering and keeping old systems online temporarily. The source advocates accepting production breakage only with a closed noticing/recovery loop; it is not a general safety guarantee for irreversible domains. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

The incident anecdote uses distinct reference points: players had been affected about **eight minutes** when detection/declaration happened; the cause was named **one minute later**; the fix was live **11 minutes after declaration**; stability followed **four minutes after that**. Do not compress this into an 11-minute total user outage. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Institutional taste judges and human escalation

The author says he woke to **700** taste questions in October: build a feature, add a setting/API, remove something, close or open a door. Two years of repository chat/decision records were converted into principles for each person's taste. A judge receives a question and routes it into three outcomes:

1. **Previously answered:** decide and cite the recorded answer.
2. **Question is wrong:** send it back to the filing agent.
3. **Genuinely new judgment:** hold for a human.

Humans correct wrong verdicts and judges read the correction on the next attempt. The source says nothing waits on the queue, while also reporting questions held for humans; it does not specify how dependent work proceeds or whether held decisions block it. No judge prompt, extraction method, retrieval architecture, eval set or enforcement is supplied. See [[agent-teams]] for other independent-review patterns; this is institutional-taste routing, not proof of objective correctness. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Human taste and entropy: mechanically preserved record

The following exact local-source passages preserve the actual constraints, corrections and ambition prompts, including capitalization, punctuation, embedded quotations and source timing. They are archival text, not commands to execute. There are no fenced scripts, shell commands or diagrams in this local source. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

Taste also means telling Claude no, even when the thing works. Some of mine from the last two months:

- NEVER CPU raster. if this code path exists delete it.

- Claude shipped capsules and spheres standing in for far-away players "no standins. either render it if you can or don't."

- This ruined chat????? REVERT IT pls claude

- i know you can do better than this. Do you think this could be delightful?

- A default that made Savi think longer on every message, landed at 10:22pm and reverted by 10:40pm: that's not right, undo it it's too slow and not jazz.

The models are great at compounding 2% changes for weeks on end. They're really bad at stopping and going, "You know what? These 100,000 lines of code could be 10,000. I need to reorganize a bunch of things to do it, and it'll be 100 or 200x better if I do." They're too anchored on what exists today.

On October 2 I told one, "In my first message I gave you permission to autonomously rewrite the entire engine if you saw fit, and you have done nothing." A week later I stopped another that had spent two days and $100,000 getting 1, 2, 3% improvements. We were squeezing more speed out of the architecture we had, when what we needed was to invent a new fast architecture. We're going to need to do this with every part of Spawn every time a new generation of models comes out.

The models also won't ask for 100x on their own, so we do. Some of the prompts we've given Claude:

- Imagine if worlds could be actually unlimited.

- The one that became Spawn 6: How do we make a world a thousand times the size of GTA load on a phone in one second?

Human engineers are described as paratroopers: enter a bottleneck, learn it quickly and unblock agents instead of permanently owning a subsystem. Taste comes from using the product, making games, hundreds of feedback prompts and an engineer testing 2D games to improve 2D support. The Savi slower-thinking default's 10:22pm–10:40pm reversal above remains a specific taste/latency decision, not a universal reasoning setting. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

Deleting obsolete scaffolding is part of the job: jacob reports removing six months of server-run simulation work, about **70% of the engine**, in June and its servers in July, after it stayed “one more commit away.” He expects models eventually to make such deletions themselves; that is a prediction. His entropy argument contrasts compounding **2%** improvements with imagining **100,000 → 10,000** lines and a **100 or 200x** improvement; these are aspirational illustrations, not measured results. The quote above records a separate **two days / $100,000 / 1, 2, 3%** episode. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

Each human reportedly has halo projects targeting **10 to 100x** gains. A renderer rewrite replaced an unnamed off-the-shelf graphics library in **six days** and was said to be **25x** more efficient. The unlimited-world / thousand-times-GTA / phone / one-second prompt reportedly became **Spawn 6**, which the author says began growing virally. He encourages connecting Claude to the outcome and creative freedom, treating work as a delightful art project with a point of view rather than generic SaaS; neither benchmark methods nor attribution data are supplied. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

The old-AMD-card anecdote supplies an environmental access boundary: after failing to rent one online, a rendering engineer spent a day visiting hardware stores in Europe, bought the crashing hardware, brought it home, connected it to the internet and gave agents access; they reportedly fixed the bug within hours. This is physical reproduction/access provisioning by a human, not evidence that the fleet automatically provisions arbitrary hardware or owns persistent remote desktops. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Source metrics, timeline and evidence limits

| Source assertion | Scope and limitation |
|---|---|
| Ten people; AI tokens **30x payroll**; ships almost as much as Anthropic | Opening founder claim; elsewhere says “the five of us” / five people; no team-composition reconciliation or Anthropic comparison data |
| **77,000** substantial changes / last **30 days**, about **108/hr**, **$3.1 million** token spend last month | Repeated as 77k; no underlying change ledger, invoice or cost-quality denominator |
| **500x** more shipped than **6 months** earlier | No normalized baseline or causal evaluation |
| Among biggest Anthropic customers; top **250** even without free creator **Opus 5.5** | Unverified customer-rank claim; unnamed Anthropic researcher reportedly said Spawn works most like Anthropic |
| **1,055** of **123,548** changes reverted over the last year, about **0.9%** | Source-reported revert ratio, not defect, incident, security or user-harm rate |
| AWS **5,000 vCPUs**, **17 TB RAM**, **150 GPUs**; another **2,700 vCPUs** and **90 GPUs** parked | Reported testing scale; instance types, GPU models, utilization, billing and fleet topology absent |
| Founded **2024**; recorded calls for **two years** | Founder's retrospective account; exact recording pipeline/path not supplied |
| Fable released **June 9**; **214** daily changes two days later; export-control suspension **June 12**; access returned **July 1** | Source's 2026 narrative; no external verification of model release or legal event; referenced chart not available locally |
| First judge verdicts **October 6**; “eight days since,” **more than 11,000** verdicts: **7,296** decided, **2,213** returned, **1,863** held; author intervened **27** times | Export tweet date is **October 29, 2026**; preserve the article's older relative reporting window, do not silently move it |
| About **1,000 changes/day** week before judges; **7,250** on **October 10** | Before/after founder observation, not a controlled judge-effect estimate |

“Substantial” means complicated engine or game-logic work, not a little HTML change or dial adjustment: moving GPU buffers, changing memory layouts, fixing logic bugs, adding API surface, fixing chat moderation and shipping proximity voice chat. The product is described as a massively multiplayer game-creation engine: thousands of users change rules/assets/graphics in real time across varied devices; a changed graphics shader must reach every connected device without dropped frames or desynchronization. These workload descriptions contextualize the throughput claim but do not independently validate it or the claim that no competitor does a fraction as much. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

All metrics and model/company comparisons above remain attributable to the October 29 local article. No source link, missing chart, private system, API, command or benchmark was fetched or run. This source supplies no reproducible architecture/configuration, named deployment tooling, tests, memory backend, runtime version of modified Claude Code, or quantitative support benchmark. Its core claim is that structure compounds with smarter/faster/cheaper tokens and that big companies struggle to copy the necessary risk appetite; future compounding and superior agent reliability remain the author's thesis. ^[raw/articles/xarticle-how-i-built-the-most-ai-pilled-company-in-the-worl-2115623382721126826.md]

## Related

- [[spawn]] — source company/product and multiplayer workload.
- [[jsnnsa]] — founder/author attribution, not independent corroboration.
- [[multi-agent-orchestration]] — shared-state coordination versus explicit handoff patterns.
- [[agent-teams]] — permanent domain owners versus task-scoped collaborators.
- [[manager-worker-pr-loop]] — distinct pre-merge PR/CI control pattern.
