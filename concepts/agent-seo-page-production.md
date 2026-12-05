---
title: "Agent SEO Page Production and Human Reference Templates"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, content-strategy, workflow, prompt-engineering, collaboration]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]
---

# Agent SEO Page Production and Human Reference Templates

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Stage | Artifact and gate |
|---|---|
| 7: intent first | Read live SERP intent → five buyer questions → all People Also Ask/related searches → top-three coverage and one original contribution; save `briefs/[keyword].md`. |
| 8: secondary queries | Use connected queries of the number-one page, same intent only, plus owned high-impression/low-click queries; one secondary title keyword and 5–8 natural text/heading terms, no density targets. |
| 9: title | Five candidates: exact keyword first, colon, one intent-shaped promise, conditional current year/“best”/secondary term, under 600 pixels, emoji only last; choose one with one-line rationale. Description guidance is about 920 pixels. |
| 10: reference template | Copy source code of a liked owned page into `templates/seo-page.html`; video, named bio/profile links, TL;DR/FAQ, bold sentences, tables, real screenshots, sources/related links, real test/verdict and optional quiz; re-read `seo-process.md`. |
| 11: first page | Build one category reference by hand with review after each of six steps; missing facts stay `[ASK PAUL]`; validated schema, five sentence-level internal links, sitemap; show final page and every diff, do not publish. |

The author claims roughly 13 months of click memory, a long/last click benefit, brand-return signals and March–April 2026 quality recalibration. These remain source claims, not verified Google mechanisms. The transferable content constraint is original human value: first-party data, screenshots, tests, current evidence, named expertise and honest verdicts rather than rephrasing the top results. The release check itself is in [[agent-seo-publishing-and-links]]. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## Part 2: build the page (prompts 7 to 11)

You have your categories. You have your openings. Now one keyword becomes one page

This is the part where AI makes people lazy. They paste a keyword, get 2,000 words, publish. And the page is the eleventh copy of the ten pages already ranking

Google ranks the pages real people were satisfied with. Titles, links, schema are proxies that predict that satisfaction. So every prompt in this part asks the same question in a different way: why would a human pick THIS page over the other nine?

### What Google wants in 2026 (the filter behind prompts 7 to 11)

Google re-ranks on about 13 months of click memory. A long click helps. A quick bounce back to the results hurts. The last, longest click of a search session is the one that counts

So my order of battle for any page:

- Win the click. The title and description make a human choose you in the results. That's prompt 9

- Win the stay. The answer in the first three seconds. A TL;DR, a table, a verdict. Not three paragraphs of "in today's digital landscape"

- Earn the brand return. People searching your name later is the strongest trust signal there is. A site nobody searches by name stays fragile

- Prove a human did it. Original screenshots, first-party numbers, dated details only someone who was there has, a real named author. Never "the editorial team"

- Pick the right battle. Which is Part 1

There's also a shift happening in the results themselves, and it changes what's worth writing. Definitive answers now go to AI Overviews. Opinions, experience, reviews and current data stay in the blue links. The eleventh "what is X" article is dead work: Google answers it at the top and nobody clicks. Write where people want a human answer

That's also why some formats are worth more than ever: things an AI can't fake. Live data. Tools and calculators. Video with a real person. Verified reviews. Real events. If your page has one of those, the rest of the page gets carried by it

And a word on AI content, because I get the question every day. Google does not ban AI content. The March-April 2026 core update was a quality recalibration: it hit pages produced in series with no human value, anonymous sites, generalist sites with no topical depth, and pages that reword the top results. What protects a page: information the top 3 doesn't have, a named expert, a topical focus. Whoever typed it

### Prompt 7: read the SERP before writing a line

The SERP tells you the page type. An article on a transactional query is dead on arrival, however good it is

My order: the overall intent in the SERP, then what the searcher wants to know, then the clues Google shows by itself (the People Also Ask, the related searches), and the competitors LAST, only for what is still missing

```
Keyword: [keyword]

Read the live Google results for it and tell me, in this order:
1. The dominant intent and the page type that wins (be blunt: if it's product
   pages, an article will not rank)
2. What the searcher wants to know, in 5 bullet points
3. Every question Google shows itself (People Also Ask, related searches)
4. Only now: what the top 3 pages cover, and the ONE thing none of them has
   (a number, a test, a screenshot, a real opinion, a comparison table)

Save it as briefs/[keyword].md
```

-> Point 4 is the page. Originate one thing per page that others will have to cite

### Prompt 8: the secondary keywords (from the #1 page, not from a tool)

A page never ranks for one keyword only. The best list of secondary keywords is not in a keyword tool, it's in the page already sitting at #1

```
For the page ranking #1 on [keyword]:
1. List the other queries it ranks for (from the connected data), with volumes
2. Keep the ones with the same intent as our page
3. If our own site already has a page with impressions on related queries,
   pull its queries with many impressions and few clicks from Search Console

Give me: the 1 secondary keyword that should go in the title, and 5 to 8 that
should appear naturally in the headings or the text. No density targets.
```

### Prompt 9: the title

If you only optimize one element on the page, it's this one. The title is the one on-page element that matters most

My formula: the keyword first, word for word, then a colon, then ONE promise shaped by the intent. A count for a ranking. A proof for a provider. A scope for a guide. The current year on anything that is a ranking, a comparison or a "best". And "best" in the title whenever it fits, right after the keyword: it picks up potential GEO queries for free

Want proof the year matters? Type any "review" query into Google and look at the titles

Six of the nine results on page one for "frase review" carry 2026 in their title. On these queries the year is the entry ticket

```
Write 5 title tags for our page on [keyword].

Rules:
- Start with the exact keyword, word for word
- Then a colon, then ONE promise that fits the intent:
  a count for a list, a proof for a provider, a scope for a guide
- Add the current year if the query is a ranking, a comparison, a review or a "best"
- Add "best" right after the keyword if it fits naturally
- Include the secondary keyword from briefs/[keyword].md if it fits
- Under 600 pixels wide (not characters), an emoji only as the very last character

Then pick the one you would ship and say why in one line.
```

-> Measured in pixels, not characters. 600px for a title, about 920px for a description

### Prompt 10: the template (the step everyone skips)

Anyone can mass-produce AI pages. What ranks are pages that feel made by a human. And the only way to get that on page 1 AND page 40 is a template

My trick: I take a page I already like on my own site (design, calls to action, branding), right click, view source, copy everything, and hand it over

```
Here is the source code of a page I like: [paste]

Save it as templates/seo-page.html and use this structure for every new page.
The template must always include:
- a video at the top when we have one
- a named author with a short bio and links to their real profiles
- a TL;DR at the top and an FAQ at the bottom
- key sentences in bold (sentences, never keywords)
- tables and lists instead of walls of text
- real screenshots, never generated interfaces
- sources and a "related pages" block with internal links
- for a comparison or a review: our test method and a first-person verdict
- a quiz near the top when it makes sense (it keeps people on the page and carries the CTA)

Read seo-process.md again and confirm the template respects every rule.
```

My test for a template: would you read your own page? If the answer is "I'd skim it and go back to Google", Google sees that too. It re-ranks on months of click memory, and a quick bounce back to the results is the signal you don't want

### Prompt 11: the first page, by hand

This is the slow one, and it's on purpose

The first page of a category gets built with you in the loop. Back and forth. Up to an hour. You read every section, you fix what sounds generic, you add the thing only you know. When it's perfect, it becomes the reference every next page duplicates

```
Build the page for [keyword] from templates/seo-page.html and briefs/[keyword].md.

Step by step, and stop after each step for my review:
1. The outline: H1, sections, where the "one thing nobody has" goes
2. The title from prompt 9 and the meta description (about 920 pixels)
3. The full text, written for the reader. Ask me for every fact, number,
   screenshot or opinion you don't have. Leave [ASK PAUL] where you need me
4. The structured data, validated
5. The 5 internal links from existing pages on the same topic (list them,
   with the exact sentence where each link goes)
6. The sitemap update

Do not publish. Show me the final page and the diff of every page you touched.
```

-> One perfect page by hand first. Then the agent duplicates it. Never the other way round

To get similar results for your business: [try ChatSEO free for 7 days](https://chatseo.app/?utm_source=x&utm_medium=x-article&utm_campaign=opus-guide&utm_content=paul&utm_term=en)


^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.
