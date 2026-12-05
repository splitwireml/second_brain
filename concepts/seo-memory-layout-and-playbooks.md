---
title: "SEO Memory Layout and Playbooks"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, memory, knowledge-management, workflow, skills, claude-code]
sources: [raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
---

# SEO Memory Layout and Playbooks

## Contract and evidence boundary

Nicholas Dulait (@NicholasDulait), November 2, 2026, describes a Claude Code SEO knowledge system: a 128-line map, 17 skills and 171 memory files. Reading time is claimed as 6 minutes and initial setup about 10 minutes. This is one company's report, not a tested installation or current documentation check.

The reusable principle is load-timed knowledge placement: persistent map, path-triggered rules, invoked/relevant procedures and an agent-written diary. Search Console supplies changed performance, not the memory itself. The full 17-skill inventory is not supplied: article pipeline, newsletter, content brief, page refresh and monthly report are examples, with only page-refresh specified as a complete skill. No missing skills are inferred.

This Claude Code/four-layer variant is distinct from Paul Vengeons's Code-tab/Opus 5.5 campaign library and the Cowork/Grok browser stacks. It does not require Obsidian, a database, plugins or a newly installed package. No model is named here. Hooks and ChatSEO MCP are source-described interfaces, not supplied working integrations.

Related: [[seo]], [[knowledge-management]], [[agent-seo-context-and-data]], [[nicholas-dulait]], [[chatseo]] and [[seo-memory-operations-and-guardrails]]. Exact source sections below preserve all filenames, the complete tree, map, path rules and page-refresh procedure; commands are archival text, not executed.

An SEO second brain in Claude Code is four layers, each loading at a different moment:

1. CLAUDE.md, the map. You write it. Loads every session. Your site, your audience, your money pages, the rules Claude needs every single time.

2. .claude/rules/, the reflexes. You write them. Load only when Claude touches matching files. Your blog rules, your landing page rules.

3. Skills, the playbooks. You write them. Load only when invoked or relevant. Your content brief, your page refresh, your monthly report.

4. Auto memory, the diary. Claude writes it. Loads every session (first 200 lines or 25KB). Every SEO correction you ever made.

The golden rule: put each piece of SEO knowledge in the layer that loads only when it's needed.

That's how your brain stays big while Claude's context stays small.

# What You Need

- Claude Code. Some features below need a recent version, noted where it matters.

- One folder per site. Plain .md files.

- Your Search Console. The brain stores what you know, the data tells it what changed.

- 10 minutes. You fill the rest in as you go.

No installs, no plugins, no database.

If you have never run SEO from Claude Code at all, start with the setup I published first:

[Embedded Tweet: https://x.com/i/status/2104488222575190439]

# First, the 2 Myths That Break Most SEO Setups

A lot of people built their Claude SEO setup on these two lines, and now wonder why Claude still rewrites their ranking URLs.

Myth 1: "CLAUDE.md is the system prompt, so Claude obeys it." The docs say CLAUDE.md content is delivered as a user message after the system prompt, not inside it. Claude reads it and tries to follow it, with no guarantee of strict compliance, especially for vague rules.

Myth 2: "Write 'never touch robots.txt' and you're protected." Anthropic is explicit: Claude treats memory files "as context, not enforced configuration." If something must never happen on your site, a polite sentence is not enough. Use a PreToolUse hook (Layer 4 shows ours).

Translation: if your "never noindex the pricing page" lives only in CLAUDE.md, you're hoping, not protected.

Now let's build it properly.

# The Skeleton

```
my-site-seo/
├── CLAUDE.md            # Layer 1: the map (keep under 200 lines)
├── CLAUDE.local.md      # your private notes (gitignore it)
├── decisions.md         # every SEO call you made, and why
├── strategy/            # audience, positioning, competitors
├── keywords/            # one cluster per file
├── pages/               # one money page per file: URL, target query, status
├── briefs/              # content briefs in progress
├── reports/             # monthly Search Console reviews
└── .claude/
    ├── rules/           # Layer 2: load only when needed
    │   ├── briefs.md    # paths: briefs/**
    │   └── pages.md     # paths: pages/**
    └── skills/          # Layer 3: playbooks
        └── page-refresh/
            └── SKILL.md
```

Layer 4 (auto memory) you don't create. Claude does. Open it any time with /memory.

One topic per file, always: best-crm-for-agencies.md, not keywords-2.md. Lowercase, hyphens.

# Layer 1: CLAUDE.md, the Map (Under 200 Lines)

This is where every SEO overdoes it.

You get burned once by a changed URL, so you add a rule. Then a rule for titles. Then one for internal links. Six months later CLAUDE.md is a 600-line wall, and Claude follows less of it than when it was 50.

That's the docs, not paranoia: their target is under 200 lines per CLAUDE.md, because longer files "consume more context and reduce adherence."

Ours is 128 lines, and it runs content, email and outbound for a whole company.

```
# my-site.com: SEO map
<!-- For humans: last cleaned 2026-11-02. Keep under 200 lines. -->

## The site
- Sells: project management software for agencies
- Reader: agency owners, 5 to 50 people
- Money pages: /pricing, /features, /vs/* (never change their URLs)

## Where things live
- keywords/: one cluster per file, with the target page
- pages/: one file per money page, current position and last refresh
- decisions.md: every SEO choice, with the reason

## How to answer
- Real data before opinions: ask for Search Console numbers, never guess volumes
- Quote the file you used. If no file covers it, say so.

## Always in focus
- This quarter: @strategy/now.md
```

Three tricks hiding in that example:

1. HTML comments cost zero tokens. Block-level <!-- --> comments are stripped before CLAUDE.md is loaded. Leave notes for your team for free.

2. Imports organise, they don't save. The @strategy/now.md line loads that file every session. Imports "don't reduce its context cost", so import only what must always be in focus.

3. Backticks turn an import off. Wrap the path in backticks and Claude reads it as plain text.

Don't want to write it from scratch? Run /init and Claude drafts a starter CLAUDE.md from your folder.

Personal layer: CLAUDE.local.md sits next to it, for you only. Global layer: ~/.claude/CLAUDE.md applies to every site on your machine.

# Layer 2: Rules That Load Themselves

If all your SEO rules live in CLAUDE.md, every one of them loads in every session.

Your brief rules load when you fix a typo. Your landing page rules load when you write a blog post. You pay for all of it, every time.

Put Markdown files in .claude/rules/ with a paths: field, and each rule loads only when Claude reads or edits a matching file.

.claude/rules/pages.md:

```
---
paths:
  - "pages/**"
---
# Money pages
- Never change a URL that has clicks in the last 90 days
- One target query per page. Check keywords/ before adding a new one
- Every edit gets a line in decisions.md with the date
```

.claude/rules/briefs.md:

```
---
paths:
  - "briefs/**"
---
# Content briefs
- Start from the top 10 results for the query, not from memory
- Say what the page adds that the top 10 don't. No answer, no brief
- Never invent a statistic. Real number or none
```

Ask about /pricing and the page rules switch on. Ask for a brief and the brief rules switch on. Ask about your sitemap and neither one loads.

Rules without paths load at launch, like CLAUDE.md.

# Layer 3: Skills, the Playbooks

CLAUDE.md is for facts. Anything that is a procedure belongs in a skill.

Skills "only load when you invoke them or when Claude determines they're relevant to your prompt." We run 17 of them, from our article pipeline to our newsletter.

The one every site needs is the page refresh, because pages already ranking are the cheapest clicks you will ever get.

.claude/skills/page-refresh/SKILL.md:

```
---
name: page-refresh
description: Use when I ask to refresh a page, or which pages are losing clicks.
---
1. Pull the last 90 days vs the previous 90 from Search Console for the page.
2. List the queries that lost clicks, and the ones with impressions but no clicks.
3. Read pages/<page>.md and the matching rules before changing anything.
4. Propose the edits: new sections for the missing queries, title and meta only
   if CTR is below the site average for that position. Never touch the URL.
5. Log the change and the date in decisions.md.
```

Now "refresh /pricing" runs the whole routine, and the other 29 days of the month those steps take zero context.

Step 1 is where most people stall, because exporting Search Console by hand kills the habit. We plug ChatSEO into Claude through its MCP server, ChatSEO reads the Search Console data, and the step becomes one line: "which of my pages lost clicks over the last 90 days?"


^[raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
