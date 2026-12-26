---
layout: single
title: "Beyond the Fissure on the Master System and the Game Gear"
permalink: /beyond-the-fissure/on/mastersystem-gamegear/
group: mastersystem-gamegear
author_profile: true
toc: true
toc_label: "On this page"
excerpt: "Two consoles, one Z80 engine, eight kilobytes of memory, and a page of the game needs thirty-two."
header:
  teaser: /images/2026/12/fissure/on/gamegear-chase.png
  og_image: /images/2026/12/fissure/on/gamegear-chase.png
---
{% include fissure/style.html %}

These two are nearly the same machine, so they have the same engine and are told together. It is our own.

## What makes these special

A Z80 at 3.58 MHz cannot work out polygons and paint them in time. So it doesn't. **Every shape is drawn on my PC when the cartridge is made**, once for each of the eight ways it can lie across the tiles, and the ones that grow or shrink in many sizes. The console only puts them together.

The game's script is not read step by step either. It is **translated into Z80 code**, and the cartridge runs that.

That makes the full game 4 MB, the most that Sega's mapper can reach. The demo is 2.

## What was hard

**Memory.** One page of the game's picture is 32 KB, and there are four. The console has 8 KB for everything. The cartridge brings another 32 KB, and even that holds only a quarter of the pixels: the picture is 160x100, half the size each way.

**Knowing what not to draw.** The engine keeps a list of the shapes in the picture. For the next one it compares the lists, repaints only the boxes that differ, and sends only the tiles that changed.

**Changing the scene.** Everything is new at once, and it does not fit into the pause between two pictures. Most of the new scene is now loaded behind the old one. Some changes still show black for a moment.

**Thin lines.** At half the size some of them are gone. Where there was a fine grid, there may be stripes.

The downloads are the **demo**: the prologue and the first stage. What this page tells is about the full game, which works in the same way.

{% include fissure/itch.html %}

## Master System
{: #mastersystem}

{% include fissure/console.html console="mastersystem" clip="mastersystem" %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/mastersystem-ring.png" alt="The laboratory of the prologue, on the Master System" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/mastersystem-grass.png" alt="The triceratops in the long grass, on the Master System" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/mastersystem-eye.png" alt="Something has noticed, on the Master System" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/mastersystem-chase.png" alt="The raptor chase, on the Master System" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/mastersystem-title.png" alt="The title, on the Master System" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The Master System is the NES's old rival, and it was the harder one for colour, against what I expected.

### Easy and hard

**Easy:** putting many colours next to each other. A tile can have all 16, where a NES tile has three and a background.

**Hard:** *which* colours. There are only 64 to choose from. Browns turn red or grey, and a dusk becomes a good deal louder than I drew it. I tried choosing a scene's colours together, so that they keep their distance from each other. They did, and it no longer looked like the scene. So each one is simply the nearest there is.

**What I would still like:** a larger picture. For now it is the Game Gear's, in the middle of the television with a wide border.

It runs at about 90% of full speed over the whole game.

## Game Gear
{: #gamegear}

{% include fissure/console.html console="gamegear" clip="gamegear" %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/gamegear-ring.png" alt="The laboratory of the prologue, on the Game Gear" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gamegear-grass.png" alt="The triceratops in the long grass, on the Game Gear" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gamegear-eye.png" alt="Something has noticed, on the Game Gear" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gamegear-chase.png" alt="The raptor chase, on the Game Gear" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gamegear-title.png" alt="The title, on the Game Gear" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

Inside, this is a Master System with a small screen and a larger box of paints. There are 4096 colours, exactly as many as on the Amiga, so our palettes could be taken over as they are. For this game that is worth more than anything else the two differ in.

### Easy and hard

**Easy:** the colours, and the size. The picture fills the screen from side to side.

**Hard:** seeing the hero. In the wide scenes he is a few pixels tall.

It runs at about 90% of full speed over the whole game, in an emulator. I have not tried it on a real one.

{% include fissure/console-foot.html %}
