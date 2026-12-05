---
title: Continuous Router-Worker Agents
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, ai-agent, multi-agent, orchestration, architecture]
sources: [raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
---

# Continuous Router-Worker Agents

> The original article is in Chinese. This is a machine translation.

> This article discusses architectural ideas. It is not an introduction to existing features of DeepSeek Harness.

A continuous agent separates the user's single collaborative identity from the backend sessions that supply concurrency. In the November 1, 2026 local article, [[deepseek-harness]] treats human attention, rather than only model capability, as the multi-task bottleneck. This technical supplement extends [[multi-agent-orchestration]] without replacing its other manager/worker patterns.

## Architecture and ownership contract

| Boundary | Source-described responsibility and constraint |
| --- | --- |
| Human versus sessions | A person can typically follow only 3 to 5 active sessions; a continuous entity hides session bookkeeping across IM and GitHub, including Plan A → Plan B changes. CLIs, MCP and connectors alone do not fix synchronous blocking, context mixing or device-offline failure. |
| Goals versus mechanisms | Continuous, Productive, Proactive, Persistent map to two-level routing, environmental Triggers, full-duplex channels, compute/state/environment separation and an external Watchdog. One ReAct loop cannot supply all four alone. |
| Router versus task executor | Router owns all human communication, cross-task decisions, global sequence/coordination/memory and high-level dispatch, not decomposition or execution; it can lack Bash. A lighter unnamed model may suffice. This is not the tightly coupled planning role of a conventional Agent Team lead. |
| Router internal structure | Logical layer, not mandatory single session/LLM. The reported implementation uses one long-lived LLM session; arrivals during inference queue and join the next turn. Long-input/short-output batches share parallel Prefill, limited by context and decision accuracy. |
| Worker versus Router | Isolated context and full execution tools, one task per Worker, usually the most capable unnamed model. Workers report status/conclusions to Router and never post reasoning/tools or direct human replies. A Worker can internally be subagents or an Agent Team. |
| Worker versus Worker | Usually no direct messaging; shared-PR Thread subscriptions expose common events and offer conflict awareness, not a proven locking/conflict-resolution protocol. Router relays the remaining cross-task coordination. |
| Scale versus continuity | Multi-stage filtering/horizontal Router sharding increases concurrency at the expense of shared context/memory; the source defers it at its current team size and does not supply a numeric team size or model/version selection. |

Follow [[event-driven-agent-routing-context]] for event delivery and recall; [[persistent-agent-runtime-control]] for asynchronous operations, cloud/BYOM and recovery; [[super-agent-scheduling-evidence-boundaries]] for the indicative experiments and unresolved memory/security limits. The export refers to architecture diagrams but contains no diagram bytes or textual diagrams; none are reconstructed here. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## Source-exact technical detail

The following sections 1–2.2 are copied mechanically from the local source, retaining its original wording, headings, tables, prompt fragments and evidence limitations. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## 1. Super-agent

Over the past year, coding agents and other single-task agents have shown that models can use tools to solve complex problems while needing less and less continuous monitoring and step-by-step intervention from humans. Models have also become better at coordinating multiple agents, which makes it practical to organize and schedule work across sessions. As people take less part in low-level execution, their role is gradually moving up to higher-level decisions and sign-off.

Better models have also enabled new applications. Recently, many personal agents have appeared. They connect directly to everyday messaging, calendar, email, and work platforms, monitor the feeds, and help with tasks. Personal agents are only one application of this always-online, event-driven way of working. This way of working is not specific to personal use and is also valuable in commercial work such as software development.

However, today's mainstream agent designs struggle to support this way of working across many tasks or a whole team. Agents still use a single session as the basic unit of work, and sessions are isolated from one another. A user running several tasks in parallel has to switch between sessions by hand and remember what each one contains. In our experience, a person can usually follow only 3 to 5 active sessions at once. With these designs, a single task is limited by model capability, but multi-tasking is limited by human attention.

Adding CLIs, MCP, or external connectors to an existing local single-session agent lets it receive external messages, but its basic limitations remain. It still runs in one synchronous session that blocks on long operations, contexts from different tasks get mixed together, and everything stops whenever the local device goes offline. Keeping such a setup running takes a lot of manual effort.

Getting past these limits means decoupling the agent from any single, manually driven session. Instead, the agent should be one continuous entity that keeps its context across sessions and works on several complex tasks at once, without the tasks interfering with each other. We call this kind of agent and its system architecture a Super-agent.

For example, our internal Super-agent instance, which runs on DeepSeek Harness, can continue the same development task across IM and GitHub. It also monitors feedback in public group chats and, even when no one @-mentions it, finds root causes on its own and opens Pull Requests to fix them:

We believe a Super-agent has four basic characteristics:

- Continuous: Users can interact with it directly where they already work, such as IM chats and GitHub comments, and it always feels like one agent. They never have to wonder whether session X has information Y in its context. For example, if a user asks for Plan A in IM and later switches to Plan B in a GitHub Pull Request comment, the agent understands the change and adjusts what it is doing.

- Productive: It responds quickly and completes several complex tasks in parallel, each to a high standard. It can take the next instruction before the previous command or task has finished.

- Proactive: It does not wait for step-by-step instructions. It monitors events in its environment, acts on anything worth handling, and stays quiet otherwise.

- Persistent: It is always online, connects directly to the user's real working environments, and recovers automatically from anomalies during long-running operation.

No single ReAct loop can provide all four characteristics at once, so they have to come from the system architecture around it. Similar design constraints tend to produce similar architectures. When the goal is an always-online system that responds to environmental events concurrently, we expect personal agents and agents for commercial work such as software development to end up with similar designs. Building such a system also raises many problems much like those long studied in computer systems, so many classic design ideas from that field apply here too.

Implementations will vary, but we think five modules form the basic framework that supports these characteristics. The two-level architecture (Section 2) provides both continuous interaction and productive concurrency. The event-driven design (Section 3) makes the agent proactive. Full-duplex multi-channel interaction (Section 4) keeps each exchange with users both continuous and productive. Separating compute, state, and environments (Section 5), together with a Watchdog (Section 6), keeps the agent persistently online across devices and lets it recover from anomalies on its own.

The diagram below gives an overview of the Super-agent architecture. The modules labeled [2] through [6] are covered in Sections 2 through 6:

# 2. Two-Level Architecture

Supporting both continuous interaction across channels and productive concurrency across tasks forces a fundamental trade-off between continuity and throughput in how the system organizes its sessions.

Routing every event to one session gives the most continuous context, because that session sees everything. But a ReAct loop runs one step at a time, which caps how fast a single session can work: tasks take a long time and throughput stays low. The intermediate details of different tasks also end up interleaved in one context, which degrades the results.

Giving every event its own new session reverses the trade-off. It maximizes concurrent throughput, but when tasks are not fully independent, the lack of a shared global context leaves their results disconnected. Several sessions replying to the user separately also make the interaction confusing.

To get both continuity and throughput, we can split the work between two layers. A long-lived Router layer (Section 2.1) maintains global continuity by handling all human interaction and global coordination, while a context-isolated Worker layer (Section 2.2) runs tasks with high concurrency, as shown below:

With the two-level architecture, the system takes over context management and concurrent execution, so users seldom have to think about sessions and always work with the same Super-agent. Making users manage sessions by hand, then, is largely a design habit carried over from low-level LLM APIs. Sessions should be an implementation detail of the system, not a mental burden on its users.

In existing designs, a session does two jobs: it manages the model's context, and it is the user's unit of project management. Once the product is decoupled from the underlying sessions, project management no longer has to follow session boundaries. What interaction and task management to offer users becomes a separate product question, which we return to later.

The two levels are a logical division of responsibilities. Neither layer has to be implemented as a single session, and each can have its own internal structure. The next two subsections describe the two layers in turn.

## 2.1 Router Layer

The Router layer is a long-lived global routing layer that receives human interaction from every entry point. All cross-task information and decisions come together there, so it serves as the system's global sequence point, coordination point, and memory. To keep this single global node from becoming a performance bottleneck, the Router layer is designed not to execute tasks itself. It only interacts with humans and dispatches tasks, and it can run without a Bash tool at all.

With one central node dispatching tasks to several execution nodes, this structure looks like a typical Agent Team, but the two focus on different things. An Agent Team usually breaks one complex task into steps and coordinates the roles that work on them. Because those steps tend to be tightly coupled, the Team Lead often has to understand the task in depth, plan subtasks, and coordinate members frequently, which adds up to a heavy reasoning load. In a Super-agent, the Router layer only dispatches tasks and tracks how they relate to each other at a high level. It does not break down individual tasks. Conversely, an Agent Team can also work as a two-level architecture. For that, its prompts must keep the main session from executing tasks itself and limit it to external interaction and to dispatching separate tasks to members, who work on them independently. In our experience, the Router layer's work is often simpler than expected, and a lighter model can usually provide both speed and quality.

Internally, the Router layer does not have to be a single session either, and some of its logic may not need an LLM at all. We chose the most direct design, a single long-lived LLM session, and found that it is less likely to become a throughput bottleneck than it might seem. The reason is that environmental events (the Triggers of Section 3) that arrive during one inference turn queue up and are processed together in the next turn. The result is batching, and processing the events together adds little overhead:

- When external events arrive at a steady rate, Triggers reach the Router Session one at a time, and each response comes back quickly.

- When events arrive in bursts and start to queue at the Router Session, the Triggers that built up during the previous turn are merged automatically and injected together into the next LLM call. Because the Router Session only does lightweight interaction and dispatch, each step usually has a long input and a short output. Triggers merged into one LLM API call are computed in parallel during Prefill, so the time per request grows much more slowly than the batch size. Up to a point, then, the larger the backlog, the lower the amortized inference time per decision. The limit depends on the context length and on how many Triggers the model can handle accurately in one turn.

Section 7.2 quantifies the effect of batching with an experiment. Combined with subscription and pass-through (Section 3.2) and Chain of Recall (Section 3.3), a single long-lived Router Session keeps the context continuous and is already enough for a team of our current size.

If the system grows to the point where one session really cannot keep up, the Router layer can use a multi-stage filtering structure internally, or be split into several sessions by horizontal sharding. Its internal design then comes down to the same trade-off between continuity and throughput. The finer the sharding, the more concurrent throughput the Router layer gets, but the less memory and context the shards share. This trade-off will remain until the global memory problem is solved.

## 2.2 Worker Layer

The Worker layer consists of the sessions that execute tasks. Each Worker has an isolated context and a full set of execution tools, and is dedicated to a single task. Worker Sessions directly determine the result of each task and the quality of its code, so they usually need the most capable models.

Workers never interact with humans directly. Their reasoning process and tool calls stay out of external channels. Instead, each Worker reports its status to the Router layer, which handles all replies to the user. This way, the system keeps both its concurrency and the quality of its output, without the confusion of several sessions replying separately.

When tasks run concurrently, each Worker works on its own task, and peer Workers usually do not need to communicate directly. Conflicts between Workers tend to arise in a shared working environment, such as the same Pull Request. As long as the Workers involved all subscribe to that environment's Thread, they receive the same event notifications (Section 3.2) and have a chance to spot and resolve the conflict on their own. The Router layer relays the few cases that need coordination across tasks.

Like the Router layer, a Worker does not have to be a single session internally. For a complex task, a Worker can create subagents or be an Agent Team itself, and this is transparent to the Router layer above it. The same structure fits code collaboration, where independent tasks such as reproducing issues, reviewing Pull Requests, and developing features can proceed at once without blocking each other. It also fits personal agent scenarios, even though a personal agent usually offers only a single chat page. When a user discusses several topics at once in that chat, the page keeps the conversation continuous. Meanwhile, the backend can dispatch a separate Worker for each topic to work on tasks and draft replies in parallel.

^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
