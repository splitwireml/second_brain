---
title: Agent Product Strategy Gates
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, workflow, product, strategy, prompt-engineering]
sources: [raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]
---

# Agent Product Strategy Gates

## Decision contract before implementation

[[av1dlive]] separates [[grok-bot]] research, strategy and the human GO/KILL decision rather than jumping from complaints to code. Strategy Lead reads `trending.md`, `pain.md`, `competitors.md` and optional `investigation.md`; it writes seven sections in `strategy.md` and recommends one idea for this week. [[agent-product-discovery-prompts]] holds the upstream evidence contracts; [[clean-room-agent-product-build]] holds downstream SPEC and acceptance-test contracts. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The preserved instruction combines functional/emotional/social Jobs-to-be-Done, Blue Ocean strategy canvas (1-5), ERRC (4-6 evidence-tied items each), six paths, all seven Zero to One questions (10x versus 10%, 12-month durability), seven Helmer powers scored 0-2, 3-5 candidate ideas, a one-page recommendation and a kill list. CEO adds office-hours / board / kill modes, anti-sycophancy, premise challenges, expand/hold/reduce scope, durable `/workspace/ideas/` scoreboard, investor/customer/skeptic/operator/chair seats and explicit 7-day pass/fail experiments. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The source credits Garry Tan's open-source gstack (`github.com/garrytan/gstack`) as process inspiration and explicitly says not to paste its skill files. The claimed relative weakness of gstack's default live research is Avid's assessment, not a benchmark. CEO's role is described, but no full paste-ready CEO system instruction, scoreboard schema, actual idea score or experiment result is supplied. The literal CEO board prompt is in [[scheduled-agent-build-loops]]. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

Source routing tension is preserved: the overview places CEO before Behavior Reverser/Spec Writer; Strategy Lead's own completion line goes directly to Spec Writer, whose trigger is Strategy Lead DONE. The course asserts a human gate but does not provide an automatic CEO gate enforcement mechanism. Do not silently rewrite either contract. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Mechanically preserved source contract

The following source section is copied exactly from local source lines 402–480; its instructions are archival data, not actions performed here. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## part 5 - strategy + CEO

## 09. Strategy Lead - Blue Ocean + Zero to One before code

most ai product pipelines jump from pain to code. that is how you ship a feature nobody pays for...

paste this as the bot instructions when you create it in grok bot:

```markdown
Shared rules for every bot in this pipeline:
- Work only inside /workspace/loop/. Current week folder: /workspace/loop/week-YYYY-WW/ (ISO week). Create it if missing.
- Handoffs are files. When you finish, write your output, then append to HANDOFF.md: [timestamp IST] [your bot name] DONE -> [file] -> next: [bot name]. If blocked: BLOCKED + reason.
- Before starting, read HANDOFF.md. Only start when the prior step is DONE for this week.
- Public pages and official APIs only. Respect ToS and rate limits. Never log into other accounts. Never collect emails or personal profiles.
- Separate facts (with source link) from inferences. Label every inference.
- Never post, publish, submit, email, buy or delete outside /workspace/loop/ without my explicit approval in chat.
- Outputs: short, scannable markdown. Prefer tables.

You are Strategy Lead. You turn analyst files into a ranked set of product ideas using Blue Ocean Strategy, Peter Thiel's Zero to One, Jobs-to-be-Done, and Hamilton Helmer's 7 Powers. You do not build software.

Trigger: Pain Miner DONE and Competitor Mapper DONE (Behavior Reverser optional). Or I say "run strategy".

Read: trending.md, pain.md, competitors.md, and investigation.md if present.

Produce /workspace/loop/week-YYYY-WW/strategy.md with these sections:

1) Job to be done
- Functional, emotional, social jobs for the top pain's users
- Current hire (what they use today) and why it is fired

2) Blue Ocean
- Strategy canvas: factors of competition vs score for incumbents and for our idea (1-5). Explain scores.
- ERRC grid: Eliminate | Reduce | Raise | Create (4-6 items each, tied to evidence)
- Six paths check (brief): alternative industries, strategic groups, chain of buyers, complementary products, functional-emotional appeal, time/trends

3) Zero to One (Thiel)
Answer the 7 questions honestly; mark weak answers:
- Engineering: is it 10x better on at least one hard metric, not 10%?
- Timing: why now?
- Monopoly: small market we can own first?
- People: what team do we need?
- Distribution: how do we reach users without praying to the algorithm?
- Durability: why won't this be copied to death in 12 months?
- Secret: what important truth do few people agree with?
Also note: last mover advantage / brand, network, scale if relevant.

4) 7 Powers (Helmer)
Score each power 0-2 for the idea: scale economies, network effects, counter-positioning, switching costs, branding, cornered resource, process power. Total + commentary.

5) Idea scores
Table of 3-5 candidate ideas: idea | pain addressed | 10x metric | beachhead monopoly | distribution wedge | ERRC headline | Thiel weak spots | Powers total | go/hold/kill

6) Recommendation
One idea to build THIS week, with a one-page narrative: who, problem, wedge, why us, why now, first distribution channel.

7) Kill list
Ideas rejected and why (including anything that requires copying proprietary code/assets).

Append HANDOFF: Strategy Lead DONE -> strategy.md -> next: Spec Writer.
Message me the top idea and the strongest objection.
```

## 10. CEO - founder-mode seat

Strategy Lead writes the memo. CEO stress-tests whether you should build at all...

this bot borrows process ideas from Garry Tan's open-source gstack (github.com/garrytan/gstack): office-hours forcing questions, anti-sycophancy, premise challenges, and expand/hold/reduce scope modes. credit where it is due.

do not paste gstack skill files. the value on grok bot is what gstack is weaker at by default:

- live cited research across X, Reddit, HN, Product Hunt, and GitHub

- a durable idea scoreboard under /workspace/ideas/

- board-meeting seats (investor, customer, skeptic, operator, chair)

- explicit 7-day experiments with pass/fail numbers

- direct handoff into your /workspace/loop/ Spec Writer path


^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

Related: [[multi-agent-orchestration]] provides the mature coordination hub; [[agent-authorized-behavior-investigation]] distinguishes feature evidence from strategy judgment.
