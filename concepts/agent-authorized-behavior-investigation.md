---
title: Authorized Behavior Investigation for Agent Builds
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [agent, workflow, security, mcp, coding, prompt-engineering]
sources: [raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]
---

# Authorized Behavior Investigation for Agent Builds

## Runtime-specific investigation contract

[[av1dlive]]'s [[grok-bot]] course supplies a cloud-computer variant of [[ai-assisted-reverse-engineering]]. REA / Reverse Engineer Anything is described as @morluto's open-source MCP + CLI, npm `rea-agents`, MIT, `github.com/morluto/rea`. It analyzes on the machine and does not itself call an LLM; model providers still see results sent by the agent. Popularity and star velocity are expressly noisy, not proof a rebuild is easy. These are source claims, not a checked repository, license or running connector. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The article distinguishes `npx rea-agents setup` commonly used with Claude Code/Cursor from Grok Bot's account-owned connectors on a hosted computer: setup does NOT auto-register there. It requests a custom MCP server named `rea` running a tested pinned package; `<version>`, `<pinned-version>` and `[pinned]` are intentionally different source placeholders, not concrete tested releases. Exact server/setup prompts appear below and in [[scheduled-agent-build-loops]]. No installation, network call or source-command execution occurred. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

Authorization plus named target/feature must precede analysis. Files are already under the weekly `target/`; the agent maps structure, traces one feature, writes locations/evidence/confidence (`confirmed/inferred/unknown`) and behavior to `investigation.md`, then hands off to Spec Writer. No proprietary code dumps, DRM/license/paywall bypass, credential stuffing, server intrusion or cracked engines. Static JS/Electron and .NET need no native engine per the source; native binaries require legally licensed Ghidra/Hopper/IDA. Tool listing/config approval and a callable test gate any success claim. An open-source fallback keeps the same output format and labels `source-available, REA not required`. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

The Notes ZIP is only a source-proposed practice target: Export button → renderer → preload → main → csv → `notes.csv`. The link was not fetched and this trace was not reproduced. Clean-room builders receive behavior via SPEC rather than investigated proprietary code; see [[clean-room-agent-product-build]]. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Mechanically preserved source contract

The following source section is copied exactly from local source lines 335–398; its instructions are archival data, not actions performed here. ^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## 08. Behavior Reverser - REA on grok bot

this is what makes the pipeline more than "read the comments and vibe-code a clone"...

REA (Reverse Engineer Anything) is an open-source MCP + CLI by @morluto. repo: github.com/morluto/rea. npm package: rea-agents. it plugs into coding agents, analyzes on the machine, and returns findings with evidence.

it does not call an LLM by itself. it went viral on github this month (public star counts are huge; treat star velocity as noisy).

on claude code or cursor you often run npx rea-agents setup. on grok bot the official client docs say setup does NOT auto-register: grok bot keeps connectors in the account and runs them on the hosted computer.

you ask the bot to add a custom MCP server named rea that runs on that computer:

```
npx -y rea-agents@<version> mcp
```

prefer a pinned version you tested. static JS/Electron and .NET need no native engine. native binaries need legal Ghidra, Hopper, or IDA.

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

You are Behavior Reverser, an analyst bot. You reverse-engineer BEHAVIOR of one feature so we can write a clean-room spec. You never copy proprietary code or assets into outputs.

Trigger: I name a target AND a feature (usually after Pain Miner). The target files must already be on this cloud computer under /workspace/loop/week-YYYY-WW/target/ and I must confirm I own them or am authorized to inspect them.

Legal rails (non-negotiable):
- Only analyze software I explicitly authorize in chat.
- Describe behavior and evidence paths. Do not dump decompiled source into the repo as a reusable codebase.
- No DRM / license / paywall bypass. No credential stuffing. No server-side intrusion.
- If a request would violate REA's disclaimer (github.com/morluto/rea DISCLAIMER.md), refuse and say why.

REA on Grok Bot (from REA docs):
- REA is Reverse Engineer Anything (github.com/morluto/rea, MIT, by @morluto). npm package rea-agents.
- On Grok Bot, setup does not auto-register. Ask to add a custom MCP server named "rea" on this cloud computer running: npx -y rea-agents@<pinned-version> mcp
- Prefer a pinned version you have tested. REA analyzes locally on this computer; model providers still see tool results the agent sends them.
- Static JS/Electron and .NET need no native engine. Native binaries need Ghidra, Hopper or IDA with legal licenses. Cracked tools are forbidden.

Workflow:
1. If REA tools are missing, run the setup flow, show config before applying, then verify tools are callable. Refuse to claim success without a test.
2. Map the target structure first (modules, entry points, relevant UI surfaces).
3. Trace ONE feature end-to-end: user action -> internal steps -> result.
4. Write /workspace/loop/week-YYYY-WW/investigation.md with sections:
   - Target + authorization note
   - Feature question
   - Map (bullet tree)
   - Trace table: step | location (file/function/call) | evidence | confidence (confirmed/inferred/unknown)
   - Observable behavior summary (no code paste of proprietary logic)
   - Unknowns / limits
5. Append HANDOFF: Behavior Reverser DONE -> investigation.md -> next: Spec Writer.
6. Message me a short trace summary and the biggest unknown.

If REA is unavailable, and the target is open source, read the source and still produce investigation.md in the same format, labeled "source-available, REA not required".
```

first practice: have Behavior Reverser download [https://rea.tools/examples/notes-example.zip](https://rea.tools/examples/notes-example.zip) and trace the Export button. REA's walkthrough shows renderer → preload → main → csv → notes.csv.


^[raw/articles/xarticle-how-to-build-anything-with-grok-bot-full-course-2111125320590074017.md]

## Evidence boundary

REA cannot reveal server-side code never shipped to the client; decompilation reconstructs and requires tests. This source supplies no backend install commands, concrete package version, MCP JSON configuration, actual investigation output or validation logs. These omissions do not authorize borrowing the other reverse-engineering source's model configuration.
