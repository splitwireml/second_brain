---
title: "Agent SEO Context, Data and Process Contracts"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, workflow, context-engineering, mcp, prompt-engineering]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md, raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
---

# Agent SEO Context, Data and Process Contracts

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Contract | Source-specific requirement |
|---|---|
| Runtime | Claude Desktop → Code tab → Opus 5.5 → one local site folder; CMS computer-use examples are WordPress, Shopify and Webflow. |
| Inputs | Search Console clicks/impressions/queries/pages plus live SERPs, keyword estimates and backlink data; ChatSEO MCP is his provider, not a required universal integration. |
| Connection acceptance | Compare top 5 pages by clicks over the last 28 days with Search Console manually: pages, ordering and numbers must agree. Search Console is described as 2–3 days late. |
| Persistent artifacts | `site-context.md` asks one question at a time; `seo-process.md` governs duplicate checks, exact titles/anchors, schema validation, sitemap, nonfabrication and approval. |
| Ranking priority | Intent → exact keyword in title → at least five contextual internal links → site authority → deeplinks; the author ranks alt text, headings, descriptions, URL and schema below those levers. |
| Scope boundary | The September 22, 2026 launch date, 40% cheaper/60% cheaper cache/>30% faster/81.8% OSWorld 2.0 claims are reported by this source, not independently verified or updated. |

This is a local-folder/Code-tab/MCP workflow, not the separate Cowork Chrome-extension or Grok Bot audit stacks. The article provides no MCP configuration, credentials, API endpoints, cache controls, computer-use installation procedure or executable automation. It mentions a roadmap as memory but supplies no roadmap filename or schema. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## What actually changed with Opus 5.5 (and what didn't)

Anthropic shipped Opus 5.5 on September 22, 2026. Three numbers from that launch matter for SEO work

- It is about 40% cheaper to run than Opus 5

- Reading from the cache got 60% cheaper

- It writes more than 30% faster, and it scored 81.8% on the OSWorld 2.0 computer use benchmark

Here's why those three matter more than any benchmark chart

SEO with an AI is a chain. Research, then a brief, then a page, then the integration in your CMS, then the follow up. Until now, most people I know saved the expensive model for the "important" steps and ran the rest on something cheaper. Two models, two behaviours, two sets of mistakes

With 5.5 you can run the whole chain on one model. Same brain from the keyword to the published page

The cache discount is the quiet one. My setup has a template and a process file that the model re-reads before every single page. Those files are the same every time, which is exactly what the cache makes cheaper

And computer use matters because a lot of SEO work happens in back offices. WordPress, Shopify, Webflow, Search Console. When the model can click through a CMS like a human, the integration step stops being yours

Now the part nobody wants to hear

What did not change is the method. A faster, cheaper model that publishes too fast on a new site is just a site that sinks faster. Every mistake I'll show you below gets cheaper to make with 5.5, not just the good moves

-> A better model raises the ceiling. It doesn't pick your keywords for you

## The 5 levers that carry rankings (read this before prompt 1)

Every prompt in this article serves one of five levers. If you remember nothing else, remember these, in this order

1. Match the search intent. The page type Google shows for a query is the page type that can rank. If the top 10 is product pages, your 3,000-word guide is dead on arrival. If it's comparisons, your product page is. No amount of optimization fixes the wrong page type

2. The target keyword in the title. Word for word, at the start. It's the single on-page element that moves the most, and it's the one most AI-written pages get wrong because the model "improves" the phrasing into something nobody types

3. Internal links to the page. At least five, from pages on the same topic, inside the text, with the exact keyword as the anchor. It's free, it's instant, and it's the lever with the best return in all of SEO

4. The site's authority. Links from other sites to your domain. It decides which battles are winnable at all. You can't skip it, but you can start it on day one and let it run in the background

5. Links straight to the page. Deeplinks. This is what decides the competitive keywords once the four others are done

Everything else is polish. Image alt text, the heading hierarchy, the meta description, the URL shape, schema. Worth doing once the five are solid, never the headline of a piece of advice

Heading structure matters little. The meta description is secondary, it helps the click but doesn't rank you. The URL is correlation without causation. And structured data is always done, never sold as the lever: an agent adds it in seconds on every page, so do it, and then stop thinking about it

Of everything I've tested, only 10 to 20% of the actions make the difference. The 20 prompts below are those actions, in the order I run them

Here's why this matters with Opus 5.5 specifically. A strong model is a generous model. Ask it for an SEO audit and it will hand you 60 recommendations, beautifully formatted, all technically true. Fifty of them are polish. If you execute them in the order it gives them, you'll spend a month on alt texts while the title of your money page still doesn't contain its keyword

So every prompt below forces the model to rank by lever. When it proposes something, ask it which of the five it serves. If the answer is "none", it goes to the bottom of the list

-> Five levers done once and done well beat a hundred checks done every week

## Part 0: the setup (prompts 1 and 2)

Before a single keyword, two things

One, the model needs a folder. Claude always works from a folder on your machine: that's where your template, your process file and your roadmap will live. Install Claude Desktop, open the Code tab, pick Opus 5.5, and give it access to one folder for your site

Two, it needs real data. This is the step everyone skips and it's the one that decides whether the next 18 prompts are worth anything

A model with no data connection will answer every question you ask. It will give you search volumes, difficulty scores, "this keyword gets 2,400 searches a month". With total confidence. With no source

I'll come back to this in the anecdote section, because it bit me too

So connect a data source first. Search Console for your own numbers (clicks, impressions, queries, pages). A SERP and keyword provider for the outside world. In my case that's the ChatSEO MCP, which pulls Search Console, live SERPs, volumes and backlinks into Claude. Any real provider works. A guess does not

What each source answers, so you know what to connect:

- Search Console answers "what does Google already think of my site". Which queries you show for, on which pages, at which position, with how many clicks. It's 2 to 3 days late, never real time, and it's the most honest data you'll ever get because it's Google's own

- A SERP source answers "what does the battlefield look like today". Who ranks, which page types, what Google shows above the blue links. Read it live: rankings move, and a screenshot from last month is a guess

- A keyword source answers "how many people search this, roughly". Roughly is the key word. Use it to compare keywords with each other, never as a traffic promise

- A backlink source answers "how strong is each site and each page". It decides Part 1 and Part 3

How to test that the connection works before trusting it: ask Opus for your top 5 pages by clicks over the last 28 days, then open Search Console yourself and compare. Same pages, same order, same numbers? You're connected. Different? It's guessing, and everything after this is fiction

The test takes two minutes. It's the most valuable two minutes in this whole article

Then the first prompt: the context file. Opus re-reads it every session, so you only explain your business once

### Prompt 1: the context file

```
Create a file called site-context.md in this folder and fill it with me.

Ask me one question at a time, and never invent an answer:
1. The site URL and the CMS it runs on
2. What we sell, to whom, and at what price
3. Who buys: the job title or situation of the buyer, and the words THEY use
4. Our 3 to 5 main competitors (the ones buyers compare us with)
5. Our current authority: Domain Rating and number of referring domains
   (pull them from the connected data, do not estimate)
6. The pages that make money today (pull the top pages by clicks from Search Console)
7. What we must never do (claims, tone, legal limits)

When it's done, read it back to me in 10 lines and tell me what is still missing.
```

-> Line 5 is the one people skip. It decides which keywords you're allowed to chase

### Prompt 2: the rules file

The second file is your SEO rule book. Mine is one plain template file, and it has been the heart of my process for months. Short rules, two lines each, that the model applies on every page without being reminded

```
Create a file called seo-process.md in this folder. These rules apply to every
page you create or edit on this site, every time, without me asking:

- Before creating a page, check Search Console and the sitemap: if a page already
  targets this keyword, we optimize it instead of creating a new one
- One main keyword per page. The title starts with it, word for word
- Every new page gets at least 5 internal links from pages on the same topic,
  inside the text, with the page's main keyword as the anchor
- Never the same anchor for two different pages
- Add the structured data that fits the page (Article, FAQPage, Person for the author,
  Organization site-wide) and validate it
- Update the sitemap after every new page
- Never invent a number, a quote, a review or a source. If a fact is missing, ask me
- Never rank us first in a list of tools or providers
- Show me the diff before publishing anything on a page that already gets clicks

Confirm you've read it, then list the rules back to me in one line each.
```

-> Template + process file = your CMS replacement. Written once, applied forever


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.

## Separate four-layer memory contract (Nicholas Dulait, November 2, 2026)

[[nicholas-dulait]] supplies an adjacent but distinct Claude Code variant in [[seo-memory-layout-and-playbooks]] and [[seo-memory-operations-and-guardrails]]: CLAUDE.md, path-scoped rules, skills and per-repository auto memory, plus an exact setup prompt and audit. His page-refresh skill reads Search Console through [[chatseo]] MCP, compares 90 days with the previous 90, reads pages/<page>.md and matching rules, proposes query/CTR-grounded edits without touching the URL and logs decisions.md. The source does not specify Opus 5.5, the Code tab, site-context.md or seo-process.md; those remain Paul's separate interface. No MCP endpoint, hook script implementation, actual installation or independent result is supplied.

^[raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
