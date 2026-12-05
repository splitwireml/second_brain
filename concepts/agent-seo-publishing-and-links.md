---
title: "Agent SEO Publishing Safety and Link Acquisition"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, backlink, workflow, prompt-engineering, reliability]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]
---

# Agent SEO Publishing Safety and Link Acquisition

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Stage | Required evidence and stopping rule |
|---|---|
| 12: release safety | Compare new/live URL; enumerate removed/added elements, links+anchors and every new claim’s source; stop for any unrequested removal and wait for explicit publishing approval. |
| 13: internal links | Sitemap + Google `site:` search; same-topic pages prioritized by Search Console impressions; 5–8 exact-sentence/anchor edits as a table; no anchor reused for another URL; wait for approval. |
| 14: homepage authority | Fifteen free relevant links/mentions within 30 days: communities, resource pages/directories, partners/customers, podcasts/newsletters, broken links; URL, relevance and one-sentence ask; exclude link sellers, same-tool exchanges and no-real-traffic sites. |
| 15: deeplinks | Page older than 90 days at positions 4–15; top-three PAGES’ referring domains and brand/URL/exact/partial/generic anchor mixes; size inside—not beyond—the observed range; mostly natural anchors and ten traffic-verifiable relevant sites. |
| Link qualification | Real topical top-three traffic, topical proximity, dofollow, body placement, Google-findable source; homepage brand/URL, deep-page exact match a minority, precise internal anchors. |

The ranking-table deletion and stale data-provider report are author anecdotes supporting independent diffs/live-rank checks. His “bad links are ignored, not penalized” and no-disavow advice includes a Search Console manual-action exception; retain this as the author’s position, not universal guidance. Three-site exchanges, not reciprocal A↔B, and unlinked mentions/YouTube are source-described tactics. No link purchases or outreach have been performed. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## The day Claude quietly deleted my ranking tables

Story time, because this one changed how I work

Claude Code once removed the ranking tables from one of my pages. The tables that made the page worth reading, the ones people came for

No error. No alert. No "by the way". Just gone, and the job reported as done

That taught me the most important rule of working with an AI on a live site: the model is not lying, it's just confident. It can report success on a job where it also broke something next to it

And it's the same family of problem as the invented search volumes. The model fills the gaps it doesn't know about. Volumes it doesn't have, a table it didn't notice, a rank it didn't check

Here's another one from this week. A data provider told me my own page was absent on a query. I opened Google. My page was #1. The provider was simply behind

So three rules came out of that month, and they're in every prompt above

- Every number comes from a connected source, or it doesn't exist

- Every change on a page that already gets clicks shows me a diff first

- Every rank I claim, I check on the live Google page that day

-> Trust the model's work. Verify the model's report

### Prompt 12: the safety check before anything goes live

```
Before publishing, compare the new version of [URL] with the live version.

List:
1. Every element removed (text, tables, images, links, schema, CTAs)
2. Every element added
3. Every internal link added or removed, with its anchor
4. Any number, quote or claim that is new and where it comes from

If ANYTHING was removed that I did not explicitly ask you to remove, stop
and ask me. Do not publish until I say go.
```

## Part 3: links (prompts 13 to 15)

Links are where most SEO budgets go to die. People buy them first, on pages that haven't proven anything yet, from sites whose numbers were faked

Here's my order. Internal links first, because they're free and you control them. Homepage authority in parallel, from the first day. Links to a specific page last, only once it has shown potential, and only as many as the top 3 have

### Prompt 13: internal links (the cheapest lever in SEO)

At least 5 internal links to every page that matters, from pages on the same topic, inside the paragraph text. Precise anchors inside your site: the exact keyword of the target page. Never the same anchor for two different pages. Menu and footer links stay reserved for the few truly strategic pages

The fastest way to find the pages that should link: a Google search for site: glued to your domain, then your keyword in quotes. Every result is a page of yours that already talks about the subject

```
Target page: [URL], main keyword: [keyword]

1. Find every page on our site that mentions [keyword] or a close variant
   (search our sitemap and the site: operator on Google)
2. Keep the ones on the same topic, with the most impressions in Search Console
3. For the top 5 to 8, quote the exact sentence where a link fits naturally
   and turn the keyword in that sentence into the anchor
4. Check that no other page of ours already uses this anchor for a different URL

Show me the 5 to 8 edits as a table (source page, sentence, anchor). Wait for my go.
```

### Prompt 14: homepage authority, the free way

```
We have [N] referring domains. List 15 places where we can earn a real,
free, on-topic link or mention to our homepage within 30 days:

- communities and forums our buyers actually read (and the threads that rank)
- resource pages and directories in our niche that send real traffic
- partners, tools we integrate with, customers who would mention us
- podcasts and newsletters in our space that take guests
- broken links on relevant sites we could replace with our page

For each: the URL, why it is relevant, and the exact ask (one sentence).
Skip anything that sells links, link exchanges between customers of the same tool,
and any site with no real traffic on its topic.
```

Why the "same tool" exclusion: link exchanges between customers of the same tool leave a footprint. I tested one of those tools this year and stayed out of its exchange network for that reason

And one rule people refuse to believe: bad links are ignored, not penalized. No disavow file, no "toxic profile cleaning". If junk links could sink a site, any competitor could sink you for a few dollars. The one exception is a manual action in Search Console

### Prompt 15: deeplinks, sized on the top 3

When the domain gap is out of reach, the page gap usually is not. A page with 12 referring domains is catchable even when its domain has 4,000

But copy the top 3, don't outrun them. Overshooting is exactly the anomaly Google reads

```
For [keyword], where our page has been live for more than 90 days
and sits between position 4 and 15:

1. Count the referring domains pointing to each of the top 3 PAGES (not domains)
2. Show their anchor mix: brand, URL, exact keyword, partial, generic
3. Tell me how many links our page needs to land inside that range, not above it
4. Suggest an anchor plan: mostly brand, URL and natural anchors, exact match
   kept a small minority
5. Find 10 real sites with top-3 traffic on this topic that could link to this page

Do not include any site whose traffic you cannot see in the data.
```

-> Links only after on-page and internal linking are done, on a page with proven potential

### What makes a link worth having

Since every prompt in this part ends with "find real sites", here's what real means to me

A good link comes from a real site with real top-3 traffic on its topic. Topically close to you. Dofollow. In the body of the text, not a footer or a sidebar. On a page Google can actually find

And be suspicious of the numbers. Link metrics are often faked: estimated traffic and trust scores can be manufactured, and a link sold at 50 can be worth 5. Ask Opus to check what the site actually ranks for, not what its score says. A site with a high score that ranks for nothing on its own topic is a link farm with good makeup

Free beats paid, almost every time: guest posts on sites your buyers read, resource pages, communities, replacing dead links. If you exchange, do it across three sites, never A to B and B to A

On anchors: the homepage gets brand and URL anchors. A deep page pushes one business keyword, with exact-match anchors kept a small minority. Internally, the opposite: precise anchors inside, natural outside

And a mention counts even without a link. On a site, in a forum, in a YouTube video. That matters double for GEO, as you'll see next: the assistants read mentions, not just links

One last thing that saves you hours of competitive research: a competitor's deep page that collects many links shows you their real strategy. Not their blog, not their homepage. The deep page they keep pushing is the page that pays their bills


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.
