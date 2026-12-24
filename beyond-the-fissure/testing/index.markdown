---
layout: single
title: "How Do You Know It Looks Right?"
excerpt: "A bot plays the whole game, on machine after machine, and something has to look at the pictures. How Beyond the Fissure is tested, and what slipped through."
author_profile: true
permalink: /beyond-the-fissure/testing/
toc: true
toc_label: "On this page"
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  overlay_image: /images/2026/12/fissure/everywhere.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/style.html %}
The first version of this game passed all its tests. It was one frozen picture of somebody running. The tests asked the engine for its variables, and the variables were fine.

So the rule since then is: **a test looks at what the player sees.**

## The bot

Each stage has a bot that plays it with the same five buttons as you. It finds the hero on the screen by his colour, which is why nothing else in the game may be that red. Each stage's tests ask the same things:

- Does every danger kill the careless and spare whoever does the right thing?
- Does every gate need its key?
- After a death, does the prompt come, and does a press bring you back?
- Can the bot get to the end without dying, and does the next stage begin where this one stopped?

Joined together, the bots play the whole game from the first step to the last picture. That run is written down: which keys, at which of the game's 50 ticks a second, and what the screen looked like. Everything that follows is built on this one recording.

## One recording, every machine

Every console version is built twice: once for you, and once with that recording inside instead of a controller. The second one plays itself in an emulator without a window. Then five questions are asked:

| | How | Passes |
|---|---|---|
| **Does it start?** | The finished file, 40 seconds | The picture moves, and there is sound |
| **Is the picture right?** | Compared with the PC's, twice a second, over the whole game | At most 3% off on average, and few bad ones |
| **Is the sound right?** | Whether it gets loud and quiet at the same moments | 0.6 of 1; most have 0.9 or more |
| **Do the buttons work?** | Somebody presses them on the finished file | All five |
| **Is it fast enough?** | How long the run takes against the PC's | A number for you to judge |

Consoles have fewer pixels, other colours and other ideas about time, so pictures are compared small, at 80 by 50, and matched to the nearest moment.

A new build that differs in a single byte loses its marks and has to earn them again. And every build is made twice, to see that it comes out the same. That alone turned up clocks written into three disc images.

## What it found

- The **PSP** came to a crawl after four seconds. A clock in our engine overflowed.
- The **Nintendo 64** was silent, because nobody had ever handed it a first buffer of sound.
- The **DS** picture was squashed to slightly the wrong height, and the **3DS** one sat a line too low.
- The **32X** froze at the credits. That was the compiler.
- The **3DO** went on humming after a sound had stopped. Its sampler holds on to the last value it gave.
- The **Xbox** stopped after 25 seconds. The clock of its kit counts in numbers so large that they soon no longer fit.

## What it missed

This is the better list.

**The yellow line.** I opened the PlayStation version, and a yellow line ran from the title to the bottom of the screen. The check had passed it: it compares small pictures, and a line one pixel wide vanishes in them.

**The missing hero.** In part of one stage he was invisible on four consoles. He is so small that a picture without him is still 99% right. The check now looks for *him*.

**Fast only where it had been measured.** The first quick SNES version was quick along the recorded run, because its shapes had been prepared for exactly that. Now some tests press keys at random.

**The shadow in mid-air.** At the last chasm of the first stage his shadow lay on nothing. It did so on every machine, and every machine passed: they are compared with the PC version, and the PC version had the same mistake.

**Sound.** The numbers say when it is loud. They do not say whether it is pleasant. For that, somebody has to listen.

## What a computer cannot test

Whether it is clear that you can climb that vine. Whether the knees bend the right way. Whether it is fun. That is [the next article](/beyond-the-fissure/notes/).

{% include fissure/series.html %}
