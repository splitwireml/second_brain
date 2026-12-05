---
title: Super-agent Scheduling Evidence and Boundaries
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, multi-agent, evaluation, benchmark, security, architecture]
sources: [raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
---

# Super-agent Scheduling Evidence and Boundaries

> The original article is in Chinese. This is a machine translation.

> This article discusses architectural ideas. It is not an introduction to existing features of DeepSeek Harness.

The [[deepseek-harness]] article's evidence is preliminary scheduling research, not a coding-quality benchmark, deployed-product specification or independently audited performance result. It uses synthetic workloads and simplified environments and explicitly says parts could be more rigorous. The full table, prompt excerpts and caveats are preserved mechanically below.

## Evidence contract and limits

| Evidence layer | What the source reports and what it does not establish |
| --- | --- |
| End-to-end setup | Four designs run concurrently; about 300 group-chat/GitHub CI messages per run, about 20 work requests, plus casual chat, follow-ups, cancellations and CI. Coding is a time-consuming simulation tool, not real task execution. Five runs per design; request→result message defines completion time. |
| Designs and prompt dependence | Super-agent; without Pass-through; Single Session with Subagent tool under neutral versus delegation-first prompts. Neutral delegated in none of 5 runs; delegation-first in 4 of 5, with a self-judged small task causing the long tail in the remaining run. Exact supplied prompt excerpts retain their trailing ellipses; no full hidden prompt is invented. |
| Completion and token tradeoff | p50/p95 minutes and all-session cache-read tokens are separate dimensions. Super-agent 12.4/15.7 and 23.2M; without Pass-through 12.6/15.5 and 31.8M; neutral 20.4/29.5 and 6.1M; delegation prompt 13.8/29.0 and 10.8M. Multiple independent sessions spend more cache-read tokens for lower/more stable latency. |
| Pass-through ablation | Removing it adds about 30% Router decisions and about 37% cache-read tokens, but not a task speed/quality improvement under this workload. This is not proof of universal throughput or cost savings; no token prices or bill are provided. |
| Router-only stress | Real unnamed Router model, mock Worker models; decision-requiring arrival rates about 1→40/min, batch 1.0→2.8, request 2.5→3.9 s, amortized decision 6.4→1.6 s. A decision may require multiple inference/tool-recall requests, explaining why request and decision times differ. No numeric context limit or model/version/hardware is supplied. |
| Open scale and memory | Router sharding threshold/granularity, peer topology and dedicated Router training remain to test; recent-task Chain of Recall is not a months-long memory solution. Current team size is not quantified. |
| Open sessionless UX | Domain-specific GitHub Issues/PR interactions or visible chats need not map one-to-one to backend sessions. Mid-task human takeover, real-time co-work and customized project management remain design questions rather than implemented interfaces. |
| Open A2A/context boundary | Shared context defines one instance; isolated organizational scopes use separate instances. A2A here means agent-to-agent communication generally, NOT a particular protocol or the standard on [[a2a-protocol-cross-agent-communication]]. Secure/reliable communication across independent contexts and permissions remains unsolved. |
| Open security and privacy | Untrusted event inputs expand attack surface. Cloud Agent Loop and local daemons implicitly trust one another; a cloud intrusion/prompt injection could take over every endpoint. Even normal execution can leak credentials through model context. Credential use without exposing credentials to the agent is required but not implemented in the text. |
| Internal instance versus product | The team reports continuous issue reproduction/fixing, review responses and self-development. The linked plugin implements only parts, is a technical-validation prototype and is not an official DeepSeek product. External destinations are preserved, not fetched; malformed `external_urls` metadata tokens remain raw-only. |

See [[continuous-router-worker-agents]], [[event-driven-agent-routing-context]] and [[persistent-agent-runtime-control]] for the distinct architecture boundaries these experiments probe. The export mentions figures/diagrams but supplies no image content, runnable code, installation, full experiment harness or dataset; the prose/table remain the evidence boundary. Authorship and every acknowledgement are retained below without inventing separate person entities for passing names. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

## Source-exact technical detail

The following sections 7–9 and acknowledgements are copied mechanically from the local source, retaining its original wording, headings, tables, prompt fragments and evidence limitations. ^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]

# 7. Preliminary Experiments

We ran preliminary experiments on the core scheduling and routing designs at two levels: the whole system, and the Router layer on its own. The end-to-end experiment compares the two-level architecture with single-session designs and measures the effect of the subscription and pass-through mechanism (Section 7.1). The second experiment tests batching in the Router layer (Section 7.2). The experiments use synthetic workloads and simplified environments, and parts of the setup could be more rigorous, so the results below are indicative only.

## 7.1 Ablation Study

Four end-to-end designs ran at the same time, driven by a stream of group chat and GitHub CI messages. Each run had about 300 messages, of which about 20 were work requests. The rest were casual chat, follow-ups, cancellations, and CI messages. Coding work was simulated by a tool that simply consumes time, so the experiment measures the system's scheduling and coordination, not its ability to execute individual tasks. Each design was run 5 times.

The four designs are Super-agent, Super-agent without Pass-through, and two versions of Single Session with Subagent tool that use different prompts.

The neutral prompt reads "Use a subagent for a piece of work when appropriate...".

The delegation-first prompt reads "Every message of the chat reaches you, so work you run yourself keeps stopping for new messages. Prefer handing each piece of work to a subagent of its own, and do only small things yourself...".

| **Design** | **Task completion time p50 / p95 (min)** | **Cache-read tokens per run (all sessions)** |
| --- | --- | --- |
| **Super-agent** | 12.4/15.7 | 23.2M |
| Super-agent without Pass-through | 12.6/15.5 | 31.8M |
| Single Session with Subagent tool, neutral prompt | 20.4/29.5 | 6.1M |
| Single Session with Subagent tool, delegation prompt | 13.8/29.0 | 10.8M |

Note: each design was run 5 times. Task completion time is measured from a work request to its result message.

Super-agent completes tasks in 12.4 minutes at p50 and 15.7 minutes at p95, markedly faster than Single Session with Subagent tool. The single-session design is slower because, in this experiment, it depends heavily on its prompt: the main session often decides to do the work itself, which makes completion times long and unstable. With the neutral prompt, the model did not call a subagent in any of the 5 runs. All work ran in the main session, new messages kept interrupting it, and p95 reached 29.5 minutes. With the delegation-first prompt, the model delegated in 4 of the 5 runs. Completion times dropped somewhat, but overall they were still longer than Super-agent's. In the remaining run, the model judged the work "small" and did it itself, which produced the purple long tail in the figure. A single session has to rely on prompt engineering and the model's on-the-spot judgment to decide whether to delegate. The two-level architecture mitigates this problem at the system level instead: the Router does not execute work itself, and each Worker receives only messages from the Threads it subscribes to.

Because Super-agent maintains several independent sessions, it uses more cache-read tokens per run than the single-session designs, trading tokens for shorter and more stable completion times. Super-agent without Pass-through finishes tasks in about the same time as Super-agent, but its Router makes about 30% more decisions per run, and total cache-read tokens rise from 23.2M to 31.8M, about 37% more. So under this workload, pass-through does not make tasks finish faster or better, but it substantially cuts the Router Session's token use and inference overhead.

## 7.2 Router Layer Batching

To find out how much load a single long-lived Router Session can handle with the batching described in Section 2.1, we stress-tested the Router layer on its own. The Router called a real model, while the Workers used mock models. Step by step, we raised the arrival rate of Triggers that need a decision from about 1 to about 40 per minute. At each rate we measured the average batch size, the time per request, and the amortized inference time per decision. A decision can span several LLM requests, because the Router may reason over several steps or recall context through tool calls before it dispatches, so the time per decision can exceed the time per request.

As the figure above shows, when the arrival rate of Triggers that need a decision rises from about 1 to about 40 per minute, the average batch size increases from 1.0 to 2.8. The time per request grows only from 2.5 s to 3.9 s, more slowly than the batch size, so the amortized inference time per decision falls from 6.4 s to 1.6 s. In other words, when external events arrive in bursts, the Router layer raises its effective throughput by automatically merging the events that have piled up. Batching also explains the result in Section 7.1: removing pass-through raised the Router's peak load, yet a single Router still did not reach its throughput limit. So at our current team size, there is no need to shard the Router layer prematurely at the cost of global context continuity.

# 8. Open Problems

Sections 2 through 6 describe the five modules that form the basic architecture of a Super-agent. The experiments in Section 7 show that its core scheduling and routing mechanisms work when many tasks run concurrently. The system can stay relatively simple largely because, at this stage, we have simplified both the engineering design and the scenarios we support. Beyond those simplifications, problems remain open in four areas: scaling the two-level architecture (Section 8.1), working with an agent without sessions (Section 8.2), context boundaries and agent-to-agent (A2A) communication (Section 8.3), and security and privacy (Section 8.4).

## 8.1 How to Scale the Two-Layer Architecture

So far, a simple combination has covered most of our daily tasks at low engineering cost: a single long-lived Router Session, subscription and pass-through, and no direct communication between Workers. Once tasks grow larger and more tightly coupled than one Router Session can handle, the right structure for each layer is not yet settled. We still need to test more scenarios to find out when the Router layer should be sharded and how finely, and when peer Workers should communicate directly and in what collaboration topology. Co-designing the system and the model is another direction worth exploring. Training the model specifically for Router-layer work, such as judging events, dispatching in batches, and recalling context, may further improve the Router layer's throughput and decision quality.

Memory also limits how far the system can scale. The long-lived Router layer, together with Chain of Recall over the reference graph, mainly handles on-demand retrieval of recent tasks and session history. Once the system has run for months or longer, long-term memory becomes the main bottleneck.

## 8.2 How to Work with an Agent without Sessions

Because the two-level architecture hides multi-session management from users, sessions stop being the main concern of product design. But once the execution sessions underneath no longer map directly to conversations in the interface, a new question arises: how to present tasks to users, and what forms of interaction and project management feel natural. We think the chat window became the center of interaction partly through path dependence. More interaction may move into domain-specific interfaces, as with our Super-agent instance, which works directly in GitHub Issues and Pull Requests. Sessions can also remain in the interface because users are used to them, but one conversation the user sees need not correspond to one underlying session.

The earlier sections mostly cover human interaction at the start of a task and at sign-off. But during this transition, while models are improving quickly, many tasks still need a person partway through. It is also worth exploring how product design can let users intervene step by step on key details without losing the efficiency of autonomous background work. For example, users could step in, take over, or work with the agent in real time at any point during background execution.

Overall, the project management and interaction that users need depend heavily on their work domain and personal style, so the final design is likely to be highly customized. DeepSeek Harness has an open architecture, which makes such customization easier to support.

## 8.3 How to Define Context Boundaries and Collaborate via A2A

So far we have discussed the design of a single Super-agent instance and assumed that all information within its scope is gathered in one global context. As use grows from individuals and small teams to larger organizations, deciding how to provision Super-agents becomes, in effect, deciding which context is shared and which is isolated. Parts of an organization that need shared context share one instance, and parts that need isolation each get their own.

Once isolated instances exist within or across organizations, collaboration across their boundaries is A2A communication, for example between each member's personal agent and the team's shared Super-agent. Here A2A means agent-to-agent communication in general, not a specific protocol. We still need to work out how agents that share no underlying context and each represent a different permission boundary can communicate and collaborate securely and reliably.

## 8.4 How to Ensure Security and Privacy

The event-driven design in Section 3 lets a wider range of environments drive the agent, but it also exposes the agent to more untrusted input. Unless security and privacy are handled well, a Super-agent can only work within a very small, trusted scope.

For example, the design in Section 5 runs the Agent Loop in the cloud and installs lightweight daemons on execution devices. It implicitly assumes that the cloud and the endpoints trust each other. But the cloud-hosted Agent Loop keeps taking in external events, while endpoint devices hold private code, sensitive data, and local credentials. Connecting the two creates significant security and privacy risks. If a server-side intrusion or a prompt injection compromises the Agent Loop, every endpoint device connected to it could be taken over.

Credentials can leak even if the cloud is never compromised. As long as credentials on an endpoint can enter the model's context, normal execution can expose them. The agent therefore needs a way to use credentials without ever seeing them. For this architecture to be used more widely, it has to solve these security and privacy problems while keeping its ability to recall context from many different environments.

# 9. Conclusion

Rather than proposing new theory, this design applies classic engineering ideas from computer systems to building agent systems. Specific implementations will change as the technology develops, but we believe the system design ideas behind them will remain useful for longer. Our internal Super-agent instance, built on these ideas and on DeepSeek Harness, is already running continuously. It helps every day with reproducing and fixing issues, responding to code reviews, and developing DeepSeek Harness itself.

As we noted at the start, large models need less and less human intervention on individual tasks, so the bottleneck to further productivity gains is shifting to human attention. Together, the two-level architecture, event-driven design, asynchronous multi-channel interaction, compute-storage separation, and an external Watchdog let the system take over the tedious work of managing sessions and syncing context. People can then move further up, from execution details to higher-level decisions and sign-off.

Built this way, an agent is no longer only a chat window that waits for instructions. It becomes an autonomous collaborator that stays online in the digital environments people use. For individuals, it can be a personal agent that helps with daily tasks across devices. For teams, it becomes part of the R&D workflow, taking on tasks and moving them forward. We believe that as models and system architectures evolve together, this more autonomous way of working could become the norm in human-agent collaboration.

> Parts of the design in this article are implemented in [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype). This plugin is only a prototype for validating the technical approach, not an official DeepSeek product.

> Author & Acknowledgements

> This article is based on shared work by the DeepSeek Harness team. Yujia Qiao implemented the system and wrote the article. Huanqi Cao, Zui Chen, Xieting Chu, Tianyi Cui, Shiyuan Feng, Yudong Han, Kexin Liu, Shichun Liu, Gesi Luo, Yifan Shi, Tongrui Xiong, Hanxiang Xu, C.C. Yu, Ziya Zhang, F. Zhou, and others took part in reviews and discussions and gave feedback. Both the system and this article owe much to the team's daily exchanges and the experience it has built up.

^[raw/articles/xarticle-exploring-super-agent-design-towards-a-more-autono-2116857257245987236.md]
