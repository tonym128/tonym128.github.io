---
layout: single
title: "Beyond the Fissure: Available Now, Everywhere"
excerpt: "A new game on the engine of Another World, for the web, PC, DOS and 29 consoles from the NES to the Switch. Get it where you want it."
author_profile: true
author: tonym128
comments: false
date: 2026-12-26 00:00:00+00:00
header:
  teaser: /images/2026/12/fissure/poster.jpg
  overlay_image: /images/2026/12/fissure/poster.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/poster.jpg
---
{% include fissure/style.html %}
Something is holding a wound in time open. Somebody has to go through it and shut it from the other side.

**Beyond the Fissure** is a short cinematic platformer in flat colours, with no words, one button, and a strong opinion about standing still at the wrong moment. It runs on the virtual machine of Éric Chahi's *Another World* from 1991. And because that machine was made to be carried from computer to computer, it is out today for the web, Windows, Linux, DOS, and **{{ site.data.fissure.ready }} consoles**.

**Get it where you want it.**

<video class="btf-video" controls playsinline preload="metadata" poster="/images/2026/12/fissure/poster.jpg" width="1920" height="1080"><source src="/images/2026/12/fissure/trailer.mp4" type="video/mp4"></video>

<div class="btf-buttons"><a class="btn btn--primary btn--large" href="/beyond-the-fissure/web/">Play the demo now</a><a class="btn btn--info btn--large" href="/beyond-the-fissure/play/">Get the demo for your console</a><a class="btn btn--large" href="https://tonym128.github.io/beyond-the-fissure-demo/">Engines &amp; demo repo</a></div>

{% include fissure/itch.html %}

The demo is the prologue and the whole first stage: a few minutes if you never die. You will die. The later stages are only in the full game, and it comes for all the same systems.

The source code for all of our custom engines, the demo ROMs, repeatable builds, and redistributable Linux libretro emulator cores are published in [beyond-the-fissure-demo](https://github.com/tonym128/beyond-the-fissure-demo) ([project page](https://tonym128.github.io/beyond-the-fissure-demo/)). No game source code is included.

## Every platform

{% include fissure/badges.html %}

A few of the demo cartridges can be played in the browser too: only the ones that run there at full speed.

## The story of making it

I wrote this up as a series, so you can start with the part you care about:

| | |
|---|---|
| [**Making the game**](/beyond-the-fissure/making/) | The first attempt, with pictures, why it did not work, and what a machine from 1991 is still good at |
| [**Onto the DOS program of 1991**](/beyond-the-fissure/dos/) | Running a new game on the unmodified program of the old one, and everything the two disagreed about |
| [**Testing**](/beyond-the-fissure/testing/) | Bots that play the whole game, and how to know that a picture is right on every machine |
| [**Play, note, fix**](/beyond-the-fissure/notes/) | The loop that made it a game: my notes, and what became of them |
| [**Everywhere**](/beyond-the-fissure/everywhere/) | Why port it to everything, how, and the story of each console |
| [**The neural version**](/beyond-the-fissure/neural/) | The same game as photographs, live, with DLSS 5 on a Radeon |

There are no spoilers in any of them. Pictures stop at the title card, which is the end of the first stage.

## What has and has not been tested

Twenty-six of the {{ site.data.fissure.ready }} consoles play the full game and the demo from start to finish in an emulator. The NES version is one of them, and it took me [three tries](/beyond-the-fissure/on/nes/). The [DOS versions](/beyond-the-fissure/on/dos/) do the same on VGA, EGA and CGA cards, and in coloured text. The PS Vita, Wii U and Switch versions are built and have **never been started**. A 3DO version plays to the end as well, but [there is no download of it yet](/beyond-the-fissure/on/3do/). And nothing here has been tried on a real console yet. If you have one, please try it and tell me what you see.

## Thanks

This is a fan-made homage to *Another World* by **Éric Chahi**. Nothing of the original is in it: no program, picture, sound or script. It would not exist without the people who took that game apart and wrote down how it works:

- **Gregory Montoir**, whose [rawgl](https://github.com/cyxx/rawgl) and its forerunners are where nearly every open engine for this game comes from, including parts of ours
- **Fabien Sanglard**, for his [interpreter](https://github.com/fabiensanglard/Another-World-Bytecode-Interpreter) and his [articles on the versions of 1991 to 2005](https://fabiensanglard.net/another_world_polygons/)
- **fgsfds** ([PlayStation](https://github.com/fgsfdsfgs/rawpsx)), **wavemotion-dave** ([Nintendo DS](https://github.com/wavemotion-dave/AnotherWorld-DS)), and **MicroNut99** with **Victor Luchits** and **Chilly Willy** ([32X](https://github.com/MicroNut99/AnotherWorld32X)), whose ports three of these versions stand on
- the people behind SGDK, PSn00bSDK, libyaul, libdragon, KallistiOS, devkitPro, PS2SDK, nxdk, VitaSDK and SDL
- [EmulatorJS](https://emulatorjs.org/), which runs the cartridges in your browser

I made it with Claude Code: I played, took notes and decided, and it wrote most of the code and drew by program.

*The names of consoles belong to their makers, who have nothing to do with this. The little drawings of them are ours.*

{% include fissure/series.html %}
