---
title: Anatomy
created: 2026-12-05
updated: 2026-12-05
type: entity
tags: [tools, skill, claude-code, open-source, html, education]
sources: [raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]
---

# Anatomy

**anatomy**, by **wheresryan22**, is the free Claude Code skill described in [[elvar-official]]'s October 18, 2026 article. It turns a question into a recognisable machine with step buttons, a cutaway, model-driven numbers and a one-line explanation, delivered as **one standalone HTML page** for a laptop/tablet browser. The source calls it **MIT licence**, **free**, **no dependencies**, with **8 example machines inside**; these are archived source claims, not a repository or licence audit. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Source-described prerequisites and setup

The article requires **Claude Code on any Claude plan that includes it**, **Node.js 22.20 or newer** because the skill installer asks for it, and **Google Chrome** for the skill's headless self-check. **ffmpeg** and **Python 3** are only for the final video; the author says Claude Code installs both if asked. The source's “no dependencies” claim does not erase these separately listed prerequisites. No model/version is named for Claude beyond the Claude Code runtime. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

Install with the exact command below, then open Claude Code and type `/anatomy`. If there is **no npm**, the article offers the second command as a direct clone into the skills folder. These commands are mechanically preserved, **not executed**. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

```text
npx skills add wheresryan22/anatomy -g -a claude-code
```

```text
git clone https://github.com/wheresryan22/anatomy.git ~/.claude/skills/anatomy
```

The source names `https://github.com/wheresryan22/anatomy.git` and ends with **visual-learning.app**, where Elvar says all **12** machines he has built are free. The skill's **8 bundled examples** and Elvar's **12 built figures** are distinct claims. Neither destination was fetched, installed or tested. The full authoring, validation, deterministic recording, audio, parallel-build and publishing contracts are in [[model-driven-interactive-explanations]]. ^[raw/articles/xarticle-how-i-turn-any-question-into-a-machine-you-can-run-2111831136171151589.md]

## Relationships

- [[skill-based-agent-architecture]] — reusable procedure with explicit artifact and validation requirements.
- [[html-as-agent-output-format]] — browser-native interactive output, not an OpenUI component/protocol implementation.
- [[elvar-official]] — article author; not identified as the skill's developer.
