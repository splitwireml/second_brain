---
title: Model Context Protocol (MCP)
created: 2026-05-09
updated: 2026-12-26
type: concept
tags: [tools, model, ai, architecture]
sources: ["raw/articles/mcp-vs-cli-2053166970166772052.md", "raw/articles/xarticle-youre-using-claude-wrong-if-you-dont-have-these-6--2080083376976044193.md", "raw/articles/thread-j_h_h_3-2136244897992835095.md"]
related_entity: [[akshay-pachaar]]
author: [[akshay-pachaar]]
---

# Model Context Protocol (MCP)

The Model Context Protocol (MCP) is Anthropic's open protocol for connecting AI agents to external services and tools. It was the center of a major 2025 debate about how agents should call tools.

## The MCP vs CLI Debate

The debate centered on two approaches:

**MCP approach**:
- Provides typed contracts for tool interfaces
- Enables multi-tenant applications without breaking
- Problem: loads full tool schemas into context upfront (55K+ tokens for a 5-server setup)

**CLI approach**:
- Provides lazy loading — agent only loads what it needs
- Problem: no typed contracts, agents guess at outputs

## What MCP Got Right

MCP's typed contracts are valuable:
- Explicit input/output schemas
- Multi-tenant safe
- Agents get structured data, not parsed text

## What Died: Loading Everything Upfront

The real problem wasn't the protocol — it was the habit of loading every tool's full description into context at session start. This could balloon workflows to 150K+ tokens.

The fix: [[code-mode]] flips the model job — instead of calling tools through context, the model writes code that imports tools through a runtime, only paying for what it actually uses.

## Six-Tool Claude Stack (2026-07-24)

AI with Remy's article explains MCP in practical terms as the translation layer between Claude and external tools. It names six source-described integrations: [[n8n]] for workflow automation, [[nano-banana]] for image generation, [[firecrawl]] for known-URL extraction, [[perplexity]] for in-context research, [[apify]] for broad scraping, and [[playwright]] for real-browser interaction. The examples and performance claims are attributed to the article rather than independently verified. ^[raw/articles/xarticle-youre-using-claude-wrong-if-you-dont-have-these-6--2080083376976044193.md]

## MCP Today

- 300M+ MCP SDK downloads (as of early 2026, up from 100M)
- Fastest growing agent infrastructure
- MCP as a protocol survived; the "load everything upfront" pattern did not

## Related Concepts

- [[code-mode]] — the runtime pattern that fixes MCP's context-loading problem
- [[cli-vs-agent-tool-calling]] — the broader debate
- [[custom-mcp-servers]] — building custom MCP server integrations
- [[anthropic]] — MCP's creator
- [[aiwithremy]] — source author of the six-tool Claude stack

## Related
- [[akshay-pachaar]] — related entity from frontmatter; explicit cross-link

## Browser versus MCP access: TRELLIS.2 Turbo excerpt (2026-12-24)

[[john-holliman]] advertises a browser trial and use of [[trellis-2-turbo]] through “our MCP”, plus Hugging Face and Github-labelled links. This is a substantive short access-surface announcement, not a recovered implementation tutorial. The named surfaces are separate offers, not a demonstrated ordered workflow. The fifth link is unlabelled; no extra destination mapping is invented. ^[raw/articles/thread-j_h_h_3-2136244897992835095.md]

No MCP server identity, transport, endpoint, authentication, tool schema, commands, configuration, installation, input/output contract or format is supplied. Neither the earlier Claude six-tool stack nor nearby 3D engines, renderers or asset pipelines are part of this excerpt. Repository/model identity, architecture, performance, licensing and live availability remain unverified; “Turbo” alone establishes no speedup. ^[raw/articles/thread-j_h_h_3-2136244897992835095.md]

### Complete surviving post (mechanically preserved)

```text
Try it in your browser: https://t.co/7KBWIDX5ul

Use TRELLIS.2 Turbo through our MCP: https://t.co/nCLjYwxgBo

Hugging Face: https://t.co/KW4cIsk9SG

Github: https://t.co/CIaRcgV5UL
https://t.co/IXKw0R45Uq
```

The five exact source links remain unresolved. “Hugging Face” and “Github” are source labels only, not inspected hosting destinations. ^[raw/articles/thread-j_h_h_3-2136244897992835095.md]

### Exact local export boundary

> Export note: expand failure: Command '['npx', '--no-install', '@steipete/bird', 'thread', 'https://x.com/j_h_h_3/status/2136244897992835095', '--all', '--json']' timed out after 120 seconds

The timeout reports failed local thread expansion, not a TRELLIS.2 Turbo product failure. Continuation, linked artifacts and implementation details are absent locally. The saved publication timestamp is `Thu Dec 24 23:37:27 +0000 2026`; bookmark date is `2026-12-24`. ^[raw/articles/thread-j_h_h_3-2136244897992835095.md]
