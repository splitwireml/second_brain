---
title: Persistent Agent Runtime and Control
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, architecture, infrastructure, workflow, reliability]
sources: [raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
---

# Persistent Agent Runtime and Control

> The original article is in Chinese. This is a machine translation.

> This article discusses architectural ideas. It is not an introduction to existing features of DeepSeek Harness.

Persistent operation requires separate boundaries for conversation, tool execution, durable state, real environments and recovery. [[deepseek-harness]] describes the following architecture; [[model-agnostic-agent-harness]] remains the broader harness concept, and [[continuous-router-worker-agents]] defines the Router/Worker ownership above it.

## Runtime and interaction contract

| Boundary | Source-described interface, state and constraint |
| --- | --- |
| Foreground versus background | A synchronous `run()` blocks. Replace long command/tool calls with asynchronous `start()`/`stop()`; `start()` returns `"Started"` immediately, completion arrives as a new event message, and `stop()` ends overlong work. New input waits only for the current inference step, not tool completion. No argument schema is supplied. |
| Existing feature versus design | The source specifically says the asynchronous task mechanism is already implemented in DeepSeek Harness but not enabled by default. This narrow statement does not make the whole Super-agent proposal a feature manual or official product. |
| Private execution versus external reply | Worker reasoning/tool chatter stays internal; Router owns every human-facing response. IM asks direct questions/decisions/sign-off with a 100-word reply cap; GitHub/email/documents use structured, dense output, including PR background, change description and verification according to project conventions. |
| Compute versus state | Stateless elastic cloud containers run Agent Loop; database stores sessions/other persistent state. Containers may scale/restart/be replaced without losing task continuity; local sleep/offline no longer stops cloud reasoning. |
| Compute versus environment | Code, files, private credentials, uncommitted changes, intranet dependencies, hardware/toolchains stay in the actual environment. Copying a sandbox or forcing migration loses state or imposes cost. Each endpoint has a lightweight daemon with no session state: execute commands and return results, with context read on demand. |
| Managed service versus BYOM | The article compares Anthropic's Decoupling the brain from the hands: stateless harness, external logs, unified on-demand execution interface, managed sandboxes and customer VPC resources. Its own emphasis is BYOM (Bring Your Own Machine), personal/development computers with local credentials and intermittent connectivity; cloud/on-demand machines are also supported in the design. This is the local article's comparison, not a separately read Anthropic source. |
| Device availability | Cloud agent can switch execution devices; work requiring an offline endpoint starts/completes after reconnect. No daemon install command, connection protocol, environment identifier, filesystem path, database product, retry budget or queue implementation is specified. |
| Main system versus Control Loop | An independent scheduled-message-driven Watchdog Session outside the main system has full tools. It checks API errors/state-recovery failures and substantive Worker progress/goal drift, not only process liveness. It repairs anomalies, rechecks transient failures and accepts natural-language diagnosis or live prompt/trigger-rule adjustments. No schedule interval or health/permission enforcement is supplied. |

Follow [[event-driven-agent-routing-context]] for Trigger delivery and [[super-agent-scheduling-evidence-boundaries]] for the cloud↔endpoint trust, prompt-injection and credential-exposure problems. No absent diagram or endpoint protection mechanism is inferred. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## Source-exact technical detail

The following sections 4–6 are copied mechanically from the local source, retaining its original wording, headings, tables, prompt fragments and evidence limitations. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

# 4. Full-Duplex Multi-Channel Interaction

The two-level architecture in Section 2 keeps interaction continuous across channels at the level of context. But to make day-to-day interaction both continuous and productive, two more problems need solving: how the interaction works and where it happens. The first is to keep time-consuming background operations from blocking the foreground conversation. An asynchronous ReAct loop solves this, so the session can accept new instructions at any time without waiting for a previous command or task to finish (Section 4.1). The second is to tailor the content and level of detail of the agent's responses to each communication channel and how people communicate there (Section 4.2).

## 4.1 Full-Duplex

In a classic ReAct loop, when the model makes a synchronous run() tool call, the loop blocks until the tool finishes and returns its final result. Until then, the session cannot respond to anything new from the user. To remove this blocking, the conversation has to move from a turn-based, half-duplex mode to a full-duplex one, as shown below:

To do this, we replace time-consuming command and tool calls with asynchronous start() and stop() calls, turning the loop into an asynchronous ReAct loop. A call to start() returns "Started" immediately, and the loop does not wait for the tool. When the tool finishes in the background, the system delivers its final result to the session as a new event message. Based on the context, the model can also call stop() to end a background command that runs too long.

With the foreground conversation decoupled from background tasks, the agent can respond to people while time-consuming tasks run in the background. New input is handled as soon as the current inference step ends, rather than after background tools finish.

DeepSeek Harness already implements this asynchronous task mechanism, but it is not yet enabled by default.

## 4.2 Multi-Channel

People communicate differently in group chats, email, and GitHub discussions. The agent needs to adjust both the level of detail and the way it responds to suit each channel. Detailed reasoning and tool-call logs may suit a single-user terminal, but posting them unchanged in a group chat can overwhelm participants with information.

In a Super-agent, the two-level architecture already solves part of this problem. Each task's verbose reasoning process and frequent tool calls stay inside its Worker Session and never go straight to an external channel, while the Router layer handles all external interaction. Beyond that, the system needs to connect to the working environments users rely on every day and use prompts to set interaction norms for each channel:

- IM and other instant messaging channels: Keep communication light and interrupt people as little as possible. Like a human colleague, notify people only when a decision or sign-off is needed, ask only direct questions, and give short conclusions. One simple, effective hard rule we have verified is a cap of 100 words per reply.

- Asynchronous channels such as GitHub, email, and documents: Deliver structured, information-dense output. For example, when creating or updating a Pull Request, write out the full problem background, the change description, and the verification results according to the project's conventions. In personal agent scenarios, draft structured emails and document summaries directly.

# 5. Separating Compute, State and Environments

By default, local agents tie three things to one device: the compute that runs the Agent Loop, the session state that must persist, and the execution environment, such as code repositories and local toolchains. The agent stops whenever the device sleeps or goes offline, and it cannot reach environments on other devices. To keep a Super-agent persistently online and connected to the real working environments its tasks need, we borrow compute-storage separation from computer systems and decouple the three in two steps. First, we separate compute from session state, which frees the agent from the lifecycle of any single machine and keeps it persistently online in the cloud (Section 5.1). Second, we decouple the cloud-hosted Agent Loop from state-heavy execution environments, which can then stay where they are while the agent reaches them across devices (Section 5.2).

## 5.1 Separating Compute from State

The compute that runs the Agent Loop can be stateless, and only the session state has to persist. So the first level of decoupling runs this compute in stateless, elastic cloud containers and keeps sessions and other persistent state in a database. The containers can scale out, restart, or be replaced, while persistent storage preserves the continuity of sessions and tasks. A local device that sleeps or goes offline no longer stops the agent, which stays persistently online in the cloud.

## 5.2 Separating Compute from Execution Environments

Once the Agent Loop and session state are in the cloud, the next question is how the agent reaches the execution environments its tasks need. Much of the context a model works with comes from tool calls against code repositories, local files, dependent services, and other execution environments. Broadly defined, then, context includes the execution environment itself.

There are two common approaches. The first starts a sandbox in the cloud, pulls the code, and tries to rebuild and sync the environment. But real working environments often include uncommitted local changes, private credentials, dependencies on intranet services, and specific hardware or toolchains. Syncing all of that is expensive, and it is easy to miss something. The second asks users to give up their local environments and move their work to the cloud, a migration that is too costly for many users.

Since the hard part to copy and sync is the environment itself, there is no need to move it to the cloud along with the Agent Loop. The second level of decoupling runs the Agent Loop in the cloud and leaves state-heavy execution environments where they are. Each endpoint needs only a lightweight daemon, which keeps no session state and does nothing but execute commands and return results. The execution environment stays outside the cloud, and the agent reads context from it on demand.

Anthropic's ["Decoupling the brain from the hands"](https://www.anthropic.com/research/managed-agents) takes the same approach: the harness stays stateless, session logs are stored outside it, and execution environments are connected on demand through a unified interface. The difference is the target scenario. Anthropic's article describes a managed service and mainly discusses sandboxes created on demand and resources inside customer VPCs. We first need to connect the personal machines people use every day, which hold uncommitted changes and local credentials and may be online only intermittently. Our design therefore supports BYOM (Bring Your Own Machine), which connects a user's own development machine or personal computer to the cloud agent. It also supports cloud-hosted machines and compute environments created on demand.

As a result, an agent is no longer tied to one machine. It can switch between execution devices, running commands and reading context in whichever environment a task needs. It can even work with devices that are only intermittently online: when a user's personal device reconnects, the cloud agent automatically starts and completes the tasks that need to run on that device. The diagram below shows the resulting structure, with compute, persistent state, and execution environments decoupled at two levels:

# 6. Watchdog

Staying persistently online takes more than the compute-storage separation in Section 5: the system must also recover from anomalies automatically during long-running operation. A persistently online distributed system rarely stays reliable for long if it relies only on its internal logic. It needs an independent Control Loop outside the main system.

Agent systems also need more than traditional process liveness probes or monitoring scripts. Many anomalies are not crashes: the process is still running, but the model is stuck in an unproductive loop or has drifted from its goal. A long-running agent system therefore has to monitor task progress as well as infrastructure liveness.

Our external Control Loop is an independent Watchdog Session that runs outside the main system and is driven by scheduled messages. The Watchdog handles infrastructure failures such as API errors and failed state recovery. It also uses the model to judge whether each Worker is making substantive progress or drifting from the overall goal. It fixes anomalies promptly and keeps rechecking transient external failures until they are resolved.

Because the Watchdog is itself an agent session with a full set of tools, maintainers can ask it in natural language why something failed. They can also have it correct the main system's behavior while the system runs, for example by adding or removing prompts or adjusting trigger rules.

^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
