---
title: "Agent SEO Opportunity Selection"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, workflow, competitor-analysis, prompt-engineering]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]
---

# Agent SEO Opportunity Selection

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Stage | Decision and handoff |
|---|---|
| 3: authority | Connected DR/referring-domain comparisons; DR under 20 = long tail, 20–40 = mid tail, above 40 = head terms; fewer than 50 referring domains triggers ten free homepage-link candidates. Missing data is `not available`, not an estimate. |
| 4: categories | Six to eight patterns, three connected-data variants each, buy/compare/learn intent, page type, 1–3 business/accessibility scores; rank business potential × accessibility × volume and exclude learn-intent priorities. |
| 5: title openings | Ten candidate queries, live top ten in buyer country/language, exact-title counts, page types and forum/Reddit top-three flag. Study the hardest variant for quality, publish easier variants first. |
| 6: existing demand | Last three months, 15 page+query pairs, positions 5–20, impressions descending; exclude edits within 90 days; current title, internal-link count and exactly one proposed change; do not edit. |
| Protect winners | Inspect queries already earning clicks; if the new intent would damage them, make a separate page and link both rather than distorting the winner. |

DR thresholds and title-count openings are author heuristics, not ranking laws. Keyword volumes are comparison estimates, not traffic promises; the source treats top-three impressions as stronger evidence. The reported 0→about 150 non-brand clicks/month in three months and sub-24-hour “consultant SEO Sanity” rank are anecdotes, not independently measured outcomes. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## Part 1: pick the battles (prompts 3 to 6)

Here's the sentence that saves the most money in SEO: a site can only win the battles its authority allows today

Not the battles you want. The battles you can win

Most SEO advice skips this and hands you a list of "high volume keywords". Then you spend three months on a page that was never going to move, because the ten sites above you have fifty times your links

So the first real job of Opus is not writing. It's choosing

### Prompt 3: the authority check

```
Using the connected backlink data, give me:
1. Our Domain Rating and our number of referring domains
2. The same two numbers for each competitor in site-context.md
3. Which keyword difficulty is realistic for us TODAY, using this rule:
   DR under 20 = long tail only, DR 20 to 40 = mid tail, DR above 40 = head terms
4. If we have fewer than 50 referring domains, say so plainly and list 10 places
   where we could get a real, on-topic, free link to the homepage this month
   (communities, directories our buyers read, partners, resource pages)

No estimates. If a number is not in the data, write "not available".
```

Why the 50 referring domains line: under about 50, almost nothing competitive is in reach. That doesn't mean you wait. You start the free homepage links right away and you do the strategy work in parallel. Both clocks run at the same time

-> Say it out loud when a keyword is out of reach. That honesty is worth more than any volume

### Prompt 4: the keyword categories

This is where most people go wrong with an AI. They ask for "keywords for my business" and get 200 lines of definitions

I don't think in keyword lists. I think in categories: one intent, one page type, many variants. "Competitor alternative". "Competitor vs competitor". "Service + city". "Service + CMS". "Tool + audience"

A category gives you a template. A template gives you ten pages that all work for the same reason

```
Read site-context.md. Propose 6 to 8 keyword CATEGORIES for this business,
not a list of keywords.

For each category give me:
- the pattern (example: "[competitor] alternative", "[service] for [CMS]")
- 3 real variants pulled from the connected keyword data, with their volumes
- the search intent (buy, compare, learn) and the page type it needs
- business potential from 1 to 3 (does someone searching this have a card in hand?)
- accessibility from 1 to 3 given our authority

Rank the categories by business potential x accessibility x volume.
Drop any category whose intent is "learn": traffic without buyers is not a priority.
```

-> Informational keywords make the Search Console curve go up and the revenue stay flat

That last line is my verdict on every SEO autopilot tool I tested this year. They all pick "what is X" keywords because they're easy to write. You get a beautiful graph and an empty Stripe

What a good category list looks like, with the patterns I use most:

- "[competitor] alternative": the searcher already knows the category, already tried a tool, and is unhappy. They are one click from switching. Low competition on most niches, because the competitor itself rarely targets it

- "[tool A] vs [tool B]": someone comparing two options is late in the buying journey. A fair comparison page (more on that in prompt 18) is one of the most quoted page types by AI assistants too

- "[service] + [city]": the local pattern. Works, but only if you really serve that city and the page says something specific about it. Fill-in-the-blank versions are exactly what the spam updates hit

- "[service] for [CMS or platform]": "SEO for Shopify", "migration to Webflow". Precise intent, often ignored by the big players

- "[tool] for [audience]": "CRM for real estate agents". The audience in the query tells you the page's whole angle

Here's the real example. When we started ChatSEO, chatseo.app had no authority. So we didn't chase "SEO tool". We took the least contested pattern: "tool A vs tool B" pages. The site went from 0 to about 150 non-brand clicks a month in three months on those pages, without a single bought backlink

150 clicks is not a headline number. But it was 150 clicks from people comparing tools, which is the moment they buy. And it was the foundation everything else was built on

One more trick from that period: brief the page on the MOST competitive keyword of the pattern (that's where the best pages live, so that's where you learn what "good" looks like), then publish on the less contested variants first. You get the quality bar of the hard keyword with the odds of the easy one

And one warning about volumes. Search volumes are estimates, sometimes wildly off. The real number is the impressions you get once you sit in the top 3. For GEO queries, volume barely matters at all: "best CRM for a 3-person agency" may show 10 searches a month in a tool and still be asked to ChatGPT every day

### Prompt 5: the title test

My favourite trick, and nobody believes me until they try it

Keyword choice outweighs everything, far more than difficulty scores. And the fastest way to spot an opening is to look at the titles in the top 10. Does any competitor have your exact keyword in its title? When none does, that's a door left open

```
For each of these keywords: [paste 10 keywords from prompt 4]

1. Pull the live top 10 Google results (same country and language as our buyers)
2. For each result, tell me if the EXACT keyword appears in its title tag
3. Count how many of the 10 have it
4. Note the page type that ranks (article, category, product, tool, list, forum)

Then rank the keywords: fewest exact-match titles first. Those are our openings.
Flag any keyword where forums or Reddit hold the top 3: that's a weak SERP.
```

When I ranked a page first on "consultant SEO Sanity" in less than 24 hours with Claude Code, this was the reason. Nobody had the keyword in their title. The battle was empty before I showed up

### Prompt 6: the quick wins in Search Console

Before creating anything new, look at what Google already almost likes

Pages sitting between positions 5 and 20 with real impressions are the cheapest traffic you'll ever get. Google already tested them. It already shows them. They need a push, not a rewrite

One warning first: the average position in Search Console lies unless you filter one exact page AND one exact query. An impression at position 85 is not a view

```
From Search Console, last 3 months, give me the 15 best quick wins:
- one row per page + query pair (always filter both, never site-wide averages)
- position between 5 and 20
- sorted by impressions, highest first
- skip any page edited in the last 90 days (it is still settling, see the rule below)

For each one: current title, whether the query is in the title, how many internal
links point to the page, and the ONE change you would make first.
Do not touch the page. Just give me the list.
```

-> Many impressions on one query for one page is the strongest signal there is. Start there

What to do with that list, in order of cost:

- The query isn't in the title? Put it there, at the start. That's often the whole fix

- Fewer than 5 internal links point to the page? Add them (prompt 13 does it for you). Free, and it takes ten minutes

- The page answers a different intent than the query? Don't twist the page. Create a new page for that query and link the two

- Everything is already right? Then it's an authority problem, and it waits for prompt 15

One rule before any edit: protect what already ranks. Before touching a page, check which queries it already gets clicks for. If optimizing it for the new query could cost you those, create a new page instead. Opus is very good at "improving" a page into something that loses its best query. The diff in prompt 12 exists for that

To get similar results for your business: [try ChatSEO free for 7 days](https://chatseo.app/?utm_source=x&utm_medium=x-article&utm_campaign=opus-guide&utm_content=paul&utm_term=en)


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.
