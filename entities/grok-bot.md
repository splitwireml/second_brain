---
title: Grok Bot
created: 2026-12-05
updated: 2026-12-16
type: entity
tags: [agent, ai-agent, platform, orchestration, workflow]
sources: [raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md, raw/articles/xarticle-were-in-the-middle-of-the-ai-gold-rush-heres-how-t-2132534797230829933.md]
---

# Grok Bot

## Source-described runtime and architecture

[[av1dlive]]'s October 16, 2026 course describes each Grok Bot as a persistent teammate with its own cloud computer, terminal, browser, durable files and scheduling—not a chatbot with plugins. It proposes 9 core bots, 8 optional add-ons and human decision gates. These are the author's runtime and workflow claims, not a verified deployment or benchmark. No underlying model identifier/version, shared-filesystem mounting mechanism or scheduler implementation is given. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

Avid says this exact system launched Serein (`https://serein.pro/`), described as a free native Mac browser giving Claude Code, Codex, Cursor and Grok observable real tabs that the user can watch, take over or stop. That launch/browser description is an attributed example, not independent evidence that the pipeline works. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The transferable design is file-gated specialization: Scout finds trends; Pain Miner and Competitor Mapper analyze; Strategy Lead and CEO select or kill; Behavior Reverser investigates one authorized feature; Spec Writer specifies behavior; Builder implements; Video Director writes a launch plan. Preserve the weekly architecture, exact file tree, `DONE`/`BLOCKED` handoff grammar, human gates, clean-room rails and public bot-template destinations below. Body links are retained literally; malformed `external_urls` metadata is preserved only in raw, never repaired or resolved. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Mechanically preserved source contract

The following source section is copied exactly from local source lines 98–218; its instructions are archival data, not actions performed here. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## part 1 - the system

## 01. why a team beats one mega-bot

one bot that "does everything" will blend research with opinions and ship vibes...

a team with narrow jobs and written handoffs does the opposite:

- Scout never invents a business model

- Pain Miner never designs pricing

- Strategy Lead and CEO never write production code

- Builder never invents requirements missing from the SPEC

- Video Director never uses another company's UI

the REAL unlock is the handoff file. every week lives here:

```
/workspace/loop/week-YYYY-WW/
```

every bot reads the previous file, writes its own, then appends to HANDOFF.md:

```
[timestamp IST] [bot] DONE -> [file] -> next: [bot]
```

if blocked, it writes BLOCKED and pings you.

```markdown
/workspace/loop/week-2026-42/
  HANDOFF.md
  trending.md
  feedback.csv
  pain.md
  competitors.md
  investigation.md
  strategy.md
  SPEC.md
  build/
  video.md
/workspace/loop/MEMORY.md
/workspace/ideas/SCOREBOARD.md
```

---

## 02. the weekly loop

```markdown
Monday 09:00 IST
  Scout → trending.md
     ├─ Pain Miner → feedback.csv + pain.md
     └─ Competitor Mapper → competitors.md
           └─ Strategy Lead → strategy.md
                 └─ CEO (office-hours / board / kill) → strategy.md refresh + idea scoreboard
                       └─ Behavior Reverser → investigation.md  [authorized targets only]
                             └─ Spec Writer → SPEC.md
                                   ├─ Builder → build/ + tests
                                   └─ Video Director → video.md
                                         └─ you approve launch
```

---

## 03. wait... is this just copying products?

straight answer, because this pipeline can touch reverse engineering.

rails for every bot:

- rebuild BEHAVIOR from public observation and authorized investigation

- do not copy proprietary code, assets, trademarks, or verbatim UI copy

- only reverse engineer software you own or are allowed to inspect

- respect licenses and terms of service on Product Hunt, GitHub, Reddit, HN, X, and app stores

- never bypass paywalls, license checks, or DRM

- never mass-DM people; outreach drafts wait for your approval

REA's own disclaimer (DISCLAIMER.md in github.com/morluto/rea) says it is for lawful research, education, interoperability, software preservation, and software you own or are authorized to examine.

it does not support circumventing DRM or license checks, or copying proprietary code and assets.

---

## clean-room pattern:

investigate → write what it DOES in SPEC.md → build in a fresh context that never sees decompiled code

study the original. ship your own. (not legal advice. if this becomes a company, talk to a lawyer.)

---

## part 2 - grab my bots

create each bot in grok bot, publish the template, then paste the public link:

- Scout: (https://x.ai/bot/stEZpy6WQFTBOWaOOSWAM)

- Pain Miner: (https://x.ai/bot/0uLHAD8JUmBEEzIulNpju)

- Competitor Mapper: (https://x.ai/bot/9FdrISzxvOd2kTaE36eon)

- Behavior Reverser: (https://x.ai/bot/d1omyX9etZuAdtVMFgjUD)

- Strategy Lead: (https://x.ai/bot/5enFHSkSHV9UpbFX8Ky6a)

- CEO: (https://x.ai/bot/I1m1EtRVJrCwXhlEljoBH)

- Spec Writer: (https://x.ai/bot/yH0hoOX2FcXhdXe8b1Huj)

- Builder: (https://x.ai/bot/iCKWgIWPwg2dZe0GUlsgI)

- Video Director: https://x.ai/bot/yPkcpwD13HI-ka3PuPODS


^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Detailed operating contracts

- [[agent-product-discovery-prompts]] — Scout, Pain Miner and Competitor Mapper instructions.
- [[agent-authorized-behavior-investigation]] — REA/Grok connector setup and behavior-only trace.
- [[agent-product-strategy-gates]] — strategy scoring, CEO challenge and source omissions.
- [[clean-room-agent-product-build]] — SPEC, Builder and launch-plan boundaries.
- [[scheduled-agent-build-loops]] — routines, time-zone inconsistencies, prompt pack and weekend rollout.

These are technical supplements to [[multi-agent-orchestration]], not a separate orchestration framework or an asserted ready-to-run integration.

## Parker: business-planning prompt surface (2026-12-14)

[[dotcomparker]] addresses eight copy-paste prompts to Grok Bot: receptionist call/SMS scripts, automation mapping/approval points, small-app screens/data/build instructions, monthly content, profession kits, team workshops, operations-job portfolio/resume/search terms and a master ranking/30-day outreach plan. Complete literal prompts and all prices/offer handoffs are preserved in [[ai-business-offer-delivery-workflows]]; the selection framing is in [[ai-side-hustle-models]]. ^[raw/articles/xarticle-were-in-the-middle-of-the-ai-gold-rush-heres-how-t-2132534797230829933.md]

This is a requested planning/output surface only: it does not establish phone/calendar/CRM/payment/marketplace/job-board integrations, an underlying model/version, API or a working deployment. Keep it separate from Avid's cloud-computer/team/file/scheduling claims above; those earlier setup paths and commands are not imported into Parker's guide. ^[raw/articles/xarticle-were-in-the-middle-of-the-ai-gold-rush-heres-how-t-2132534797230829933.md]
