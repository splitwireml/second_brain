---
title: Event-Driven Agent Routing and Context
created: 2026-12-05
updated: 2026-12-23
type: concept
tags: [agent, orchestration, workflow, context-engineering, memory]
sources: [raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md, raw/articles/skyfall-readme-2026-12-23.md]
---

# Event-Driven Agent Routing and Context

> The original article is in Chinese. This is a machine translation.

> This article discusses architectural ideas. It is not an introduction to existing features of DeepSeek Harness.

Event-driven agent routing separates admission, task ownership and context loading. This is [[deepseek-harness]]'s architectural proposal, linked to [[continuous-router-worker-agents]] and the mature [[agent-memory-architecture]] rather than an installed event bus, memory product or released integration.

## Arrival-to-action contract

| Stage | Exact handoff and constraint |
| --- | --- |
| Trigger arrival | Semi-structured group chat messages, emails, calendar reminders, code review comments and CI results replace a human prompt as the only activation source. Most events require no action. |
| Admission Fast Path | Deterministic code checks event source, group and user/bot allowlists: respond only to explicit requests, treat as candidate events, or ignore. Noise is dropped before model inference. |
| Semantic Slow Path | Candidate events go to LLM/prompt policies; people may enable, disable or extend policy in natural language. No implementation/API/schema is supplied. |
| Cold-start routing | Unsubscribed Thread's first event reaches the global Router, which creates a Worker and subscription. Router sees every event for global continuity but only evaluates/dispatches new unowned events. |
| Follow-up pass-through | Code sends subscribed events directly to every subscriber without another Router forwarding tool call. A Worker may unsubscribe or return an out-of-scope event to Router. Thread ↔ Worker is many-to-many, not one-to-one. |
| Shared work awareness | Same GitHub PR, IM topic or email-chain events fan out to all subscribed Workers. They can observe and try to resolve conflicts without peer messages; key conclusions still flow to Router for human replies and global memory. |
| Inline & Spill | Start with object ID plus summary; progressively inline related IDs and local content (first 50 characters, surrounding/replied-to IM messages, neighboring review comments). Cap long content, spill excess externally and leave a readable pointer. This is a source architecture, not permission to truncate immutable wiki raw. |
| Chain of Recall | Unique Trigger/Thread/Worker Session IDs form a reference graph. Every tool-recalled object returns next-hop summaries/IDs with the same Inline & Spill rule. Example: current message's Thread → Worker Session → another code-review Thread. This recalls recent history, not a solved months-long memory store. |
| Speculative execution | Spend background compute before demand is certain; deliver useful results and discard others. Calendar/to-do signals can initiate conflict checks, context gathering and reply drafts for human review/send. The internal silently reproduce and fix policy delivers only after confirming the issue and a simple fix; otherwise it stays quiet. |

The complete source stages follow mechanically. No numerical spill cap (other than the illustrative first 50 characters), event JSON shape, tool signature for recalling objects, scheduler or subscription storage is specified. See [[super-agent-scheduling-evidence-boundaries]] for unresolved scale and permission/security boundaries. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## Source-exact technical detail

The following sections 3–3.4 are copied mechanically from the local source, retaining its original wording, headings, tables, prompt fragments and evidence limitations. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

# 3. Event-Driven Triggers

To make a Super-agent proactive, we first need to change what drives the system. The agent's main input is no longer prompts that a human types into a session one at a time, but semi-structured events from the environment. In a Super-agent, these environmental events, such as group chat messages, emails, calendar reminders, code review comments, and CI results, are called Triggers. Because the agent listens for and responds to Triggers, it no longer has to wait for a human command before each run, as a single-session agent must.

The subsections below follow an environmental event from arrival to processing, in four steps that build on each other. First, two-stage policies that combine code and models filter out the large volume of noise (Section 3.1). Next, the subscription and pass-through mechanism routes events to Workers (Section 3.2). Inline & Spill and Chain of Recall then inject dense context into the model and recall more of it on demand (Section 3.3). Finally, speculative execution lets the agent act ahead in the background based on environmental signals (Section 3.4).

## 3.1 Event Filtering

Once connected to real group chats and code platforms, the system sees a noisy event stream with a low trigger rate: the vast majority of everyday messages need no action from the agent. Having a large model judge every event from scratch would add too much latency and use too much compute. Borrowing the Fast Path / Slow Path idea from computer systems, we treat large-model reasoning as a flexible but expensive Slow Path. Frequent, well-defined, stable judgments can instead become deterministic code, which serves as a low-latency, low-cost Fast Path.

So the system filters every incoming event first. Deterministic policies remove noise before any large model is called, and only candidate events that need semantic understanding go to the model. We use two-stage filtering that combines programmatic policies with a large model:

- Programmatic policies (Fast Path): Code runs fast admission checks on deterministic conditions such as the event source, the group, and user or bot allowlists. For example, each source can be set to "respond only to explicit requests", "treat as candidate events", or "ignore". These checks drop most irrelevant messages before any model is called.

- Semantic policies (Slow Path): Candidate events that pass the programmatic checks go to the LLM, which decides whether to act based on the context and on policies written as prompts. The semantic stage also serves as a natural-language extension point, so humans can turn policies on or off, or add new ones, through prompts at any time, as shown below:

## 3.2 Event Routing

The global Router layer from Section 2 keeps interaction continuous across channels. But if every follow-up event for an assigned task still had to pass through the Router layer, this single global node would carry a heavy load and slow down responses. So the Fast / Slow Path split also applies to routing filtered events. The Router layer handles only cold starts of new tasks and cross-task coordination, while code sends follow-up events directly to the Worker Session that owns them.

In a real workflow, consecutive events on the same GitHub Pull Request, IM topic, or email chain form an event stream, which we call a Thread:

When the Router layer creates a Worker Session for the first event in a Thread, that Worker subscribes to the Thread directly. From then on, event routing follows one of the two paths shown below:

- Subscribed (Fast Path): Code passes follow-up events in the Thread straight through to the subscribed Worker, so the Router layer does not need another tool call to forward them. If a new event falls outside the current task, the Worker can unsubscribe or hand the event back to the Router layer to be dispatched again.

- Unsubscribed (Slow Path): The Router layer can still see every event, which lets it track global state, but it only evaluates and dispatches new events that have no subscriber yet.

Subscriptions between Threads and Workers are many-to-many. A Worker can subscribe to several related Threads, and a Thread can have several subscribed Workers. When Workers overlap in the same working environment or discussion, each new event in the shared Thread passes straight through to all of its subscribers at once. The Workers then have a chance to learn what the others are doing and resolve conflicts themselves, without point-to-point communication. On the output side, Workers still report key conclusions to the Router layer, which handles all replies to the user and keeps global memory in sync.

## 3.3 Context Organization

After an event has been filtered and routed to its target session, the next question is how much information to put into the model's context window. The input is no longer a limited number of human prompts but semi-structured events that the environment produces continuously, so the design of tool calls and event injection matters more. Inject too much, and the window fills up, diluting the model's attention. Inject too little, and the model has to call tools again and again to read context, which adds execution steps. Wasting the context window is wasting the model's intelligence.

We can therefore treat the limited context window as a cache. In terms borrowed from compiler optimization and computer systems, context injection comes down to two basic operations. Inline puts information likely to be needed soon directly into the current context window, saving extra tool-call round trips. Spill keeps full information outside the window when it exceeds the budget or is rarely used, and leaves only a reference or summary in the window, through which the model can read the full information on demand.

Combined with locality, a classic idea in computer systems design, Inline & Spill can improve event injection and tool calls step by step:

1. Start with minimal information: At first, give the model only the current object's ID and a summary of its content.

2. Progressively Inline related information via locality: Inline what the model is likely to need soon. Start with the IDs of closely related objects, then add content that is adjacent in space or time. Examples are the first 50 characters of the content, the IM messages around a message and the one it replies to, and neighboring comments in the same code review discussion.

3. Spill content over the limit: Set a small length cap for long content that cannot be inlined in full, and Spill the excess outside the window. A simple way to do this is to truncate the content and leave a pointer to where it continues, so the model can call a tool to read the rest when it needs to.

The Router layer has a context problem of its own. Many follow-up events pass straight through to Workers, and past tasks build up over long-running operation, so the Router layer cannot keep every task's full history in its context window. Yet when a user brings up an old task in another channel, the Router layer still has to recover that task's context. Applying Inline & Spill consistently to every kind of object in the system gives an on-demand, multi-hop retrieval mechanism: Chain of Recall. It reduces how much earlier information the Router layer loses over long runs, as shown below:

The system gives objects such as Triggers, Threads, and Worker Sessions unique IDs, and inlines the IDs of closely related objects when it injects one. These IDs link the objects into a reference graph. Each object recalled through a tool call also follows Inline & Spill, so the returned result inlines the summaries and IDs of the next-hop objects. Starting from the current event, the model can then follow these references and recall context hop by hop, as far as it needs.

For example, the model can start from the current message's Thread, follow an inlined ID to a related Worker Session, and then find another code review Thread linked to that Worker.

## 3.4 Acting Ahead

We also borrow speculative execution from computer systems. Based on environmental signals, the agent starts work in the background before it knows whether the result will be used. It uses extra background compute so that people wait less and need to step in less often. Results that turn out to be useful are delivered, and the rest are discarded.

In personal agent scenarios, when a meeting invitation email or a to-do message arrives, the agent can check for calendar conflicts, gather background information, and draft a reply in the background. The user then only needs to look over the draft and send it. The same approach works for R&D collaboration. In our internal DeepSeek Harness user group, for example, we configured a "silently reproduce and fix" policy. When someone reports an issue or discusses a proposed change, the agent first tries to reproduce the issue and find a fix in the background. It delivers a result only after it has confirmed the issue and found a simple fix. Otherwise, it stays quiet the whole time.

^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## Concrete desktop counterpart — December 2026

[[local-first-computer-use-cascade]] documents [[skyfall]]'s narrower implemented fast/slow path: deterministic desktop commands before a local semantic router; AX notifications invalidate observation caches; speech-start observation and pause-text planning get a head start, but proposed results are shown only if final text matches. Irreversible requests wait for final text. This is provisional computation, not permission to execute an anticipated command. It is not DeepSeek Harness implementation or shared worker orchestration. ^[raw/articles/skyfall-readme-2026-12-23.md]
