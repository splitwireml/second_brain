---
title: Agent Remaster Swarm Workflow
created: '2026-12-31'
updated: '2026-12-31'
type: concept
tags: [agent, multi-agent, orchestration, workflow, coding]
sources: ["raw/articles/thread-anshuc-2138314290339971079.md", "raw/articles/thread-anshuc-2138314292076458440.md"]
---

# Agent Remaster Swarm Workflow

## Workflow and limits
[[anshuc]] describes a Pokémon Emerald graphics experiment, not a named harness product. The reported orchestration starts with Astra researching every region, sprite and move and building an inventory/dependency graph exposing percentage coverage. That is a claimed progress-accounting control, not a supplied graph, audited coverage result or proof Astra cannot misrepresent completion.

The human and Astra co-designed Littleroot and the first battle as a concrete style/quality exemplar; later workers were asked to match it rather than receive words alone. Humanoid modeling was difficult with Astra, so the author reports using an on-device 2D-to-3D model called [[pixal3d]]. No device configuration, model revision, conversion format, invocation, prompt or asset handoff is supplied.

The source reports a swarm hammering the iOS simulator was a terrible experience, and native Mac builds let workers iterate faster. It calls Swift a mistake because of compile latency and recommends C/ObjC; it does not say the project was actually rewritten in those languages. Its counterintuitive integration policy is to merge anything vaguely correct that compiles, then file improvement follow-ups instead of letting Astra nitpick and send workers back before merging. This is an attributed throughput tradeoff, not a universal safety/quality recommendation or measured comparison.

The root's 1500 agents are not established as simultaneous workers. No scheduler, runtime, executable harness, task schema, graph file, commands, reset mechanism, concurrency trace, test suite, follow-up tracker or stopping rule is present. Third-party questions about CPU, runtime, fresh 24-hour sessions and detecting stuck agents remain unanswered here. Vadim's under-15-agent dashboard anecdote and David Tran's intention to follow the merge/Pixal3D advice do not validate this build.

Post 2 also contains the creator's own-ROM/GitHub-assets/personal-risk account; its complete wording is retained below, with release implications discussed in [[game-remaster-release-and-asset-provenance]]. The separate export whose top-level ID is 2138314292076458440 is not ingested by this page: that ID identifies embedded post 2 in this source, not ownership of the other frozen file.

## Complete selected local post bodies
All bodies below are copied mechanically from the frozen source, including internal and terminal newlines. Each speaker owns their claims; quotations are evidence, not adopted instructions or verified results.
### Post 2. Anshu (@anshuc) — https://x.com/anshuc/status/2138314292076458440 — Wed Dec 30 16:40:29 +0000 2026
```text
I learned a ton from this. Agent swarms are very tricky. The key things:

- I made Astra research and inventory every region, sprite, move, etc, and build a gigantic dependency graph to keep the swarm honest. Astra could never misrepresent the progress, because I could always see the % coverage

- Astra and I designed Littleroot and the first battle together, to align on the art style and quality bar. From there, telling other agents to match that level of quality was a lot easier than trying to communicate my goals purely in words

- Modeling humanoids is way too painful with Astra. We ended up using an on-device 2D-to-3D model for this (Pixal3D)

- A swarm of agents hammering the iOS sim is a *terrible* experience. Do not use the iOS sim. We got the app to build natively for Mac so they could iterate much faster

- Using Swift for this was a mistake. Compile times made this way slower than it needed to be. Use C/ObjC

- Counterintuitively, don't let Astra review subagents' work before merging it. It's nitpicky and massively slows progress sending things back. Instead, instruct it to merge anything that looks vaguely correct and compiles, then file follow-up tasks for improvements. This keeps progress flowing continuously.

"How did you get Astra to ignore copyright?"

I told Astra my idea. It mentioned it couldn't help source the ROM or Pokémon IP, but could do the rest as long as it's a personal project. I provided my own ROM and a set of Pokémon 3D assets I found on GitHub, and it had no problems. Of course, this is at my own risk.

```
### Post 97. Patrick Zanowski 🇨🇦🇵🇱 (@patrickzanowski) — https://x.com/patrickzanowski/status/2138339402061697209 — Wed Dec 30 18:20:16 +0000 2026
```text
@anshuc Cool, ask astra running on your dev env for a spec sheet so we can reproduce this. 24 hours means your sessions are fresh

```
### Post 166. Dimitar (@dkalinkov) — https://x.com/dkalinkov/status/2138354382987038771 — Wed Dec 30 19:19:48 +0000 2026
```text
@anshuc how much cpu did this require? what did you use to run the agents?

```
### Post 225. Vadim (@thevdm_) — https://x.com/thevdm_/status/2138366950916886907 — Wed Dec 30 20:09:44 +0000 2026
```text
@anshuc 1500 agents. Whoa! I built a small dashboard because I kept losing track of under 15 of mine. 😅

How did you know which ones were stuck?

```
### Post 237. David Tran (@DavidTranAI) — https://x.com/DavidTranAI/status/2138368452893237571 — Wed Dec 30 20:15:42 +0000 2026
```text
@anshuc legendary post, love that you’re open sourcing this and appreciate the reply detailing your experiences. great choice to go with pixal3D and will take your advice about merging instead of reviewing beforehand

```
### Post 272. UeyUey (@yueyueqi) — https://x.com/yueyueqi/status/2138374723394494658 — Wed Dec 30 20:40:37 +0000 2026
```text
@anshuc Could you share your workflow and how those 1000+ agents work together?

```
### Post 379. José Manuel Nieto Sánchez (@SuperJMN) — https://x.com/SuperJMN/status/2138406128463524020 — Wed Dec 30 22:45:25 +0000 2026
```text
@anshuc This is wild. Congratulations! I really appreciate that you shared your experience with the agents. I'd love a more in-depth guide for n00bs. It's for a friend... 🙄

```

## Related
- [[anshuc]]
- [[agent-swarm]]
- [[agent-assisted-3d-animation-and-game-toolkit]]


Earlier sections above retain their original source attribution: ^[raw/articles/thread-anshuc-2138314290339971079.md]

## Priority, backlog and coverage follow-ups: separate workflow source
The earlier no-scheduler and not-yet-ingested statements describe the first export, not an absence of evidence in all sources. This workflow export repeats the complete post-2 body above, and adds Anshu's reply to Piefayth's recursive follow-up/pile problem: after varying success, his best approach was priorities “P0-4” and a scheduler assigning “X%” of agent slots to highest-priority tasks and “(100-X)%” to oldest tasks so the backlog does not wait forever. This is his reported/proposed policy, not executable scheduler code; X, slot count, tie-breaking, stopping rules, validation and measured success are unspecified. It is not proof of starvation freedom or a recommendation to bypass review.
Community counterpoints remain separate: SvnvSvsvJm proposes routine TDD, Interlap proposes slimming simulators with simslim (unresolved shortened link), and Clear Inference reports an audit with no missing days but 9 other gaps and asks whether a falsely covered region occurred. Janne asks whether C is advised for iOS or generally; Mathieu asks how 1500 agents work and how many computers; Michael asks about codex, scoped sub agents versus persistence mode, goal and strict parameters. These questions have no returned answers here; no Codex configuration, persistence-mode interface or successful simslim/TDD integration is inferred. [[graph-engineering]] separates coverage-accounting claims from correctness, and [[agent-swarm]] links the backlog tradeoff. The original own-ROM/GitHub/Pokémon-IP/personal-risk wording in repeated post 2 remains complete above and is discussed in [[game-remaster-release-and-asset-provenance]]. ^[raw/articles/thread-anshuc-2138314292076458440.md]

### Complete selected bodies from the separate workflow export
Bodies are selected mechanically, with their original internal and terminal newlines; each named speaker owns the claims. ^[raw/articles/thread-anshuc-2138314292076458440.md]
#### Post 8. SvnvSvsvJm (@SvnvSvsvJm) — https://x.com/SvnvSvsvJm/status/2138338439103680700 — Wed Dec 30 18:16:26 +0000 2026
```text
@anshuc LOL you could avoid so much by just letting the LLM follow routine TDD…

```
#### Post 12. Mathieu (Valda) (@Malezhord) — https://x.com/Malezhord/status/2138343057456070868 — Wed Dec 30 18:34:48 +0000 2026
```text
@anshuc wdym 1500 astra agents?! how does that work please ? i'm kinda new and i'm doing everything from the same chat but 1500 ?! how many computer did that require ? XD

```
#### Post 19. Piefayth (@piefayth) — https://x.com/piefayth/status/2138356355127804322 — Wed Dec 30 19:27:38 +0000 2026
```text
@anshuc what did you do about the infinite follow up tasks that replace the reviews? i was getting follow ups to my follow ups’ follow ups. 

now i have them go into a “pile”, and prioritizing the pile and delegating it is its own task, which is… okay.

```
#### Post 22. Anshu (@anshuc) — https://x.com/anshuc/status/2138368118707904959 — Wed Dec 30 20:14:23 +0000 2026
```text
@piefayth I've tried a few approaches with varying success, but I think the best has been to attach priorities to tasks (say P0-4) and use a scheduler that assigns X% of agent slots to the highest priority tasks and (100-X)% to the oldest tasks, so things don't sit in the backlog forever

```
#### Post 24. Janne King (@onlyin14477) — https://x.com/onlyin14477/status/2138371899713519889 — Wed Dec 30 20:29:24 +0000 2026
```text
@anshuc you suggest using C for iOS development or like in general?

```
#### Post 25. Clear Inference (@abkathiriya) — https://x.com/abkathiriya/status/2138373712814690485 — Wed Dec 30 20:36:36 +0000 2026
```text
@anshuc The coverage graph is the part I'd copy. An audit of my own agent's log found no missing days, but 9 other gaps. Did a region ever show as covered when it wasn't?

```
#### Post 30. Michael Caporale (@SurrealBlend) — https://x.com/SurrealBlend/status/2138388863399919818 — Wed Dec 30 21:36:49 +0000 2026
```text
@anshuc Wild. how do you even get "1500 agents" going though? is this all through codex? Did you specify the scope of sub agents or is just persistence mode on with a clear goal and strict parameters?

```
#### Post 35. Interlap (@interlap01) — https://x.com/interlap01/status/2138398374093279522 — Wed Dec 30 22:14:36 +0000 2026
```text
@anshuc It's not that bad with simulators, just slim them down with simslim next time https://t.co/8wEyRQZz2A

```
