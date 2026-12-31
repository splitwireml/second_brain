---
title: Game Remaster Release and Asset Provenance
created: '2026-12-31'
updated: '2026-12-31'
type: concept
tags: [open-source, legal, release, 3d, workflow, coding]
sources: ["raw/articles/thread-anshuc-2138314290339971079.md", "raw/articles/thread-anshuc-2138314292076458440.md"]
---

# Game Remaster Release and Asset Provenance

## Evolving release statements and asset boundaries
[[anshuc]] initially says there is no great way to ship without legal trouble, offers prompts/details and possibly surrounding open-source tooling, and promises a harness follow-up. Later the same December 30 export says a release is coming: clean up and open-source the iOS app, emulator, most assets, animations and rigging; exclude Pokémon 3D models, ROM and other Nintendo IP such as Pokémon-center/gym-leader models; substitute silly-looking placeholders, with users responsible for their own ROM and Pokémon models. His parenthetical “legally obtained, of course” is his wording, not wiki legal advice or a finding of lawful use.

The creator says he supplied his own ROM and a set of Pokémon 3D assets found on GitHub after Astra declined to source ROM/IP; the complete original account and personal-project/at-own-risk caveat are in post 2 on [[agent-remaster-swarm-workflow]]. No repository URL, asset licence, source provenance beyond that assertion, permission, proof of ROM ownership/legality or IP clearance is supplied. Personal-project acceptance by a model is not legal authorization. No protected game assets, ROM, music or other media were fetched, generated or reconstructed for this text-only ingestion.

He says the emulator can play any GBA game but only Pokémon Emerald currently gets upgraded graphics, with Mac/iOS-only operation due to the custom Metal renderer. “Nothing a billion more tokens can't fix” is aspirational rhetoric, not a measured port estimate. Later he proposes open-sourcing the emulator and a community asset-pack library, starting with his Emerald pack, perhaps more, in response to HG/SS requests. These are plans, not an inspected release, licence, prompt corpus or tested general-purpose automatic remasterer. Earlier safe-release doubts and later promised-release wording both remain attributed, not silently resolved. A commenter's burner-GitHub suggestion and another's Vision Pro/emulation-device anecdote are not adopted release instructions or evidence about this project.

## Complete selected local post bodies
All bodies below are copied mechanically from the frozen source, including internal and terminal newlines. Each speaker owns their claims; quotations are evidence, not adopted instructions or verified results.
### Post 17. Anshu (@anshuc) — https://x.com/anshuc/status/2138326146899206158 — Wed Dec 30 17:27:36 +0000 2026
```text
I have a couple different directions I might go with this:

- reimagine other games from my childhood and turn this into some kind of magic GBA emulator that AAA-ifies whatever game you put into it

- go even harder on Pokémon… I’m tempted to do something crazy like rework the battle system and turn it into a soulslike 😂 

Only problem is there’s no great way to ship this without legal trouble. I can certainly share prompts/details for people who want to replicate it. Maybe open-source the stuff around it so anyone can remaster their favorite games

```
### Post 23. Anshu (@anshuc) — https://x.com/anshuc/status/2138327231223238868 — Wed Dec 30 17:31:54 +0000 2026
```text
@4ldo9 Yes, I’ll do a follow up with details on the harness I set up for this. I don’t think I can safely release this, but I can share everything you’d need to do it yourself, and maybe enough of the work to save you some tokens/headache

```
### Post 227. Anshu (@anshuc) — https://x.com/anshuc/status/2138367121679884683 — Wed Dec 30 20:10:25 +0000 2026
```text
ok ok I know a lot of you want this! It's coming, hang tight!

Hit that follow button if you don't want to miss it :)

Here's what I'm thinking:
- I'll clean up and open-source the iOS app, emulator, most assets, animations, rigging, etc
- I won't include Pokémon 3D models, nor the ROM, nor other Nintendo IP (models of Pokémon centers, gym leaders, etc)
- Instead, I'll throw in placeholder assets so it's playable, but will look silly
- You will be responsible for bringing your own ROM (legally obtained, of course) and Pokémon models (you're resourceful people, I'm sure you'll find a way)

The emulator can play any GBA game, but only Pokémon Emerald gets upgraded graphics right now. We could add other games, open to requests!

It currently only runs on Mac and iOS because it's a super custom Metal renderer. Nothing a billion more tokens can't fix

```
### Post 298. Nate | iOS Dev (@IndieArc_Apps) — https://x.com/IndieArc_Apps/status/2138381645317341545 — Wed Dec 30 21:08:08 +0000 2026
```text
@anshuc You need to open source this to GitHub immediately 🤣

Just create a burner GitHub and the community will carry it the rest of the way! Awesome project btw

```
### Post 315. Anshu (@anshuc) — https://x.com/anshuc/status/2138386740721430748 — Wed Dec 30 21:28:22 +0000 2026
```text
@RealKhalilU definitely, getting a lot of requests for HG/SS!

my plan is to open-source the emulator, and the community can build asset packs for any game, so over time we can build a big library. I'll provide my Emerald one to start, and probably do a few more

```
### Post 355. Andre Giron (@agiron_78) — https://x.com/agiron_78/status/2138397801554084117 — Wed Dec 30 22:12:20 +0000 2026
```text
@anshuc Saw someone doing something similar for Vision Pro a while back, these projects are really slick!

Would love to see the old Zelda or even some other games that are more copyright friendly, Nintendo isn't the most friendly ones. 

Used to sell emulation devices, nintendo axed it

```

## Related
- [[anshuc]]
- [[agent-swarm]]
- [[agent-assisted-3d-animation-and-game-toolkit]]


Earlier sections above retain their original source attribution: ^[raw/articles/thread-anshuc-2138314290339971079.md]

## Separate workflow-source public-release and asset questions
Raj asks about a public release with assets and ROM separate. Anshu proposes possibly open-sourcing harness/prompts as a skill for making one's own, alongside an unlocked-MacBook/source-code-on-desktop joke; this supplies neither an actual skill, path, prompt corpus nor source repository. In his separate reply to Raj he says assets are a huge part, speculates that generic trees/houses might differ from Pokémon/characters, calls it awkward and invites suggestions. These are unresolved personal legal-risk speculations, not legal advice, permission or an available distribution route. JP's “last bullet” screenshot remark is preserved as an ambiguous audience reaction, not a technical extraction procedure or evidence of action. [[agent-remaster-swarm-workflow]] retains the complete repeated own-ROM/GitHub/personal-risk account; [[game-remaster-legal-and-distribution-reactions]] keeps audience rhetoric distinct. Later release intentions from the first export above are not erased or silently fulfilled by these replies. ^[raw/articles/thread-anshuc-2138314292076458440.md]

### Complete selected bodies from the separate workflow export
Bodies are selected mechanically, with their original internal and terminal newlines; each named speaker owns the claims. ^[raw/articles/thread-anshuc-2138314292076458440.md]
#### Post 3. Raj (ラージャン) (@woahitsraj) — https://x.com/woahitsraj/status/2138319401506263051 — Wed Dec 30 17:00:48 +0000 2026
```text
@anshuc Amazing work! Just has my mind spinning of all the great remakes we can do now of classic games.

Do you plan to release this publicly? 

Assets and ROM separate, of course

```
#### Post 5. Anshu (@anshuc) — https://x.com/anshuc/status/2138328401148866822 — Wed Dec 30 17:36:33 +0000 2026
```text
@TrustlessState I don’t want to upset any friendly Nintendo lawyers but I’m open to ideas. Open-source the harness/prompts as a skill you can use to make your own? Invite everyone to my house and accidentally leave my MacBook unlocked with the source code on my desktop?

```
#### Post 6. Anshu (@anshuc) — https://x.com/anshuc/status/2138329002897207546 — Wed Dec 30 17:38:57 +0000 2026
```text
@woahitsraj I was thinking that, but the assets are kind of a huge part of this. Maybe I’d be in the clear for a lot of the generic assets (trees and houses, but not Pokémon or the characters)? It would be very awkward. Open to suggestions…

```
#### Post 27. JP (@JackPeters80) — https://x.com/JackPeters80/status/2138377429072990450 — Wed Dec 30 20:51:22 +0000 2026
```text
@anshuc last bullet - i.e. take screenshots of these posts lol

```
