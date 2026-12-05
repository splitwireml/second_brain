---
title: "SEO Memory Operations and Guardrails"
created: 2026-12-05
updated: 2026-12-05
type: concept
tags: [seo, memory, knowledge-management, workflow, security, claude-code]
sources: [raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
---

# SEO Memory Operations and Guardrails

Nicholas Dulait's November 2, 2026 source describes auto-memory feedback, a reported truncation incident, tool blocking, a one-prompt setup, load/compaction order and recurring audits. All text below is mechanically retained, including the full setup prompt and literal offer destination; its claims are not independently verified.

The hook is a proposed enforcement boundary rather than a memory instruction: the JSON matcher and exit-code contract are supplied, but protect.sh's implementation is not. Its Chrome lock and robots.txt test are author reports, not tests run during ingestion. The source's 213-line/32.5KB index and 52-line loss are retained as reported; no missing truncation arithmetic or selection policy is inferred.

Related: [[seo-memory-layout-and-playbooks]], [[seo]], [[knowledge-management]], [[nicholas-dulait]] and [[chatseo]]. This supplement does not inherit prior Paul/Grok/Cowork setup or claim autonomous scheduled jobs from the uninspected embedded next-step tweet. The malformed metadata URL remains only in raw; the valid Markdown body destination is preserved exactly, including its surrounding typo.

## Complete operational source sections — literal, not executed

# Layer 4: Auto Memory, the Brain That Writes Itself

This is the layer most SEO setups miss, and the one that hurts most to miss.

Think of every time you corrected Claude on your site and it said "got it." Without auto memory, "got it" lasted until the session closed.

Claude Code keeps auto memory: notes Claude writes itself from your corrections and preferences. It loads every session, it's per repository, and it's plain Markdown you can read, edit or delete.

How to feed it:

- Say "remember that we never target India". Claude saves it to auto memory.

- Say "add this to CLAUDE.md". It goes into your map instead.

- Run /memory. See every memory file, toggle auto memory, open the folder.

Rule of thumb: you write the map, Claude writes the diary.

Ours has 171 files today. 63 of them are corrections, things like "never invent a number" and "every link carries our tracking tags."

## Where it broke on us

Here is the part nobody warns you about.

Auto memory loads the first 200 lines or 25KB of its index, whichever comes first. Our index grew to 213 lines and 32.5KB.

-> 52 lines were silently cut. Every session. The oldest notes, about playbooks we had already shipped, simply stopped existing for Claude.

No error. The only trace is a warning line appended to the loaded index, which no human reads.

The rule I took from it: keep every index entry to one line, put the detail in the topic file, and check the index size once a month.

## The "never" that actually holds

Our one real "never" is a PreToolUse hook: several Claude sessions share one Chrome, and the hook lets only one drive it at a time. It doesn't ask Claude to behave. It blocks the call.

For an SEO site, the same pattern protects robots.txt. In .claude/settings.json:

```
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": ".claude/hooks/protect.sh" }]
    }]
  }
}
```

And .claude/hooks/protect.sh exits with code 2 (blocked) when the file path contains robots.txt. We tested it: Claude tried to overwrite robots.txt, the hook blocked the write, and the file stayed untouched.

# The One-Prompt Setup

Too lazy to build it by hand? Open Claude Code in an empty folder and paste this:

```
Set up an SEO second brain for my site in this folder, following the Claude Code memory docs:

1. Create folders: strategy/, keywords/, pages/, briefs/, reports/.
2. Create CLAUDE.md under 200 lines: what the site sells, who the reader is,
   the money pages (never change their URLs), where things live, and
   "ask for Search Console data before giving an opinion, quote the file
   you used, say so if no file covers it". One HTML comment at the top for humans.
3. Create .claude/rules/pages.md with paths: "pages/**"
   (never change a URL with clicks in the last 90 days, one target query
   per page, log every edit in decisions.md).
4. Create .claude/rules/briefs.md with paths: "briefs/**"
   (start from the top 10 results, say what the page adds, never invent a statistic).
5. Create .claude/skills/page-refresh/SKILL.md with name and description
   frontmatter: compare 90 days vs the previous 90 in Search Console,
   list lost queries and zero-click impressions, propose edits, never touch the URL,
   log the change.
6. Create decisions.md and strategy/now.md, and import @strategy/now.md from CLAUDE.md.
7. Create CLAUDE.local.md for my private notes and add it to .gitignore.

Then ask me 5 questions about my site to fill CLAUDE.md. Don't invent anything.
```

Then run /context and check that CLAUDE.md shows up under "Memory files".

# How Claude Actually Loads All This

Knowing the load order is what separates an SEO brain from a junk drawer.

1. At launch: every CLAUDE.md and CLAUDE.local.md from your folder and every folder above it. Files are concatenated, not overridden.

2. Also at launch: rules without paths, plus your auto memory index.

3. On demand: a CLAUDE.md inside a subfolder, and path-scoped rules, load the first time Claude touches a matching file.

4. After /compact: your root CLAUDE.md is re-read from disk. Rules you only typed in chat are gone. That "never change the URL" you explained an hour ago? Compacted away.

If it matters for your rankings, write it down.

# The 5 Commands That Keep It Healthy

1. /init: drafts a starter CLAUDE.md.

2. /memory: lists and opens every memory file, toggles auto memory.

3. /context: shows what actually loaded, under "Memory files".

4. /doctor prompt-audit: finds outdated or contradicting instructions and changes nothing until you ask Claude to apply its proposed edits (Claude Code v2.1.283 or later).

5. "remember …": saves a preference straight into auto memory.

Run /context once after setup. If a file isn't listed, Claude can't see it.

# Common Pitfalls

- A huge CLAUDE.md. Less adherence, more context burned. -> Under 200 lines, the rest in rules and skills.

- Your whole keyword list imported with @. Imports load every time. -> Keep clusters in keywords/ and let Claude read the one it needs.

- Two files that disagree on a page's target query. Claude "may pick one arbitrarily." -> One page, one file, one query.

- "Never noindex X" written in CLAUDE.md. It's context, not enforcement. -> PreToolUse hook.

- An SEO rule typed only in chat. Gone after /compact. -> Write it in CLAUDE.md or a rule.

- An auto memory index past 200 lines. The tail silently disappears. -> One line per entry.

None of this replaces the data. The brain keeps your decisions, Search Console keeps the score.

# The 60-Second Audit: How Much SEO Are You Losing Right Now?

Don't build anything yet. Open your site's folder and answer five questions. Every "no" leaks out of every session you run.

1. Does Claude even see your CLAUDE.md? Run /context. Not under "Memory files"? Then none of your SEO rules has ever reached Claude.

2. Is it under 200 lines? If not, you pay every session for a map Claude follows worse.

3. Is your auto memory on, and under 200 lines? Run /memory. Empty means every correction is gone. Too long means the oldest ones are.

4. Where does your most important "never" live? If it's a sentence, it's a wish. A hook is the only version that can't be ignored.

5. Does each money page have one file and one target query? If two files disagree, you'll never know which one Claude picked.

Three or more "no"? You don't have an SEO brain. You have a notes folder Claude glances at.

# Where This Is Overkill

One honest caveat before you build.

This is our setup on one company's sites. A sample of one, and I'd rather say it than read it in the replies.

We also started with an unfair advantage: Paul, my co-founder, runs an SEO YouTube channel, so our rules were good before they were written down.

If you touch your site once a month, a 30-line CLAUDE.md is enough. The four layers pay off when Claude works on the site every day.

What generalises is the placement rule. What doesn't is our exact files, so write yours from your own corrections.

# Two Versions of Tomorrow Morning

Without it: you open a new session. Claude doesn't know your money pages, your target queries, or your "never touch that URL." You type the same three paragraphs as yesterday, and it makes the mistake you corrected last week.

With it: you type "refresh /pricing." Claude already knows the page, the rules that apply to it, and every correction you ever made. Nothing you taught it is lost.

Same Claude, same price per token. The only difference is the 10 minutes you spend tonight.

Paste the One-Prompt Setup before you close this tab, then:

1. Run the audit and reply with your number of "no".

2. Bookmark this, and run the audit again in a month.

3. Read the next step, where the brain starts running jobs on its own:

[Embedded Tweet: https://x.com/i/status/2108212094214529135]

Thanks for reading!

🎁 If you want to hire your first AI SEO employee (for free) you can[ click her](https://chatseo.app/?utm_source=x&utm_medium=x-article&utm_campaign=claude-seo-second-brain&utm_content=nicho&utm_term=en)e

^[raw/articles/xarticle-claude-seo-second-brain-the-complete-guide-2117194945668714566.md]
