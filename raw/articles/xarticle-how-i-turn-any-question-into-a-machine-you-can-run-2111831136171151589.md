---
source_url: https://x.com/elvar_official/status/2111831136171151589
ingested: 2026-12-05
sha256: a16d1ea462aa4bc8d8d59b6ace5aa3681bd71aa5713afc2909ed600e46b44a18
tweet_id: "2111831136171151589"
---

---
title: "How I Turn Any Question Into a Machine You Can Run"
source: "x-bookmarks"
tweet_id: "2111831136171151589"
tweet_url: "https://x.com/elvar_official/status/2111831136171151589"
author_name: "Elvar"
author_handle: "@elvar_official"
tweet_date: "Sun Oct 18 14:45:53 +0000 2026"
bookmark_date: "2026-10-18"
content_type: "x_article"
character_count: 11572
retweet_count: 163
like_count: 1126
external_urls:
  - "https://github.com/wheresryan22/anatomy.git"
---

# How I Turn Any Question Into a Machine You Can Run

How I Turn Any Question Into a Machine You Can Run

One free Claude skill turns any explanation into a machine people can click through. Below: the setup and all 10 prompts.

There's a free Claude skill that shows how anything works.

You ask a question. It builds the answer as a machine: real parts, a button for every step, a window into the part doing the work.

A coffee machine, a car engine, a fridge, your own product. It builds any of them.

It's most popular with kids. A kid presses the buttons and watches the thing work instead of sitting through an explanation. A kids' lesson built this way, a pump filling a tyre, pulled 122,818 views. A washing machine you load and start pulled 110,691.

I tried it on a question I couldn't answer myself: how does an espresso machine make pressure?

10 minutes later I had this:

You grind, tamp, lock it in and pull the lever. A window shows the spring pushing water through the coffee at 9 bar. Every number on screen comes from the real machine.

People skip a paragraph about pressure. A lever gets pulled again and again.

The skill is called anatomy. It's free and runs inside Claude Code.

---

## What You're Building

A figure is one standalone HTML page. Open it in a browser, on a laptop or a tablet. Every figure I built has the same 6 parts. Here they are on the espresso machine:

- The machine. A real, recognisable object built from many small parts: bolts, gauges, a drip tray, a scale under the cup.

- The buttons. One per step, in order. Only the next one is live. Nobody can skip the part that matters. A switch on top picks the mode: Manual waits for every press, Auto plays the whole thing on a loop.

- The window. A cut into the part where the work happens. Here it shows the piston, the spring and the water inside the group head.

- The numbers. Gauges, displays on the machine and chips under it: dose, boiler, brew pressure, grams in the cup, shot time, milk temperature. All of them come from one small model of the real machine.

- The words. One hint per step at the top, plus sound words drawn on the action: grrrr, tok, psssh, knock.

- The big idea. One sentence under the figure: a spring makes the pressure.

---

## What You Need

- Claude Code, on any Claude plan that includes it.

- Node.js 22.20 or newer. The skill installer asks for it.

- Google Chrome. The skill checks its own work in a headless browser.

- ffmpeg and Python 3, only for the video at the end. Claude Code installs both if you ask.

The skill is anatomy by wheresryan22: MIT licence, free, no dependencies, 8 example machines inside.

---

## Step 1. Install the Skill

```
npx skills add wheresryan22/anatomy -g -a claude-code
```

Then open Claude Code and type /anatomy.

No npm? Clone it straight into your skills folder:

```
git clone https://github.com/wheresryan22/anatomy.git ~/.claude/skills/anatomy
```

---

## Step 2. Pick the Question

The best questions have a moving part and a number. 5 I haven't built yet:

1. How does a toilet refill after a flush?

2. How do bike gears make pedalling easier?

3. How does a key open a lock?

4. How does a lift stop at the right floor?

5. How does compound interest grow $100 a month?

Take the one you can't answer yourself.

---

## Step 3. Build the Machine

Paste this into Claude Code. Swap everything in [brackets].

```
/anatomy Someone asked me: "[How does an espresso machine make coffee?]"

Answer with a machine, not a diagram. Build a real, recognisable [lever espresso machine with a burr grinder beside it, a portafilter, a tamper, a milk jug and a cup on a scale], made of many small parts, in isometric view, as one standalone HTML page.

The steps are buttons in a column on the left: [Grind 18 g] [Tamp] [Lock it in] [Pull the lever] [Let go] [Steam the milk] [Pour] [New cup]. Only the next step is clickable. Each button plays that step on the machine itself.

Cut a window into the part where the real work happens [the group head: the piston, the spring and the water inside]. The viewer sees the cause and the result together.

Write one small model of the real thing as a pure function before you draw anything. Drive every number on screen from it: [18 g of coffee in, 36 g of espresso out in 27 s, brew pressure 9 bar falling to 6 as the spring opens, boiler at 1.1 bar, milk from 4 °C to 62 °C in 36 s]. Show them live on gauges, on displays built into the machine and as small chips under the figure. If you are not sure a number is real, say so and tell me where it comes from.

Under the figure, one line: "The big idea: [a spring makes the pressure]."
```

Why it holds:

- The model comes before the drawing. The gauge, the scale and the shot clock read the same function. They can't disagree. Mine prints its own check when it builds: shot 27.0 s, first drops at 5.4 s, yield 36 g.

- One big idea. If you can't say it in one line, the figure explains two things and lands neither.

Every other machine I built came out of this same prompt with new brackets.

---

## Step 4. Make It Readable at a Glance

```
Make it readable at a glance without dumbing down the numbers:
- one short hint at the top for each step, simple enough for a 7-year-old: what is happening and why
- big pill buttons with a number in a circle; the running step lights up, finished steps fade
- a small handwritten sound word on each action: grrrr at the grinder, tok when the basket locks, psssh at the steam wand, knock when the puck comes out
- a speed badge whenever a step runs faster or slower than real time (×4, ×1/20), computed from the real seconds
- a switch with 2 modes above the steps: Manual by default, where nothing moves until someone presses a step and the next button pulses; Auto, where the machine runs every step by itself on a loop. Remember the choice between visits
- a "Start over" link that puts the machine back at step 1
- [optional] 3 numbered step cards under the figure, a small robot mascot and a "Show me" button that plays the whole thing
```

The 7-year-old is the test. A hint a kid gets in one read, an adult gets in half a second.

My shot takes 27 real seconds and plays in 6.5, so the badge reads ×4 and the shot clock still says 27 s. A car engine runs the other way: 800 rpm at idle, played at ×1/20.

---

## Step 5. Give It the Look

```
Style: a hand-inked children's book, not a technical drawing.
- dark navy ink outlines, 1.2 px, flat colour fills with 3 tones per colour (top lightest, sides darker)
- cream paper background (#f5f0e5), one bold colour per object, chrome and brass for the metal parts
- colour swatches under the figure that recolour the machine
- short, hard-edged, warm grey shadows (#ddd4c3) falling just behind each object; never blue or purple
- every dial, display and label sits on a face that nothing else hides
```

Every line here is a fix. The first version had a long purple shadow and a gauge hidden behind the group head.

---

## Step 6. Check It Like a Critic

```
Before you show me anything, check it like a critic:
1. Capture a still in the middle of every step and read each one: a part hidden behind another part, text that overflows its box, a number that disagrees with the model.
2. Scrub every move longer than 1 second at 0.1 s steps and count how many pixels change per frame. A frame that changes 3x more than its neighbours is a jump: find it and fix it.
3. Slow moves must be continuous. Never step through pre-drawn poses on a move that takes longer than a second.
Tell me what you checked and what you fixed. Show me the stills.
```

Rule 2 caught the worst bug I had. For one frame, at one exact angle, the lever blew up into a giant black disc. A normal frame of the lever rising changed 900 to 1,400 pixels. That one changed 95,245. After the fix I scanned all 612 frames of the rise and none of them jumped.

---

## Step 7. Turn It Into a Video

3 prompts, in this order.

Make the tour recordable:

```
Make the tour recordable:
- add window.seek(t) that replays the whole tour from zero to time t. Any frame can then be drawn in any order
- with ?render in the URL, the page stops its own clock
- draw a cursor that walks to each button and presses it a moment before the step starts
- cut the whole tour to 36 seconds: 0.7 s between steps, the first click at 0.9 s; the main moment [the shot] stays the slowest step
```

Record it:

```
Record it: open the page with ?render in headless Chrome, call window.seek() for every frame at 60 fps at 1500×1320, screenshot each frame and pipe them into ffmpeg as H.264, yuv420p, faststart. Then make a contact sheet with one frame every 3 seconds and show it to me.
```

Score it:

```
Score it in code, no samples and nothing to license: a 36-second lo-fi bed at 84 BPM with soft electric piano on Fmaj7, Em7, Dm7, Cmaj7, a round bass, brushed drums after the first bar and faint vinyl crackle. On top, quiet sounds at the exact seconds of the picture: a click on every button press, the grinder's hum, the steam hiss, a thin trickle while the espresso runs. Master to -14 LUFS with the true peak under -1 dB and mux it into the video with ffmpeg.
```

A screen recorder drops frames on slow moves. A seeked tour comes out 60 fps every time: mine is 2,160 frames, 36 seconds, 4.5 MB.

---

## Step 8. Build the Rest in Parallel

Once one figure works, Claude Code builds the rest in parallel, one agent per machine.

```
Build these machines in parallel, one agent per machine: [vending machine, washing machine, toaster, microwave, pencil sharpener, smoke alarm, fridge, capsule toy machine, photo booth].
Every agent follows the rules of my espresso machine: the same look, the step buttons, the window into the mechanism, one model that drives every number, one big idea.
Give each one its own fact to prove, with the real number behind it: [the microwave measures the speed of light off a chocolate bar, 6.12 cm between the melted spots].
Each agent works in its own folder, never edits the shared files and checks its own stills before it reports back.
```

The fact matters most. An agent told to "make a microwave" draws a box with a plate inside. An agent told to prove the speed of light with a chocolate bar has to draw the standing wave.

---

## Step 9. Put Them on One Site

Once you have 2 or 3 figures, give them one address.

```
Put my figures on one small site:
- a front page with one card per figure: a still from its best moment, the name and one line about what it answers
- each figure on its own page with a nav on top: a menu with a thumbnail of every machine, and the ← → keys switch machines
- Space or Enter runs the next step
- a 1200×630 preview card for every page, made from a still in the middle of a step, with absolute image URLs so the card shows up when the link is shared on X
- links to other sites open in a new tab, so the machine stays where the viewer left it
- deploy it to Vercel and point my domain at it
```

The one line under each card does the selling. Mine are: "Where 9 bar comes from, and why a spring is enough to make it." "Why the bunny slips 17 times, and who decides the 18th." "Measure the speed of light with a chocolate bar."

---

## Bonus. Let Them Break It

```
Add one slider for [the dose, 9 g to 22 g] and run the model again when it moves: [a light dose runs fast and thin, a heavy one chokes]. Show the result in the same gauges and numbers.
```

Whoever can break the machine finds out what each number does.

I've built 12 of these so far. They're all free at visual-learning.app if you want to press the buttons yourself.
