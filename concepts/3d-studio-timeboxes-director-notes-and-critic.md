---
title: 3D Studio Timeboxes, Director Notes and Critic
created: '2026-12-19'
updated: '2026-12-19'
type: concept
tags: [3d, workflow, rendering, coding]
sources: [raw/articles/thread-0xMovez-2133949526553567667.md]
---

# 3D Studio Timeboxes, Director Notes and Critic

A wall-clock deadline and two human checkpoints bound the proposed loop; independent critic output describes visible failures rather than writing renderer code. Source examples span three hours/six critique rounds, five hours/nearly twenty rounds, seven-hour villages and a just-over-three-hour/five-iteration/eighteen-mechanic runner. Sixty-eight prompts over twenty-three hours with two restarts is explicitly not one-shot success.

All copied sections below are archival claims by Movez (@0xMovez), dated December 18, 2026, not verified current documentation. Model identities, versions, installation routes, availability, prices, timings and benchmarks were not independently checked; no listed command was executed and no destination or media was retrieved.

Related: [[procedural-3d-render-inspect-loop]], [[3d-scene-generation]], [[astra-3d-studio]], [[0xmovez]].


## Complete local source sections

# 05. Set a 3-hour clock in Persistent mode and steer with director notes

Astra is the first model that paces itself to the time you give it. Tibo, who runs Codex at OpenAI, said it on launch day.

[Embedded Tweet: https://x.com/i/status/2131634402371518654]

Put the time budget in the last line of the brief. @teddyaisi's Kowloon catwalk ended with:

```python
Critique every pass harshly for anything that gives away CG, and keep
improving until it looks filmed on a modern cinema camera. Deliver the
final 4K video in 3 hours, and push visual quality as high as you possibly
can inside that window.
```

With 3 hours it ran six full critique rounds before the final render. With 5 hours on the Bangkok canal it ran nearly twenty.

Longer clocks buy detail you can see. @EHuanglu's anime village took 7 hours, and @LexnLin's close-ups show the payoff: the small stuff holds up when the camera gets close.

[Embedded Tweet: https://x.com/i/status/2132033447434895560]

[Embedded Tweet: https://x.com/i/status/2131793126889271687]

> What a real 3-hour Persistent run looks like:

> Check in twice, not constantly:

- 15–20 minutes in: open the local link, check the blockout framing before shaders get heavy

- right before the final export: scrub close-up stills at 4K

Plain director notes beat technical instructions. These are real steers from @Dimillian and @teddyaisi:

```python
Keep the camera and exposure fixed. Change the sunlit floor from blue to
red and recompute the bounced light. Show me the shaded wall with the floor
out of frame.

Can we make it feel more visceral, like I'm actually wearing a body cam?
Give the lens a slight curve at the edges, with slightly colder, more
exaggerated colors.

Run one more pass. The stone columns still aren't good enough and the
material feels fake. Do a dedicated refinement pass targeting every stone
pier in the cathedral.
```

[Embedded Tweet: https://x.com/i/status/2132153148768985162]

@n1stal's warning after his launch-video remake: be vague and super ambitious, but ask for frequent updates, because Astra can go a long way in a direction you don't like.

> Add a second model as the critic:

@oguzsai built a 3D endless runner in just over 3 hours: 5 iterations, 18 mechanics. Gemini played the build and spotted issues, Astra fixed them.

[Embedded Tweet: https://x.com/i/status/2132331944327156138]

```python
(Gemini 4 Neon, attach a screen recording of the build)
You are a harsh playtester and cinematographer. Watch this 60-second
capture. List the 10 things that most break the illusion, in order of how
much they hurt. For each: timestamp, what you see, what a real camera or
real place would show instead. No code, no shader names.
```

Paste the list back into the running Astra thread as a steer. Honest limit: @earthtojake's swing game was "not one shot". 68 prompts over 23 hours, and they started from scratch twice.

[Embedded Tweet: https://x.com/i/status/2131870709098107222]

---


