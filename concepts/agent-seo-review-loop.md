---
title: "Agent SEO Review Cadence and Execution Gates"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, geo, workflow, scheduling, prompt-engineering]
sources: [raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]
---

# Agent SEO Review Cadence and Execution Gates

## Scope and execution contract

Source: Paul Vengeons (@VengeonsP), October 17, 2026; complete local article, not independently verified. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

| Control | Source rule |
|---|---|
| Publishing pace | One page/day ceiling; his usual two/week or four including English; about one/week on new sites. Twelve/day and fill-in city losses are anecdotes, not a causal spam experiment. |
| Settling window | Optimize once then wait 90 days; source describes an about-20-day dip and clock resets on re-edits. Claimed discovery/title/canonical/core-recovery delays remain source-attributed. |
| 19: retrospective | Pages created/substantially changed 90–120 days ago; equal-length pre-change vs last-28-day windows, exact page and exact query; winning/stuck 4–15/dead; zombie older than six months with nearly no impressions across last 16 months and no target; never touch younger than two months. |
| 20: Monday | Compare 28 vs prior 28 days per page, top-ten opportunities, buy/compare unserved demand, under-90-day trend only, private ChatGPT/Claude/Gemini checks; maximum five impact-ranked tasks, save `weekly/[date].md`. |
| Manual GEO | Three to five real questions weekly in private sessions, citation log in a file; Bing Webmaster Tools → AI Performance for the claimed AI search data; no visibility-score replacement evidence supplied. |
| Memory and acceptance | One page per conversation, template/process/roadmap carry memory; pass every part’s explicit check before proceeding, then follow the literal Monday–Friday/next-week/recurring plan below. |

The source does not supply scheduling configuration, a citation-log schema, actual tracking logs, control groups or guaranteed ranking dates. ChatSEO is explicitly limited: no whole-site crawling yet and no buying links. The raw article is the full local text, not an unavailable continuation. Its final malformed link-label/trailing `e` is preserved below rather than repaired; malformed `external_urls` metadata stays raw-only. ^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Complete source-specific library section — mechanically preserved

The following source text, including every prompt and quoted example, is retained literally. Claims and instructions belong to the source; none were executed.

## Part 5: keep the machine honest (prompts 19 and 20)

The last two prompts are the ones that keep everything above from turning into the thing Google's spam policies were written for

Three hard rules first

The pace. One page a day is the ceiling. My own pace is about two a week, four with the English versions. On a new site, about one a week. 5 to 10 pages a day on a site with no brand behind it looks built to game the algorithm, and the vast majority of those pages never get indexed. I learned it the expensive way: I've published 12 pages in one day before, and I lost impressions on my fill-in-the-blank city pages after the March spam update. I don't do that anymore

The wait. After a real change, Google holds a page in a transition of roughly 90 days: a dip of about 20 days, then a slow move to its final position. Re-editing during that window restarts the clock and looks like manipulation. So: optimize once, optimize well, wait three months, then judge

The brand. A site with no About page, no legal page, no named author and no Organization data is sorted with the junk. That whole floor takes about 20 minutes with an agent. There's no excuse to skip it

### Time, said honestly

Here are the delays that keep people from panicking at the wrong moment. Google's own numbers, from Gary Illyes at Search Central Live this October: a new URL is discovered in about 20 hours, a title change shows in one to two days, a canonical change takes one to three weeks, a recovery after a core update takes three to six months

And for a page's final position, my rule stays three months

Past the slowest delay, stop waiting and diagnose. Before it, don't touch anything. Most "SEO doesn't work for me" stories I hear are pages edited every week for two months, each edit resetting the clock

This is where Opus 5.5 needs a leash. It's fast, it's tireless, and if you ask it every day "how can we improve this page", it will find something every day. The answer you want most days is "nothing, it's in its 90 days, work on the next keyword". Write that into your process file and the model will start saying it to you

### Prompt 19: the 90-day review

```
List every page we created or substantially changed between 90 and 120 days ago.

For each page:
1. Clicks and impressions before the change vs the last 28 days
   (exact page filter, same number of days on both sides)
2. Its main keyword's position, read on the exact page + exact query filter
3. Verdict: winning (leave it alone), stuck in positions 4 to 15 (candidate for
   internal links, then deeplinks from prompt 15), or dead (no impressions)

Also list zombie pages: older than 6 months, almost no impressions over the
last 16 months, no target keyword. For each: re-optimize if it has potential,
delete if not. Never touch a page younger than 2 months.
```

### Prompt 20: the Monday loop

This is the one I'd keep if I could only keep one. It turns everything above into a routine instead of a project

The trick: don't ask for a report. A report gets read once and forgotten. Ask for a to-do list

```
Every Monday, run this and give me a to-do list, never an analysis:

1. Compare the last 28 days with the 28 days before, page by page (Search Console)
2. Pages that entered the top 10 on a query with real impressions: one concrete
   action to push them toward the top 3 (title, internal links, a missing section)
3. Queries with growing impressions where we have NO page: propose the page
   (only if its intent is buy or compare)
4. Any page changed in the last 90 days: do not touch, just report its trend
5. GEO: remind me to ask our 3 to 5 evaluation questions in a private session
   of ChatGPT, Claude and Gemini, and log who gets cited
6. Maximum 5 tasks. Ranked by expected business impact

Save it as weekly/[date].md
```

Point 5 is how I track GEO. By hand. 3 to 5 real prompts a week in private sessions, logged in a file. The paid GEO visibility scores test prompts nobody types, and on a small budget they're the worst option there is: expensive and biased. If you need it every week, build yourself a small internal tool with Claude. And open the AI Performance report in Bing Webmaster Tools: it's free and it shows the searches the AI actually types before quoting you. That's the only real GEO data I know of

-> A routine beats a strategy you'll forget by Thursday

## How to know each part worked

A prompt that runs is not a prompt that worked. Here's the check I do after each part, before moving to the next one

After Part 0 (setup): the two-minute test. Your top 5 pages by clicks from Opus match your top 5 in Search Console. Your context file has a real DR and a real number of referring domains, not "approximately". Your process file exists and Opus can recite it

After Part 1 (battles): you have ONE category and ONE first keyword, not forty. The keyword has buying intent (would someone typing it have a card in hand?), it's inside your authority range, and fewer than half of the top 10 have it in their title. If you can't say in one sentence why you can win it, you picked the wrong one

After Part 2 (the page): open your page next to the #1 result. Is there one thing on yours that theirs doesn't have? A number, a test, a screenshot, a real verdict. Would you read your own page to the end? Does the title start with the keyword? Did the diff show nothing removed that you didn't ask for?

After Part 3 (links): five internal links point to the new page, from pages on the same topic, in the text, with the right anchor. Your free homepage links are started, not planned. You have NOT bought a link to a page that is less than 90 days old

After Part 4 (GEO): you have a list of 5 to 10 evaluation questions, and for each one you know who ranks on the searches behind it. You've completed at least one review platform profile and posted at least one useful comment in a thread that ranks, under your real name

After Part 5 (the routine): prompt 20 runs on Monday and gives you five tasks, not a report. And you have a calendar reminder 90 days after each page goes live

If one check fails, don't move on. The parts stack. A great page on a battle you can't win is wasted. Great links to a page with the wrong intent are wasted. GEO without rankings underneath is wasted

One more thing about the order. It's tempting to jump straight to Part 4, because GEO is what everyone talks about this year. Don't. I've watched people spend weeks chasing ChatGPT citations for a site that didn't rank on a single query of its category. The assistant searched, found nothing of theirs, and quoted the competitor who did the boring work. Parts 1 to 3 ARE the GEO work. Part 4 only points them at the right questions

## The 5 mistakes everyone makes with Opus 5.5

I've watched a lot of people start with 5.5 these last weeks. The same five mistakes, every time

- Publishing 20 pages a day because it's cheaper now. The number one spam signal on a new site. The cost of a page went down. The cost of a bad page did not

- Skipping the template. Your pages then look like every other AI page, because they are

- Letting it guess the data. Without a connection to Search Console and a real keyword source, it invents volumes and intents. Confidently

- One giant conversation for everything. One page per conversation. The template, the process file and the roadmap carry the memory between them, not a 400-message thread

- Believing the model replaces the method. It executes faster. It doesn't choose your battles

Notice that four of the five get WORSE when the model gets better. That's the trap of every new release. When a page costs almost nothing, the temptation is to make more of them. When the model writes beautifully, the temptation is to stop reading what it writes. When it answers instantly, the temptation is to stop checking where the answer came from

A cheaper model is a reason to spend the saved time on the parts only you can do: choosing the battle, adding the one thing nobody else has, and saying no to the page that shouldn't exist

So here's how I use the savings. The money goes back into data, so the model never guesses. The time goes into the first page of each category, the one I build by hand. And the speed goes into the Monday loop, which now takes me minutes instead of an afternoon. Same method, applied more often, with fewer shortcuts. That's the whole upgrade

## What this does not prove

Let me be straight about the limits of this, because the rest only counts if this part is honest

- This is my process and the experience of the people I work with. Not a controlled study. A handful of sites, real results, no control group

- The launch numbers on Opus 5.5 (the price, the cache, the speed, the computer use score) are Anthropic's, from their announcement. My point is what they change in an SEO workflow, not the benchmarks themselves

- The DR thresholds are rules of thumb that work in practice, not laws. A brilliant page on a DR 15 site can beat a lazy one on a DR 45 site. Rarely

- GEO moves fast. What the assistants cite today may shift. The part that hasn't moved in years is underneath: rank on Google and the citations follow

- None of this is a promise of a position or a date. SEO is probabilities. These 20 prompts raise yours, they don't guarantee anything

- And ChatSEO doesn't do all of this by itself either. It checks pages, reads your Search Console, the SERPs, the volumes and the backlinks. It doesn't buy links and it doesn't crawl a whole site yet. Some of the 20 steps stay yours

## What I would do this week

If you start today, in this order:

- Monday: install Opus 5.5 in Claude Desktop with one folder for your site, connect Search Console and a real SEO data source, run prompts 1 and 2

- Tuesday: run prompt 3. If you're under 50 referring domains, start 3 of the free links from prompt 14 today, not later

- Wednesday: prompts 4 and 5. Pick ONE keyword category and ONE keyword where nobody has it in their title

- Thursday: prompt 6. Fix the title and add internal links on your top 3 quick wins. Then don't touch them for 90 days

- Friday: prompts 7 to 12 on your chosen keyword. One page. By hand. Perfect

- Next week: prompt 16, your 10 evaluation questions, and your first manual check in ChatGPT

- Every Monday after that: prompt 20

That's it. No 50-page plan. One battle you can win, one perfect page, one routine

Most people will read this, bookmark it, and run prompt 4 with no data connected. Don't be most people

Thanks for reading!

🎁 If you want to hire your first AI SEO employee (7 days for free),[ click her](https://chatseo.app/?utm_source=x&utm_medium=x-article&utm_campaign=opus-guide&utm_content=paul&utm_term=en)e

^[raw/articles/xarticle-top-20-opus-55-prompts-for-seo-geo-the-only-stack--2111449839242248310.md]

## Related

- [[seo]] — shared SEO hub and full workflow map.
- [[paul-vengeons]] — author and evidence boundary.
- [[chatseo]] — the source’s connected-data product, not a universal agent runtime.
- [[llm-seo]] — citation-audit cluster.
