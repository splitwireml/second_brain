---
title: Generative UI
created: 2026-06-11
updated: 2026-12-05
type: concept
tags: [ui-design, agentic-ai, web-development, mcp, tools]
sources: [raw/articles/xarticle-generative-ui-is-the-new-frontend-2062220865643982875.md, raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]
related_entity: [[shubham-saboo]]
---

# Generative UI

Generative UI is the pattern where an agent stops merely describing an interface and starts producing the interface itself at runtime. In this framing, the frontend becomes partly agent-authored rather than fully pre-shipped. ^[raw/articles/xarticle-generative-ui-is-the-new-frontend-2062220865643982875.md]

## Protocol stack

The earlier Shubham Saboo source distinguishes three adjacent protocols:
- **MCP** connects agents to tools
- **A2A** connects agents to other agents
- **AG-UI** connects agents to users via a streaming UI layer

On top of AG-UI, **A2UI** carries agent-emitted UI schemas, while MCP apps expose richer application surfaces the agent can directly drive. ^[raw/articles/xarticle-generative-ui-is-the-new-frontend-2062220865643982875.md]

## Three implementation patterns

1. **Controlled** — the frontend pre-builds components and the agent selects among them
2. **Declarative** — the agent emits a schema (A2UI) and the app maps it to components
3. **Open-ended** — the agent emits raw HTML or drives an MCP app sandbox directly ^[raw/articles/xarticle-generative-ui-is-the-new-frontend-2062220865643982875.md]

## Strategic tradeoff

The article's practical argument is that teams usually think they are choosing a design style when they are actually choosing an architectural control surface. Controlled systems maximize design consistency, declarative systems maximize extensibility, and open-ended systems maximize flexibility at the cost of stronger sandbox and runtime concerns. ^[raw/articles/xarticle-generative-ui-is-the-new-frontend-2062220865643982875.md]

## Related

- [[shubham-saboo]]
- [[model-context-protocol]]
- [[agentic-workflow]]

## Machina's controlled-component OpenUI recipe (2026-10-17)

This section records **Machina (@EXM7777)'s sponsored local X Article**, “Generative UI 101: How to build live interfaces with Opus 5.5.” All capability, popularity, release, model-availability and reliability statements below are **source claims**, not current verification or an executed installation. The source closes by thanking OpenUI for sponsorship. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Interface contract and product rationale

Machina contrasts advanced users running **Claude Code inside a terminal**—black screen, white text, no buttons; type → agent works → read result—with the larger audience's desire to see, click and decide. His hotel example researches prices and reviews but leaves the user with a text-heavy decision. He describes **ChatGPT Intelligent UI** as newly providing a San Francisco map, photos and editable itinerary inside ChatGPT, with that interface confined to ChatGPT. This is the source's product/release framing, not an independently checked limitation of other apps. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

The source defines generative UI as the AI deciding what an answer looks like and the screen building around it: a budget becomes a chart; three-tool comparison becomes a comparison table; a plan becomes a tickable list. **OpenUI** is described as an open-source framework for real **cards, charts, forms, maps and tables** in AI apps and agents. The app developer chooses the available pieces (**card, chart, map, button**); the model chooses which pieces to use and their arrangement; OpenUI draws them **while the answer is still coming in**. The model does **not write website code** in this recipe. The bounded component box is intended to retain the product's own components and design and prevent changes outside that box; the article does not establish this claim as a tested security guarantee. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

**Wiki synthesis:** this is the **controlled** pattern above, not evidence that the example uses the earlier source's **AG-UI**, **A2UI**, **A2A** or **MCP apps**. This article supplies no wire protocol, emitted-schema example, component-registration API, state serialization/persistence contract, action-dispatch interface or sandbox implementation. Those earlier protocol distinctions remain separately attributed. The visible state claim is limited to interactive controls, editable/checkable outputs and slider-driven chart updates described here. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Prerequisites, model boundary and setup handoff

The source lists **Node.js 24**, **pnpm**, the **OpenUI CLI** (run by one command rather than separately installed), and **one OpenRouter key**. It presents [[openrouter]] as one account/key for almost every AI model; swapping the called model avoids signing up with five providers. The app runs on the user's computer and models answer through OpenRouter: **no big GPU or local model is required** in this route. The source's browser-only preview is `openui.com/compare`. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

The ready-made **Open Intelligent UI** example is described as OpenUI's open-source take on ChatGPT's newly shipped experience, **independent and not affiliated with OpenAI**. The source says the CLI creates the project, installs everything and starts the app, with downloads accounting for most of the wait; nothing needs cloning or hand-wiring. Leaving out `--example` instead opens a choice list that includes Open Intelligent UI. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

The ordered local workflow is: run the example-creation command below → let the CLI create/install/start → **stop with `ctrl+c`** → open **`.env` in the new folder** → point it to OpenRouter using these three settings → **`npm run dev`** → browser **`localhost:3000`** → ask for a day in **San Francisco**. A visible **map** is the author's smoke-test completion criterion. The interface, components and design are said to remain unchanged when models are swapped. No source command was executed during ingestion. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

| Setting | Source-described value or role |
|---|---|
| `LLM_BASE_URL` | The OpenRouter address; **the literal endpoint value is not supplied**. |
| `LLM_API_KEY` | The user's OpenRouter key; no secret value is included. |
| `LLM_MODEL` | The chosen model, example **`anthropic/claude-opus-5.5`**. |

The source names `.env` but provides no complete environment-file snippet, folder name, API request body, authentication implementation or dependency lockfile. Do not fill those gaps from a newer CLI or adjacent tutorial. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Direct versus hosted rendering/error boundary

**OpenUI's own hosted service**, according to Machina, checks model answers and fixes small mistakes **before display**. **Direct OpenRouter** skips that step: what the model writes is what the user sees, **mistakes included**. He intentionally uses the direct route to expose model behavior. The optional `generate-api-key` command below is said to write an **OpenUI key into `.env`** and set up that safety net. The article does not give the generated variable name, repair algorithm or complete hosted-routing configuration; do not equate the two paths' reliability. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Test-only additions and data/state controls

Machina says he had **Claude Code** add: **a model picker in the header** to switch without editing `.env`; **a compare page** sending the same prompt to **two models at once**; and **test-prompt buttons** to avoid typing on camera. He states these do not change model output or how OpenUI draws it, only which model is called. He separately asked Claude Code to add **refunds to the demo store data**, because stock orders had none while the dashboard task required them. Keep that data-fixture change distinct from the model-routing/UI additions. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

The described handoff is user/test-prompt button → selected model(s) through OpenRouter → model's component selection/arrangement → streamed OpenUI rendering → visible controls/results. The article supplies neither that application's code nor the data schema, event handlers, synchronization mechanism, refund-generation logic or compare-page implementation. Slider/chart behavior is a demonstrated claim, not proof of a general bidirectional state protocol. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Source model roster and runs

The article says it works with **any model, open or closed**, and reports these six named choices (names and weight-status claims retained literally): ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

| Source model name | Source affiliation/status |
|---|---|
| **Claude Opus 5.5** | Main model and title model. |
| **Gemini 4 Argon** | Google. |
| **Muse Wonder** | Meta. |
| **Qwen3.8 Max** | Qwen. |
| **GLM 5.3** | Z.ai; source calls it an **open-weights model**. |
| **Kimi K3** | Moonshot; source says **also open weights**. |

Machina says he ran **every prompt several times on every model**, **without editing a single answer**. The visible local export narrates three runs; it does **not** include the full literal test prompts, answer dumps, embedded screenshots/videos, sample sizes, scoring rules, latency/cost results or per-model failure counts. The text's empty “today we're building this” and comparison/demo lead-ins are not recovered visual evidence. No missing prompt or output is reconstructed. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

| Run | Models and input task | Output/assessment actually described |
|---|---|---|
| **run 1: a road trip with Opus 5.5** | Opus 5.5 alone; road trip across the **US**. | A trip to look at and click through rather than a list of cities. The source calls Opus the **most reliable model of the whole test**, saying it **almost never got an answer wrong**; not an independent benchmark. |
| **run 2: Opus 5.5 vs Muse Wonder, a marketing budget** | Monthly marketing budget. | Both built a **donut chart**, **sliders to move money around**, and **a table underneath**; moving a slider changes the chart. The source calls this its **most reliable prompt**, claiming **almost every model got it right every time**. No budget figures, slider ranges or numerical accuracy checks are supplied. |
| **run 3: Gemini 4 Argon vs GLM 5.3, an orders dashboard** | Turn **last month's store orders** into **revenue by day, top products and refunds**. | The article names the requested dashboard dimensions but supplies no textual winner, correctness verdict, exact date range, order schema or numerical results. |

### Literal setup lines and source destinations

The following block is mechanically extracted from the local article, including the complete setup/launch and optional-key sentences. It is archival instruction text, **not executed code**, and preserves source wording rather than supplying missing endpoint/configuration values. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

```text
pnpx @openuidev/cli@latest create --example open-intelligent-ui

start it again with npm run dev, open localhost:3000 in your browser and ask it to plan a day in San Francisco... if a map shows up, you're done

if you'd rather have that safety net in your own product, the same CLI sets it up: run pnpx @openuidev/cli@latest generate-api-key and it writes an OpenUI key into your .env

OpenUI: openui.com and github.com/thesysdev/openui

start your own project: pnpx @openuidev/cli@latest create

try it with no install: openui.com/compare

the benchmarks: openui.com/benchmarks

recipes for your own builds: openui.com/cookbooks
```

The source's closing action is to **pick one prompt clients ask every week**, run it through this setup and inspect the result. Its claimed adoption is **6M+ downloads**, **10,000+ stars on GitHub**, and **Oodle already using it in production**. These figures, production use, open-source status and sponsored comparison remain unverified source claims; the listed benchmarks/cookbooks destinations were not visited. ^[raw/articles/xarticle-generative-ui-101-how-to-build-live-interfaces-wit-2111457056452665697.md]

### Related implementation surfaces

- [[openui]] — central framework and ready-made Open Intelligent UI example in this source.
- [[exm7777]] — sponsored recipe's author; prior sources remain separate workflows.
- [[openrouter]] — direct remote-model routing account/key boundary.
- [[claude-code]] — source-described demo customization tool, not the runtime renderer.
