---
title: SEO
created: 2026-05-31
updated: 2026-12-05
type: concept
tags: [content-strategy, marketing, search, seo, web-development]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md, raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
---

# SEO

Search Engine Optimization — optimizing web content to rank in search results. Traditional Google SEO plus emerging [[generative-ai-search-optimization]] for AI answer engines.

## Related Concepts

- [[marketing]] — SEO as marketing channel
- [[content-strategy]] — content for SEO
- [[generative-ai-search-optimization]] — AI search SEO
- web-development — technical SEO

## Related
- [[Bomx-qwoted-seo-backlinks-skill]] — SEO backlinks skill (Qwoted/PR)
- [[patreon-da-93-backlink]] — SEO tactic, DA 93 backlink method

## Local-folder SEO/GEO campaign library (Paul Vengeons, October 17, 2026)

[[paul-vengeons]] supplies a full 20-prompt campaign library, not a generic model capability claim. His runtime is Claude Desktop → Code tab → Opus 5.5 → one site folder, with connected Search Console/SERP/keyword/backlink data through his [[chatseo]] MCP or another real provider. It is separate from [[claude-cowork-seo-system]]’s logged-in Chrome/extension and Grok-branded local-audit variants; none of their setup or implementation is silently transferred. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

The author ranks five levers: match SERP intent; exact keyword at the start of the title; at least five same-topic contextual internal links with precise unique anchors; site authority; page-level deeplinks. Technical polish is secondary, not omitted: validate appropriate Article/FAQPage/Person/Organization structured data and update the sitemap. These priority and ranking-mechanism claims remain attributed, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Domain | Detailed source-specific supplement |
|---|---|
| Setup, model economics, business/rules files, connected-data acceptance | [[agent-seo-context-and-data]] — prompts 1–2. |
| Authority, buyer categories, live SERP openings, existing quick wins | [[agent-seo-opportunity-selection]] — prompts 3–6. |
| SERP briefs, secondary queries, titles, HTML template, reviewed first page | [[agent-seo-page-production]] — prompts 7–11. |
| No-unrequested-removal release check, internal links, homepage authority, deeplinks | [[agent-seo-publishing-and-links]] — prompts 12–15. |
| Evaluation queries, honest third-party outreach, factual comparisons | [[agent-seo-citation-outreach]] — prompts 16–18. |
| 90-day review, five-task Monday loop, acceptance gates and execution plan | [[agent-seo-review-loop]] — prompts 19–20. |

The full text’s prompts, context, quoted examples, literal body destinations, checklists and plan are mechanically retained in this hub and the supplements, not replaced by summary cards. The source’s launch date, model economics, SEO timing/algorithm assertions, anecdotes, customer traffic and product claims are not externally checked; it acknowledges a handful of sites, no control group, DR heuristics and no guarantees. Source-original metadata/date/errors remain raw; malformed metadata URL strings are not “fixed”. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

### Opening thesis and business context — verbatim

THIS IS THE SETUP I RUN MY OWN SITES ON. everyone's asking Claude for keyword ideas --> the newest model can run the whole campaign, from picking the battle to getting quoted by AI assistants. I'm giving away every single step for free

TLDR:

- 1. Opus 5.5 is cheap and fast enough to run your whole SEO chain on one model. That's new. The method is not

- 2. Never let it guess a number. Plug it into real data first, or it will invent search volumes with a straight face

- 3. Pick the battles your authority can win. Your Domain Rating decides which keywords are in reach today

- 4. Five levers carry rankings: intent, the title, internal links, site authority, links to the page. Everything else is polish

- 5. Build ONE perfect page by hand, then let Opus duplicate it from a template and a written process

- 6. One page a day is the ceiling. Two great ones a week is plenty

- 7. GEO is SEO with one extra map. The AI searches like Google and quotes what ranks

- 8. Most AI recommendations come from OTHER people's pages. Get into their lists, never rank yourself first in yours

- 9. Track 3 to 5 real prompts by hand every week. Skip the paid visibility score

- 10. Optimize once, wait 90 days, then judge. The next move after publishing is another keyword, not another edit

All 20 prompts are below, in the order I run them. Copy, adapt, paste ✅

To get similar results for your business: [try ChatSEO free for 7 days](https://chatseo.app/?utm_source=x&utm_medium=x-article&utm_campaign=opus-guide&utm_content=paul&utm_term=en)

I'm Paul. I've been doing SEO since 2020, I co-founded ChatSEO (we crossed $30k MRR in less than a year), and I built my consultant site by hand long before any of this. Claude has been running it with me since the start of 2026

Since October 1st, everything I do runs on Opus 5.5. My SEO, my content, the small operating system I built around my day. I said it on our podcast this week: I'm back on Claude and I do everything with Opus, it even drives my computer

So this is not a model review. You can find a hundred of those

This is the stack. The 20 prompts I actually use, in the order a real SEO campaign runs, with what each one does, why it works, and where it breaks

Some of it is boring. Choosing battles, waiting 90 days, saying no to page 13 of the day. That's the part that makes money

Little tip: bookmark this. You'll come back to it

And if it helps you, a like, a quote or a bookmark is what keeps these coming 🙏


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Load-timed SEO knowledge and enforceable safeguards (November 2, 2026)

[[nicholas-dulait]] adds a distinct Claude Code memory design rather than another campaign prompt stack: a concise CLAUDE.md map, path-scoped .claude/rules/, invoked/relevant skills and per-repository auto memory. [[seo-memory-layout-and-playbooks]] mechanically preserves the complete file tree, sample map, money-page/brief rules and Search Console page-refresh skill. [[seo-memory-operations-and-guardrails]] preserves the complete seven-step setup prompt, correction feedback, load/compaction order, PreToolUse JSON/exit-code boundary, five health commands, pitfalls and five-question audit.

The author's 128-line map, 17 skills and 171 memory files (63 corrections), reported silent index truncation and robots.txt-blocking test remain source claims. The example skill compares 90 days against the previous 90, checks CTR against site average for that position and records dated decisions without changing ranking URLs. ChatSEO supplies Search Console through MCP, not guaranteed memory enforcement. A single-company sample, pre-existing co-founder SEO expertise and a 30-line map alternative for monthly site work limit generalisation; no linked next-step automation is inferred.

^[raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
