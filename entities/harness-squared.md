---
title: Harness²
created: 2026-12-05
updated: 2026-12-05
type: entity
tags: [product, open-source, agent, optimization, workflow]
sources: [raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]
---

# Harness²

## Source-described product

In his October 18, 2026 post, [[akshay-pachaar]] says Google open-sourced **Harness²**, a system for turning an existing harness into a self-improving system without changing model weights. Here the editable harness means the **system prompt, tools, memory, skills, and subagents**, contrasted with a person designing a fixed setup once and reusing it for every task. This is an attributed announcement, not independent confirmation of release, implementation, or capability.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

## Task and cross-task workflow

The post describes proposing harness edits for each new task, running a few candidate versions, comparing how those runs behaved, and composing a better harness from their differences. It claims this needs **no correct answer or grader for the task**. After each task, the chosen harness and lessons that held up across the runs are saved; the next refinement starts from those notes rather than from scratch. See [[continual-learning-for-agents]] for the reusable within-task/cross-task pattern and [[model-agnostic-agent-harness]] for the surrounding harness components.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

## Reported evaluation and search modes

Akshay says Google tested **Gemini 3.5 Flash** and **GLM-5** on **legal, office, and professional work benchmarks**: **one round of edits** reportedly beat the original harnesses, and additional rounds pushed scores higher. Extra rounds can go **wide** (several candidate harnesses at once) or **deep** (one harness refined step by step), using **OpenCode or Codex** to carry out the work. No benchmark names, numeric scores, metric definitions, sample sizes, budgets, run logs, statistical comparisons, or reproducible benchmark artifacts are supplied in the local post; these are qualitative source claims, not verified performance results.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

## Related production-repair claim and evidence boundary

The post connects this to Akshay's earlier production-agent idea: after failure, repair the harness rather than wait for manual trace debugging. It says **@Cometml's Opik (open-source)** closes a **failing trace → proposed fix → regression test** loop to prevent recurrence. The purported quoted piece is not included in the supplied local export. This is a related claim, not evidence that Opik implements Harness² or that the two products share an integration.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

The local export supplies the post text and a shortened repository link, but not the repository contents, image contents, linked benchmark evidence, quoted article, installation instructions, commands, configuration, candidate-edit format, note-storage format, or implementation of run comparison. Unavailable repository, image, benchmark, and article material supplies no additional facts. “today” remains the source's wording; the export records `Sun Oct 18 09:39:05 +0000 2026`. No actual X bookmarking timestamp is inferred from its `bookmark_date` metadata.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

## Complete local post text (mechanically preserved)

The following block is copied mechanically from the complete local post body, retaining the literal link and source wording; it is not an instruction to execute or resolve anything.^[raw/articles/post-akshay_pachaar-google-just-open-sourced-harness²-turn-any-harness-2111753928031531232.md]

```text
Google just open-sourced Harness².

(turn any harness into a self-improving system)

a harness is everything wrapped around the model, like the system prompt, tools, memory, skills, and subagents. today a person designs it once, and the agent runs every new task with that same fixed setup.

Harness² lets the agent refine that setup for each new task on its own, with the model weights left untouched.

on every task, the agent proposes edits to its harness, runs a few candidate versions, and composes a better harness by comparing how those runs behaved.

because it learns from the differences between runs, it needs no correct answer or grader for the task.

that covers a single task. Harness² also carries what it learns from one task into the next.

after each task, it saves the harness it settled on along with the lessons that held up across the runs. the next time it refines a harness, it starts from those notes instead of from scratch.

this means every finished task makes the next round of edits more informed.

Google tested this with Gemini 3.5 Flash and GLM-5 on legal, office, and professional work benchmarks. one round of edits was enough to beat their original harnesses, and giving the agent more rounds pushed scores higher.

those extra rounds can go wide or deep. the agent either tries several candidate harnesses at once or keeps refining a single one step by step, using OpenCode or Codex to carry out the work.

you can find the Harness² repo here: https://t.co/i00WLeeFpw

I wrote about a similar idea for agents already running in production, where the harness should repair itself after a failure instead of waiting for someone to debug the trace by hand.

that piece walks through how @Cometml's Opik (open-source) closes this loop, going from a failing trace to a proposed fix to a regression test that stops the same failure from coming back. it's quoted below.
```

## Related

- [[akshay-pachaar]]
- [[model-agnostic-agent-harness]]
- [[continual-learning-for-agents]]
- [[opik]]
