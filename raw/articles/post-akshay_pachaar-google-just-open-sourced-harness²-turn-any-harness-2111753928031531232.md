---
source_url: https://x.com/akshay_pachaar/status/2111753928031531232
ingested: 2026-12-05
sha256: f27114dc80ece1453a31882dfa3b6d39f89c47fb3c36ecec9ddcff34825b0fe3
tweet_id: "2111753928031531232"
---

---
title: "Google just open-sourced Harness².\n\n(turn any harness into a self-improving system)\n\na harness is everything wrapped aro"
source: "x-bookmarks"
tweet_id: "2111753928031531232"
tweet_url: "https://x.com/akshay_pachaar/status/2111753928031531232"
author_name: "Akshay 🚀"
author_handle: "@akshay_pachaar"
tweet_date: "Sun Oct 18 09:39:05 +0000 2026"
bookmark_date: "2026-10-18"
content_type: "post"
character_count: 1899
retweet_count: 980
like_count: 7421
external_urls:
  - "https://t.co/i00WLeeFpw"
---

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
