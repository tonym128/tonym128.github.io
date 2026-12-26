---
layout: single
title: "A New Game on the DOS Program of 1991"
excerpt: "Beyond the Fissure plays on the unmodified program of Another World's DOS demo. What it took, and a table of everything two engines can disagree about."
author_profile: true
permalink: /beyond-the-fissure/dos/
toc: true
toc_label: "On this page"
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  overlay_image: /images/2026/12/fissure/everywhere.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/style.html %}
The game was made for our own copy of the *Another World* machine. That raised a question I could not leave alone: is it really the same machine? There is one way to find out. Take the original program, change nothing in it, and give it our game to play.

It works. Every stage, every death and the ending play on the program from 1991, with about one pixel in a hundred different.

## Two easier engines first

Before DOS there were two modern engines that read the original's files: **rawgl** by Gregory Montoir and Fabien Sanglard's **interpreter**. A converter takes our finished game apart, shapes and script and all, and puts it together again in the original's format. Our own data stays as it is.

If you have rawgl, you can [play the demo on that today](/beyond-the-fissure/play/). The files are there.

## What the two disagreed about

| Ours | The original | So |
|---|---|---|
| Fills any outline | Fills strips between paired points on the left and right | Every shape is turned into the shortest strip that looks the same. Small shapes come out exact. For all of them there is no room |
| Can draw a shape mirrored | Cannot | A mirrored figure is stored as shapes of its own |
| All parts can use the figures of people | Three parts do not load them | See below |
| Pages 2 and 3 are spare | 0 and 3 are | Pictures kept on one page are kept on another |
| Two half-transparent colours | One, which lightens | One becomes black, the other the original's highlight |
| Sounds are bare samples | An 8-byte header, and other rates | Headers added, rates changed, notes translated |
| The program sets the pace | The script does | One variable, set to 25 pictures a second |
| Memory is what it is | 600 KB for a part | 13 of the 81 sounds have a little less treble |

The strips were the largest piece of work. A modern routine fills any outline you give it. The original's is much faster and much pickier: it walks down the left and right sides together, and wants a point on both at every step. A triceratops is not naturally made of those.

## The missing people

The original loads the shapes of its people only for the parts that needed them in 1991. Our prologue, one stage and the ending are in slots that did not. So at first DOS showed us the game with an **invisible hero**.

The way out is a little shameful. The engine never clears the pointer to those shapes. They are always loaded first, so they are always at the bottom of memory. If such a part puts its own people at exactly that place, a pointer that is out of date points at the right thing.

## The program itself

For DOS we used the demo of *Out of This World*. It is not quite the full game's program, and it had surprises of its own:

- It loads those people for even **fewer** parts. The first stage is reached by way of a moment in a later one, only to leave the pointer where we want it.
- It has **527 KB** for a part instead of 600.
- It **plays by itself** until you press a key, from a file of recorded keys. Ours is a recording of nothing.
- It **rounds sizes up** to a multiple of 16 in 16 bits, so a file of nearly 64 KB becomes one of 0. No file of ours is larger than 65,520 bytes now.
- Its list of files has to end in **20 bytes of 255**. A single one was enough for every modern engine.

I had no DOSBox installed. It turned out that Steam puts one next to *Ultimate Doom*, so for a while a game from 2026 ran on a program from 1991, inside a DOS from a shop for games, inside Wine, on Linux.

## Proving it

Playing it through by hand would show that it works once. So a small resident DOS program feeds it the keys of a recorded run and writes down its pictures. A script compares them with ours: each part alone, all deaths, then the whole game in one go. That takes about five minutes. In the last run no picture was more than 3.6% off, and what is off sits on the edges of shapes.

The modern engines take ten seconds for the same.

## Try it

[Take the data](/beyond-the-fissure/play/) and your own copy of the *Out of This World* demo. Put our files over the ones in a **copy** of its folder, and start it in DOSBox. That program is not here, because it is not mine to give. The files here hold our own demo, the first stage. The full game has a set for it too.

## And then a program of our own

Borrowing the old program left two wishes open. You have to bring it yourself, and it only knows the cards of its day in its own way. So there is now [a DOS version of our own](/beyond-the-fissure/on/dos/), which needs nothing else. It runs on VGA, EGA and CGA cards, and for good measure in coloured letters.

The program of the full *Out of This World* should take the other set of files. I have not tried it.

{% include fissure/series.html %}
