---
layout: post
title: 'The Directory: Games and Apps I''m Building'
date: 2026-10-10 12:00:00 -0500
categories: [games, technology]
tags: [directory, projects, pwa, game-development, angular]
permalink: /projects/
description: 'A living index of the games and apps I make, with a short blurb, a status, and a link to play or try each one.'
---

I keep starting things. Some of them get a blog post, and some of them just quietly turn up on GitHub Pages. This post is the one place that lists all of them.

It's a **directory**, and I'll keep it current. When I ship something new, or something changes status, this page gets edited instead of a new post being written. The entries are short on purpose, and the **Status** line on each one is meant to be honest about how finished it is.

*Last updated: November 15, 2026.*

Everything here runs in the browser. Most are installable PWAs that keep working offline, and none of them need an account.

---

## Games

### Battleheart (Tribute & Preservation)

[**Play it**](https://cboler.github.io/battleheart/) · [Source](https://github.com/cboler/battleheart) · [The post]({% post_url 2026-11-06-battleheart-preservation %})

A clean-room, non-commercial tribute to Mika Mobile's original 2011 *Battleheart*, built for my son and me after the original was delisted from Google Play. Command a party of four heroes in real time by drawing lines from your Knight, Cleric, Rogue, Wizard, Paladin, Bard, Ranger, or Monk to enemies, allies, or open ground. Includes seven campaign stages, three boss fights, an Endless Arena, six equipment tiers, level-up skill trees, synthesized Web Audio, local save slots, and modular SVG placeholder assets.

**Status:** playable, with all 8 classes, 7 campaign stages, Endless Arena, and local saves.

### Crystal Wardens (tower defense)

[**Play it**](https://cboler.github.io/tower-defense/) · [Source](https://github.com/cboler/tower-defense)

A fantasy tactical tower defense game inspired by *Final Fantasy: Crystal Defenders*. You protect the Sacred Crystal Sanctuary from waves of monsters by placing job-class champions on vantage ridges. Eight classes are on offer, including a Ranger who is especially good against flyers, a Chronomancer who slows whole groups, and an Oracle whose aura boosts the towers around her. You also place **Aether Barricades** to bend the enemy path into longer, deadlier routes without blocking it.

- **Three maps**, from a winding valley to a molten caldera where flyers take a different route than ground units.
- **Full controller support**, so it plays well on a couch, along with keyboard and touch.
- **All audio is synthesized** with the Web Audio API, so there are no sound files.

**Status:** playable, with three stages and a full roster.

### Critterstead

[**Play it**](https://cboler.github.io/critterstead/) · [Source](https://github.com/cboler/critterstead)

*A little care. A little adventure.* Critterstead is an original creature-raising game about looking after a companion, learning together, doing useful work, and making a home. You choose a first critter, tend a garden, forage in the glade, chop timber, train at the boulder lift and balance beam, and eventually enter exhibitions at the Colosseum. Grandpa has his own day going on in the background. The world is a small orthographic 3D scene built from procedural geometry.

**Status:** an early playable vertical slice. There are five areas and a lot of systems already, but breeding, deeper Colosseum combat, and more of the story are still planned. Saves live in your browser, so they're per-device.

### Lanes

[**Try it**](https://cboler.github.io/Lanes/) · [Source](https://github.com/cboler/Lanes) · [The post]({% post_url 2026-11-15-lanes-simulations %})

A lane-based tactical RPG inspired by *Grand Kingdom*. Units fight across three lanes, spend separate **Move** and **Action** gauges, and follow a rock-paper-scissors triangle of melee, ranged, and magic, with timing bars on every attack. You hire and level a roster of mercenaries across six classes, build bonds between them, equip them from the armoury, and take contracts from the guild. A ten-mission story crosses three regions on an overworld board, with siege engines, barricades, and traps along the way. Battles play out on a Three.js stage with rigged 3D characters, and there is controller support. Its balance is tuned with a battle simulator that plays thousands of games headless.

**Status:** playable single-player, with a full campaign, progression, and gear. Achievements are next. There are no accounts or online battles yet.

### Attrition

[**Play it**](https://cboler.github.io/war-of-attrition-game/) · [**Test it on Android**]({{ '/attrition-testers/' | relative_url }}) · [The full story]({{ '/attrition-development/' | relative_url }})

A card game that started as a variation on War, played with friends and an ordinary deck. It has its own series of posts covering the rules, the development history, the Monte Carlo analysis, and the telemetry, so it doesn't need much of a blurb here. Start at [**Developing Attrition**]({{ '/attrition-development/' | relative_url }}).

**Status:** playable in your browser; Android closed test open to anyone, ahead of a Google Play release.

### Moss & Ember

[**Play it**]({{ '/docs/moss-and-ember/' | relative_url }}) · [The post]({% post_url 2026-09-05-moss-and-ember %})

A small Zelda-style action RPG that came out of one short prompt and one even shorter follow-up. It has two areas, a sword, some magic, and a temple boss.

**Status:** a finished little prototype.

---

## Tools and learning

### Interactive Math & History

[**Open it**](https://cboler.github.io/interactive-math-history/) · [Source](https://github.com/cboler/interactive-math-history)

A math curriculum for kids that starts from the human story behind each idea. Addition begins with a notched bone from Central Africa, and fractions begin with an Egyptian papyrus. Every lesson has a photo of a real artifact and a "How do we know?" card that says plainly how sure historians are. Hands-on SVG labs (a number line, a balance scale, a bread slicer, compass and straightedge) let you try the idea yourself, and the Unit 1 and 2 arithmetic games hand out stars.

**Status:** very much a **work in progress**. Eight lessons exist so far, from addition through the first proof in Euclid's *Elements*. The content is still growing, and it will change a lot.

### Materials Coverage Atlas

[**Open it**](https://cboler.github.io/materials-coverage-atlas/) · [Source](https://github.com/cboler/materials-coverage-atlas) · [The post]({% post_url 2026-10-23-materials-coverage-atlas %})

An interactive map of all 154,377 materials in the [Materials Project](https://materialsproject.org), an open database of computer-simulated crystals. Similar materials sit close together, and overlays show where the database's data runs thin. Only about 8% of entries have computed stiffness, and the gaps cluster around cement and stone rather than steel. Construction materials like calcite, gypsum, quartz, and iron are pinned as landmarks, each with a list of its nearest neighbors.

**Status:** working and published, built from Materials Project version 2026.09.28. The categories are documented rules of thumb, not property predictions.

### Frame / Field (FMV visualizer)

[**Open it**](https://cboler.github.io/fmv-visualizer/) · [Source](https://github.com/cboler/fmv-visualizer)

A viewer for full-motion video with geospatial telemetry. Load a video and its flight log (CSV, JSON, or DJI-style SRT), and Frame / Field plays them in sync. You see a heads-up display of heading, pitch, roll, and altitude, plus a map with the vehicle's route and a camera field-of-view cone. A built-in 30-second synthetic coastal survey lets you try everything without your own files.

Your video and telemetry never leave your browser. Nothing is uploaded, and the map tiles are optional.

**Status:** working and published. The map's field-of-view cone is an illustrative sector, not a ground-coverage calculation, and it isn't meant for navigation. Some firmware-specific log formats aren't supported yet.

### Baseball Coach Helper and Baseball Practice Helper

[**Coach Helper**](https://cboler.github.io/baseball-coach-helper/) · [**Practice Helper**](https://cboler.github.io/baseball-practice-helper/)

Two takes on the same batting-practice spray-chart spec: tap where the ball landed, then review each hitter's tendencies later. Both were built from the same specification by different coding agents, and the post [**One Baseball Problem, Two AI Apps**]({% post_url 2026-09-06-one-baseball-problem-two-ai-apps %}) compares them.

### Angular PWA Starter

[**Live demo**](https://cboler.github.io/angular-pwa-starter/) · [Source](https://github.com/cboler/angular-pwa-starter) · [The post]({% post_url 2026-09-06-angular-pwa-starter %})

The GitHub template repository I use to start new Angular PWAs. It has the service worker, manifest, Pages deployment, and test plumbing already wired up. Frame / Field and the Materials Coverage Atlas started from it.

---

## Keeping this current

New projects will be added here, and entries will be reworded when their status changes. If you notice something that's out of date, tell me.

— Chris
