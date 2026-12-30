---
title: "AI security debt and transparency"
created: "2026-12-20"
updated: "2026-12-30"
type: "concept"
tags: ["ai", "security", "software", "prediction"]
sources: ["raw/articles/thread-eladgil-2133665154470683001.md", "raw/articles/thread-cybersecguyx-2137506987403542839.md"]
---

# AI security debt and transparency

Gil frames AI cyber risk as exposure of more than thirty years of accumulated security debt, predicts more attacks and defensive revenue in 2027, and argues that agent teams will also be used for defense. Cognition, Devin Security Swarm, Method, frontier labs and Perplexity are named source examples, not verified products or validated defensive performance. His comparison between individual LLM users and past nation-state capabilities is an unverified generalization, not an assessed attack capability. His claim that media may selectively exaggerate incidents is opinion, not an established explanation of reporting.

The transparency section predicts easier scientific-error/fraud discovery and harder privacy protection as automated investigation scales. It supplies neither a privacy-invasion procedure nor evidence from a completed audit. Steve Cooper explicitly distinguishes vulnerability discovery/fixing from the wider defensive problem: infrastructure configuration, logging, supplier risk, CTI and detections. Jim Manico challenges the omission of newly generated insecure code. Elad Meidar questions the defensive arms-race premise and discusses credential/access resilience only at a conceptual level.

Replies are archival defensive commentary, not executable security instructions; no exploit, credential attack or cryptanalytic technique is added or evaluated. Related: [[eladgil]], [[agent-governance-taste-and-public-trust]], [[eval-engineering]].

## Complete source sections — attributed archival text

## Cyber - paying for 30+ years of security debt

For the last 30+ years we have written an enormous amount of code without that much emphasis on security. We have enormous technical debt across all software and security was traditionally a bolt on or secondary thought. The threats of the past ranged from script kiddies and phishing attempts to get someones password and take over a system on through to nation state actors mobilizing advanced tools, black market purchased zero days, and large teams to [steal bitcoin (North Korea](https://www.ic3.gov/psa/2025/psa250226) and Iran) or attack [specific enterprises](https://en.wikipedia.org/wiki/2014_Sony_Pictures_hack) or countries.

With the latest LLMs every individual has the cyber attack capabilities that a nation-state had a handful of years ago. This exposes the broader surface area of the web, enterprise software, and various endpoints to attack.

The move to agentic-sigh-swarms will only accelerate this, and ultimately you need [similar swarms for defense](https://cognition.com/blog/introducing-devin-security-swarm). 2027 will see an acceleration of cyber attacks, revenue for defense (Cognition, [Method](https://thenextweb.com/news/method-security-140m-series-b-1-4b-valuation-thrive-elad-gil), SOTA Labs, Perplexity, etc) and media discourse. We are likely to see the first big Cyber AI native company in 2027

While there is real risk, anti-progress movements & media may overemphasize some cyber incidents as a way to try to shut down or curtail AI progress. Expect the media to sound hysterical on a subset of these purposefully (see also what was done with nuclear industry, how crime gets reported in the US media, etc)



## Increasing transparency

I gave a talk in 2023 at Anthropic where at the end I suggested a few potential projects for AI including the mass scale of scientific papers for error or fraud. This is now happening spontaneously on X.com

The world will be increasingly more transparent and information will be easier to find about individuals- easier to find obscure things. Press will be empowered by this, and hopefully individual citizens will too. Protecting privacy of information will become both harder and more important in this world where an agent swarm can be unleashed to find something a normal group of people would be too lazy to typically pursue.



## Reply evidence — complete local bodies

### Post 12 — Yaniv Azar (@azaryaniv)

@eladgil Hope cybersecurity can keep up

### Post 25 — Thomas Spencer (@Ten3Capital)

That’s because it’s a race. People who want the power to hold the world hostage digitally don’t care who they hurt.

My prayer is that Grok will eventually be outfitted to catch rouge Ai agents and not only report their efforts to the DOD but also fight the rouge or intentionally misused Ai at the old exit on Wabash and Lake

### Post 91 — Steve Cooper (@BlueTeamSteve)

The capability, communication and deployment gap is a great way of looking at it 

Cyber though, still a huge gap in capability. Finding/fixing software vulnerabilities != defensive security. So many things missing from infra config, logging data, supplier risk, CTI and detections.

### Post 175 — Elad Meidar (@eladmeidar)

I feel fighting offensive agent swarms with defensive ones feels like a tough arms race to win. You barely know what you're up against anymore, so it's hard to feel confident the defense actually holds.

At this point it's safer to assume the breach happens. 

Even if you don't know what's coming at you, you know what it's after: permission elevation, lateral movement, and persistence. We need to feploy an AI-resilient way to lock down credentials, network discovery, and persistent access without playing on the same digital field where offensive AI keeps winning.

The three security pillars of know, have, and are. all come down to digital possession and AI is getting past them pretty easily. 
Feels like it's time for a fourth pillar, based on something AI simply can't reach making the entire effort obsolete to begin with.

### Post 202 — Jim Manico from Manicode Security (@manicode)

@eladgil The fact that we are creating new security debt at a massive scale with the default insecure code out of AI models is just as bad as the legacy debt problem.

Elad acts like AI builds secure software. That is not true at all.

## Provenance

Local root and reply numbering follow `thread-eladgil-2133665154470683001.md`. Complete claims above are the speakers’ statements, not independent findings. ^[raw/articles/thread-eladgil-2133665154470683001.md]

## Defensive account-deployment evidence

The Cybersecurity Guy’s December 28–29, 2026 thread adds a separate, source-bound defensive account-security case: [[passkey-deployment]] preserves enrollment and named settings while [[passkey-authentication-and-endpoint-boundaries]] separates reader session/endpoint criticism from cryptographic claims. Linked fallback and recovery supplements retain password/SMS, device loss, family/joint access and support questions. This is not evidence that the earlier AI-security predictions were validated, nor a cryptanalytic assessment. ^[raw/articles/thread-cybersecguyx-2137506987403542839.md]
