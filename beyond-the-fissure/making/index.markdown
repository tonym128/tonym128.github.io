---
layout: single
title: "Making a Game for a Machine from 1991"
excerpt: "The first attempt at Beyond the Fissure, why nothing in it moved, and how the engine of Another World turned out to be the best tool for the job."
author_profile: true
permalink: /beyond-the-fissure/making/
toc: true
toc_label: "On this page"
header:
  teaser: /images/2026/12/fissure/poster.jpg
  overlay_image: /images/2026/12/fissure/poster.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/poster.jpg
---
{% include fissure/style.html %}
In 1991 Éric Chahi made *Another World* nearly alone. To do it he invented a machine: a small virtual computer with 64 threads, 256 variables and some 27 instructions, one of which draws a polygon. The game is a program for that computer. Whoever wanted the game on another console only had to write the computer again.

I have done that a few times by now, on an [ESP32]({% post_url 2026-08-26-porting-another-world-to-esp32-50fps-vector-graphics-capacitive-touch %}) and on the [NES]({% post_url 2026-12-21-porting-another-world-to-nes-6502-mmc5 %}). After the second one the question was obvious. If I have the machine, why am I only running somebody else's game on it?

## The idea

Three things were there from the start:

- **A chase through a tunnel**, orange uniforms behind you, that ends in front of something that should not exist.
- **The world on the other side**, sixty-six million years early, and very large.
- **No words.** *Another World* never explains itself. It shows you a thing, lets it kill you, and trusts you to work it out.

What is behind the wound in time is a machine that has learned to hold it open. Whoever goes through wears a crimson suit with a triangle on the sleeve, split in two. That is as much as I will tell you, and more than the game does.

## The first attempt

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/first/scene1.png" alt="The first forest" width="640" height="400" loading="lazy"><figcaption>The first forest</figcaption></figure><figure><img src="/images/2026/12/fissure/first/scene2.png" alt="The first vine" width="640" height="400" loading="lazy"><figcaption>The first vine</figcaption></figure><figure><img src="/images/2026/12/fissure/first/scene4.png" alt="The first valley, with an empty sign" width="640" height="400" loading="lazy"><figcaption>The first valley, with an empty sign</figcaption></figure></div>

This is the first version, from September. There are shapes that suggest a person, a forest and an animal with legs like a table.

It got better:

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/first/i1.png" alt="The forest again" width="640" height="400" loading="lazy"><figcaption>The forest again</figcaption></figure><figure><img src="/images/2026/12/fissure/first/i4.png" alt="The valley, and a title" width="640" height="400" loading="lazy"><figcaption>The valley, and a title</figcaption></figure><figure><img src="/images/2026/12/fissure/first/room0.png" alt="The first stage: the run" width="640" height="400" loading="lazy"><figcaption>The first stage: the run</figcaption></figure><figure><img src="/images/2026/12/fissure/first/room1.png" alt="The first stage: the duck" width="640" height="400" loading="lazy"><figcaption>The first stage: the duck</figcaption></figure></div>

Then it lay there until December, when I asked for an honest look at it. The answer was not kind:

- **Nothing moved.** The hero stood at the same spot, 160 by 100, for the whole stage. The run was one picture, held.
- **It was silent.** The instruction for sound was there, and nobody ever used it.
- **One stage of seven** existed.
- **All tests passed.** They checked variables. None of them looked at the screen.

## Stay or go

The sensible advice was to move to a modern engine such as Godot. I did not want that. I really wanted it to run on the Another World engine, and that turned out to be the best decision of the project.

The weak parts were the drawings, the movement and the script. The engine was fine: it had moved people convincingly in 1991. So the engine stayed, and nearly everything on top of it was thrown away.

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/game/tunnel.png" alt="The same idea, in December: the tunnel" width="640" height="400" loading="lazy"><figcaption>The same idea, in December: the tunnel</figcaption></figure><figure><img src="/images/2026/12/fissure/game/vista.png" alt="The valley" width="640" height="400" loading="lazy"><figcaption>The valley</figcaption></figure><figure><img src="/images/2026/12/fissure/game/leap.png" alt="A run and a leap" width="640" height="400" loading="lazy"><figcaption>A run and a leap</figcaption></figure><figure><img src="/images/2026/12/fissure/game/title.png" alt="The title" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

## What the old machine is good at

**Flat colours are a style and not a lack.** 16 colours at a time, no outlines, depth from light against dark. A palette can be swapped in one instruction. That gives you lightning, nightfall and an alarm for nothing.

**Threads fit stories.** Birds, a waving vine, an animal breathing and the hero each have a small program of their own. A scene is a handful of them, and none has to know about the others.

**Limits end discussions.** A stage's shapes have to fit in 64 KB. When they did not, something had to go, and it was never the thing you would miss.

## The tools we built to make it bearable

Nobody would want to write this by hand twice, so most of the work went into things that the player never sees:

- **A compiler** for the machine's bytecode, written in Python, so that a scene reads like a scene.
- **Drawings and sounds as code.** There is not one picture or sound file in the project. Every animal is a list of points, and every growl a formula. To change the colour of the dusk is to change a number and build again, which takes seconds.
- **Start anywhere.** `--part 16003` opens the game at the next stage. Without it, every change to a late stage would begin with the tunnel.
- **Films and contact sheets.** Every stage can be played by a bot and filmed, and laid out as a sheet of small pictures. Most mistakes jump out at that size.

![The prologue and the first stage as a contact sheet](/images/2026/12/fissure/game/contact-sheet.png){: .btf-pix}
*The prologue and the first stage, one picture every three seconds.*

Two things were added to the engine itself: a flag that draws a shape the other way round, so that a figure facing left need not be stored, and two half-transparent colours. Both came back to bite us on [the original DOS program](/beyond-the-fissure/dos/), which knows neither.

## The square

The best idea came from a complaint. After playing through, my note said that it wasn't clear to me that a rogue AI was holding open a wound in time. It was in my notes, in the story document, and nowhere in the game.

The first proposal was a face for it: one cyan eye at the top of a tower. I thought that was *a bit eye of Sauron*.

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/game/square.png" alt="It has noticed you" width="640" height="400" loading="lazy"><figcaption>It has noticed you</figcaption></figure><figure><img src="/images/2026/12/fissure/game/stone.png" alt="What has been standing there all along" width="640" height="400" loading="lazy"><figcaption>What has been standing there all along</figcaption></figure></div>

So it became the simplest thing a computer can show: **one blinking square that copies itself.** One, two, four, eight. It has one tone, a step higher each time. It says who is there and what it wants, *more of itself*, and it needs no words. It costs four bytes to draw.

That is the version you can play.

{% include fissure/series.html %}
