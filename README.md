<p align="center">
  <img src="docs/logo_circulo.png" width="160" alt="Sim Tracker">
</p>

<h1 align="center">Sim Tracker</h1>

<p align="center">
  <b>A living diary of your town in The Sims 3.</b><br>
  Follow the Sims you choose and see everything that happened to them, even while you are playing someone else.
</p>

<p align="center">
  🇺🇸 <b>English</b> · 🇧🇷 <a href="README.pt-BR.md">Português</a>
</p>

> **Status:** in development. The mod files are not available yet; this page shows what it does.

## What it is

Your town lives on its own: Sims date, marry, move, change jobs, have kids and pass away while you are busy elsewhere. **Sim Tracker** records all of it with the in-game date and time and shows it in its own panel, styled after the Sims 3 interface, which opens with a keyboard shortcut without leaving the game.

![Tracked Sims feed](docs/en/acompanhados.png)

## Features

**Tracked Sims feed**
- Pick which Sims to follow, from any household in town.
- Every in-game hour the mod checks what changed and turns it into story cards: dating, engagements, weddings, breakups, pregnancies, births, adoptions, jobs, promotions, firings (with the reason), retirement, moving, travel, aging, deaths (with the cause), maxed skills, new traits, fulfilled lifetime wishes, best friends and enemies.
- Related events are merged (the couple who got married, the baby's parents, the family that moved), and every event type has several phrasings so the feed never feels repetitive.
- The open panel refreshes live when something happens, and the collapsed icon shows how many updates you haven't seen yet.
- Filters by event type, time period and group, plus reminders such as "tell me when Agatha's family has a baby".

**Town newspaper**

A daily gazette with headlines about every resident: weddings, births, moves, new jobs, and weekly highlights (the richest family, the busiest Sim).

![Town newspaper](docs/en/cidade.png)

**Sim profile**
- Age and days until the next life stage, traits, lifetime wish, job or school, family, home, address, likes and zodiac sign.
- **Secrets:** traits and likes stay hidden until your active household discovers them in game, so getting to know Sims is still part of the fun.
- Full history (just the Sim, the whole household, or by generation), life milestones, family tree, relationships, notes and groups.
- Click an address or **Go to** and the game camera flies to the house or the Sim.

![Sim profile](docs/en/ficha.png)

**My Sim & diary**

The household you are playing sits at the top, with a dated diary and moments you write yourself (with icons), stored in your save.

![Diary](docs/en/diario.png)

**Sinder** ❤️

A dating app inside the panel: pick a single Sim, choose the traits and likes they're looking for, and swipe through compatible residents.
- Like someone and the two Sims meet in game. Pass and they leave the search.
- Profiles may **lie**: traits you haven't discovered yet show what the Sim *claims* to be, and sometimes it isn't true.
- **Ask out:** the match calls your Sim and, if you accept, they head to a public venue in town together.
- Your matches' love life shows up in the feed.

![Sinder](docs/en/sinder.png)

**Compare two Sims**

Side by side: their bond (with playful lines like "Bruno is the love of Agatha's life" or "Fabio is a thorn in Agatha's side"), what they have in common, traits, likes and a shared timeline.

![Compare](docs/en/comparar.png)

**And more**
- A quick peek window with the latest updates, opened by a second shortcut or from the collapsed icon.
- Advanced search (life stage, gender, relationship status, traits, job, money).
- Heirs: when a tracked Sim dies, the mod suggests who carries the story on.
- Export a Sim's story as a short narrative.
- Three themes (Sims 3, light and dark), adjustable text size and configurable shortcuts.
- English and Portuguese, with language files anyone can translate.

<p align="center">
  <img src="docs/en/janelinha.png" width="300" alt="Peek window">
  <img src="docs/en/escuro.png" width="520" alt="Dark theme">
</p>

## How it works

Two parts, installed together:

| File | Where | What it does |
|---|---|---|
| `SimTracker.package` | `Documents\Electronic Arts\The Sims 3\Mods\Packages\` | Script mod: reads the game data, records events and stores everything in your save. |
| `SimTracker.asi` | `The Sims 3\Game\Bin\` (needs an ASI loader) | Watches the keyboard shortcuts and opens the panel in its own window over the game. |

- Default shortcuts: **Ctrl+Shift+T** opens the panel and **Ctrl+Shift+N** opens the peek window (both can be changed in Settings).
- Tracked Sims, history, notes, groups and diary live **in your save** and survive saving, quitting, traveling and moving to another town.
- Works with the base game; expansion content only shows up if you own that expansion.
- Plays well with the NRaas suite (StoryProgression, MasterController, ErrorTrap and others).

## Requirements

- The Sims 3, **Steam version 1.67** (the panel relies on features of that build; the EA App version is not supported yet).
- An ASI loader for `SimTracker.asi`.
- Optional: NRaas StoryProgression. Sim Tracker works without it, picking up whatever changes in town (the game's own story progression and your active household); with StoryProgression the town simply moves more, so there is more to tell.

---

<sub>Screenshots use sample data from the panel preview. The Sims 3 is a trademark of Electronic Arts; this is an unofficial fan-made mod.</sub>
