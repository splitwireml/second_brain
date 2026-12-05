---
title: "Agent SEO Evaluation Queries and Citation Outreach"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, geo, ai-search, workflow, prompt-engineering]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]
---

# Agent SEO Evaluation Queries and Citation Outreach

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Stage | Mapping and output |
|---|---|
| 16: evaluation map | Ten buyer questions; 3–5 inferred assistant searches per question, live top-five results, own presence and owned/competitor/third-party classification; choose owned-page wins versus external-placement work. General scope is 5–10 questions. |
| 17: earned placements | Identify publisher/ownership and listing position, honest profile/exchange/test/correction route, three-line no-flattery message; ranking Reddit/forum threads get one useful disclosed real-account comment. |
| 18: comparison | `templates/seo-page.html`; three-line buyer-fit verdict, checkable table with linked public pricing/features today, literal “where [competitor] is better” section, first-person real-screenshot test, omit unverifiable facts. |
| Separate surfaces | Review platforms, Google Business Profile for local, Trustpilot for SaaS, Reddit/forums, YouTube; video/Short/embedded-page distribution and local service+city pages are source-specific extensions. |

The source calls GEO SEO plus an evaluation-query map and says roughly one action in ten is GEO. It does not establish that all assistants retrieve from Google identically; the searches an assistant “would run” are a proposed map, not measured query logs. It argues against self-ranking first, llms.txt, excessive schema/chunking, paid visibility scores and blocking AI crawlers. Its 29–49% visibility-loss/69% rival-recommendation figures and customer revenue/traffic figures remain unverified source claims. No adjacent Cowork or Grok interface is implied. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## Part 4: GEO, getting quoted by AI assistants (prompts 16 to 18)

Now the part everyone is asking me about

Here's the whole of GEO in one sentence: there is no GEO without SEO. When ChatGPT, Claude, Gemini or Perplexity doesn't know the answer, it searches. It turns the question into Google-style searches, reads what ranks, and quotes it

Google even said it in its own guide to AI features this year: the AI answers run on the classic index, through query fan-out. So GEO is SEO with one extra map

In a campaign, roughly one action in ten is GEO. The other nine are SEO

What changes is WHICH queries you care about. The AI gets asked evaluation questions: "best X for Y in 2026", "X review", "alternative to X", "X vs Y", "how much does X cost". Those are the ones where being quoted means being bought

And here's the uncomfortable truth about those queries: most AI recommendations come from third-party pages, not from the brand's own site

Look at what Google's own AI answer quotes for a simple review query

Trustpilot. Reddit. Forums. Other people talking about the product. That's where the AI reads what to say about you

We see the result of this on a ChatSEO customer, an e-commerce shop that runs on ChatSEO and Claude since April: revenue x3 in six months, from about 40 to more than 200 Google clicks a day, and over the last 28 days, 4,804 visits from ChatGPT and co against 4,876 from Google. Almost as much traffic from AI assistants as from Google. And they never did "GEO" as a separate project. They did SEO, and the citations followed

### Prompt 16: the evaluation queries map

```
List the 10 questions our buyers are most likely to ask an AI assistant
before buying what we sell. Only evaluation questions:
"best [category] for [audience] 2026", "[competitor] review", "alternative to
[competitor]", "[us] vs [competitor]", "how much does [category] cost".

For each question:
1. The 3 to 5 Google searches an assistant would run to answer it
2. Who ranks top 5 on Google for each of those searches today (live data)
3. Whether we appear, and where
4. Whether the ranking pages are OURS, a competitor's, or a third party's
   (list, review platform, forum, media)

Then tell me: which of these 10 questions can we win with our own site,
and which ones only through third-party pages.
```

Keep it to 5 or 10 questions per site. Past 10, the work becomes unmanageable and you start optimizing for questions nobody types

### Prompt 17: get into OTHER people's lists

This is where I changed my mind this year, and I'll be honest about it

For a long time I taught people to put themselves first in their own "best tools" lists. It worked. Then the AIs caught on. They now quote the 2nd and 3rd entries of a list rather than its author. ChatSEO's own GEO playbook tracks it: since January 2026, sites that ranked themselves first across many "best" pages lost 29 to 49% of their Google visibility, and AI answers citing such a list recommended a rival 69% of the time

So I had Claude remove my own rankings from my site. Now the rule is simple: rank by truth on your site, never put yourself first, and get into OTHER people's lists. Your brand sells itself on "[you] vs [competitor]" and "alternatives to [competitor]" pages

```
For each third-party page from prompt 16 that ranks on our evaluation queries:

1. Who owns it (media, blog, affiliate, another tool, a review platform)
2. Whether we are listed, and where
3. The easiest honest way in: a review platform profile to complete,
   an exchange (a place in our honest list against a place in theirs),
   a product test we can offer, a correction of outdated info
4. A 3-line first message I could send, in my own voice, no flattery

Also list the Reddit and forum threads that rank on these queries, and for each,
one genuinely useful comment I could post with my real account, saying who I am.
```

Rankings published by others, obtained by exchange. Review platforms, Google Business Profile for local, Trustpilot for SaaS. Reddit threads. YouTube. That's e-reputation, and it's the cheapest cheat code of the year for SEO and GEO at the same time

### Prompt 18: the honest comparison page

```
Write our comparison page for "[us] vs [competitor]" from templates/seo-page.html.

Rules:
- Start with a 3-line verdict: who should pick us, who should pick them
- A comparison table with only checkable facts (price from their public
  pricing page today, features they list themselves). Link every source
- One section titled "where [competitor] is better", and mean it
- Our own test, in first person, with real screenshots
- Never invent a feature, a price or a limit of theirs. If you cannot verify it, leave it out

AIs quote pages that sound fair. Saying where the other side wins is what makes
every other line believable.
```

-> The page that admits where the rival wins is the page that gets quoted

### What GEO is NOT (save yourself the money)

Every week someone sells a new GEO trick. Here's what I don't do, and why

- llms.txt. In my word: bullshit. The assistants run on the classic index. A text file at the root of your site doesn't put you in an answer

- Content chunking and schema obsession. AIs do quote passages, not pages: a direct answer, a numbered ranking, a table of checkable facts. So write those. But re-cutting every page into "AI-friendly chunks" or stacking schema types is not the lever

- Paid visibility scores. They test prompts nobody types. More on that in prompt 20

- Blocking AI crawlers. If you want to be cited, let them read you

And two things that ARE underrated:

- YouTube. One video can hold three rankings: a horizontal video with the keyword in its title, a Short with the same title, and a page with the video on top. On the same query, that's Google (AI Overview included), YouTube and TikTok. And "review" queries, the most commercial ones because the searcher has the card in hand, are barely contested on YouTube

- Local. If you have a physical business, the Google Business Profile is the asset. Claimed, complete (category, hours, phone, site), reviews answered, negative ones first. A profile targets one or two keywords, so the rest is won with local pages on your site, one per service and city you actually serve. And reviews that name the service are the differentiator, for Google and for the assistants

-> Rank on Google, earn mentions on other people's pages, and let the citations follow


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.
