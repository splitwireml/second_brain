---
title: Scheduled Agent Build Loops
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, workflow, scheduling, orchestration, prompt-engineering]
sources: [raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]
---

# Scheduled Agent Build Loops

## Routine, memory and rollout contract

This technical supplement to [[multi-agent-orchestration]] preserves [[av1dlive]]'s [[grok-bot]] routine prompts, starter message, prompt pack, limits and weekend rollout mechanically. The schedules are source-described rather than created here: Monday trend scan; daily connector watch; daily append-only complaint sweep; launch +48h retrospective into `retro.md`, `/workspace/ideas/SCOREBOARD.md` and `MEMORY.md`. Public X read-path rate limits of roughly 30 calls/min and 1000/day are source claims, not checked platform limits. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The source labels routines as EST (Monday 09:00, daily 19:00 and 10:30) but the Scout/watch prompt bodies use IST, as do the main weekly loop and weekend kickoff. Preserve this conflict rather than converting zones or inventing a cron expression. Folder placeholders also differ: `week-YYYY-WW` versus `week-[YYYY-WW]`. Neither is silently normalized. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

One writer per file; Pain Miner + Competitor Mapper and Builder + Video Director are parallel pairs; all non-Scout agents wait for HANDOFF; publishing/outreach/purchases/new binary targets require the user; uncertainty means BLOCKED. Saturday creates bots, adds routines and pins REA/tries Notes; Sunday manually runs research, strategy/CEO, tiny-wedge SPEC/build/video; the following week ships small, reviews +48h and only then adds Distribution / Metrics. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The course advertises 8 add-ons and free core templates; its optional-bots section is empty, with only Distribution, Metrics, Metrics Watcher and Watcher chat named elsewhere. It supplies no complete eight-bot list, add-on prompts, routine UI steps, actual scheduling configuration or STATUS-block schema. Strategy Lead/CEO can be wrong; distribution remains human-owned; REA cannot see unshipped server code, and tests are mandatory. No absent continuation is inferred. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Mechanically preserved source contract

The following source section is copied exactly from local source lines 597–760; its instructions are archival data, not actions performed here. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## part 7 - routines

## 14. schedule these so the team runs without you babysitting

grok bot can run on a schedule. paste each as a routine prompt on the bot named below. times are EST.

A) Monday 09:00 EST - X + multi-source trend scan (Scout)

note: public X search tools are rate-limited (on the order of 30 calls/min and 1000/day on the public read path used here). keep the scan bounded. prefer fewer, higher-signal queries over spam.

```
You are Scout. It is Monday 09:00 IST. Create /workspace/loop/week-[YYYY-WW]/ if needed.
Run your full trending scan: Product Hunt, GitHub Trending, Hacker News, the configured subreddits, and public X search.
Stay inside rate limits (batch X queries; stop near daily cap). Public pages and official APIs only. Respect ToS.
Write trending.md and raw/sources.csv. Append HANDOFF.md: Scout DONE -> trending.md -> next: Pain Miner, Competitor Mapper.
Message me a 5-bullet summary and the top 3 names. Do not invent products.
```

B) Daily 19:00 EST - REA + grok bot watch (Behavior Reverser or a Watcher chat)

```
Daily REA + Grok Bot watch (19:00 IST).
1) Check whether the custom MCP server named "rea" still lists tools on this cloud computer. If missing, propose the exact setup steps from REA client docs (npx -y rea-agents@[pinned] mcp) and wait for approval.
2) Search public X/HN/GitHub for new REA or Grok Bot setup breakages, version notes, and scam lookalike repos. Cite links. Prefer official morluto/rea, rea.tools, and npm rea-agents.
3) Append notes to /workspace/loop/MEMORY.md under ## tool-watch [date].
Do not update MCP or install anything without my approval.
```

C) Daily 10:30 EST - complaint sweep (Pain Miner, after Scout exists for the week)

```
Daily complaint sweep for the current ISO week folder.
If trending.md is missing, stop and say Scout has not run.
Else pick the current top 3 products in trending.md (or my pinned list) and collect NEW public complaints since yesterday into feedback.csv (append).
Recompute pain.md themes. Append HANDOFF if rankings change enough to notify Strategy Lead.
Public sources only. No logins. No personal data.
```

D) Every launch +48h - post-performance check (Metrics Watcher or CEO quick-take)

```
It is 48 hours after launch for week-[YYYY-WW].
Read LAUNCH_NOTES.md and any metrics I pasted into metrics_raw/.
Write retro.md: what moved, what failed, implications for next Scout keywords.
Update /workspace/ideas/SCOREBOARD.md and append 3 lessons to MEMORY.md.
STATUS block at the end. Do not post anything.
```

---

## part 8 - handoffs, optional bots, limits

## 15. handoff protocol

1. every bot checks HANDOFF.md before working

2. one writer per file

3. parallel pairs: Pain Miner + Competitor Mapper; Builder + Video Director

4. only you approve publishing, outreach, purchases, or a new binary target

5. when unsure, BLOCKED.

starter message after you create the bots:

```
you are part of my weekly build pipeline. shared folder is /workspace/loop/.
this week is week-[YYYY-WW]. follow your system instructions.
wait for HANDOFF.md before starting unless you are Scout.
never publish without my approval.
```

---

## 16. ways to push further (optional bots)

## 17. what this system can NOT do

- REA cannot see server-side code that was never shipped to the client

- decompilation is reconstruction; tests are mandatory

- native RE still needs legal Ghidra/Hopper/IDA and often a strong model

- grok bot may refuse reverse-engineering tasks if you frame them badly; always state authorization

- on grok bot, REA runs on the bot's cloud computer; upload only authorized targets

- star counts and hype posts are not proof a rebuild is easy

- distribution is still on you

- Strategy Lead and CEO can be wrong; you decide

## 18. prompt pack

- monday kickoff

```
run week [YYYY-WW]. Scout first at /workspace/loop/week-[YYYY-WW]/.
everyone else wait for HANDOFF.md.

```

- authorize REA

```
Behavior Reverser: I own / am authorized to inspect the software at /workspace/loop/week-[YYYY-WW]/target.
feature: [feature]. produce investigation.md. behavior only. no proprietary code dumps.

```

- CEO board

```
CEO: board-meeting mode on the top idea in strategy.md.
live research on. cite sources. end with GO/HOLD/KILL and a 7-day pass/fail experiment.
```

- clean-room build

```
Builder: you only get SPEC.md. do not open target/ or investigation.md.
build under build/. tests for every acceptance item.
```

---

## 19. one-weekend protocol

saturday

- create the core bots (or open the template links once you publish them)

- set Scout routine to Monday 09:00 IST; add the daily watches

- pin REA; run the Notes example

sunday

- run Scout once manually

- Pain Miner + Competitor Mapper

- Strategy Lead, then CEO office-hours or kill-my-darlings

- SPEC for a tiny wedge; start Builder; draft video.md

following week

- ship something small

- run the +48h performance check

- only then add Distribution / Metrics optional bots

one week from now you should have a folder of evidence, a ranked pain list, a strategy memo with a CEO decision, and either a build or a clean kill... not another bookmark pile

the people winning right now are not the ones with a smarter model. they are the ones with a TEAM of bots, a SPEC, and a monday routine...

---

we used this exact system to launch [Serein](https://serein.pro/), a free native Mac browser that gives Claude Code, Codex, Cursor and Grok the web in real tabs you can watch, take over or stop


^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

Related contracts: [[agent-product-discovery-prompts]], [[agent-authorized-behavior-investigation]], [[agent-product-strategy-gates]], [[clean-room-agent-product-build]].
