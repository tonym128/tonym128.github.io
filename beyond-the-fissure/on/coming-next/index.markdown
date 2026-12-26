---
layout: single
title: "Coming Next"
permalink: /beyond-the-fissure/on/coming-next/
group: coming-next
author_profile: true
toc: true
toc_label: "On this page"
excerpt: "EGA and Game Boy Color: what I expect, before I know better."
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/style.html %}

There is nothing to play here yet. These are my notes from before the start: what I expect to be easy, what I expect to be hard, and the plan. When a version is ready, it moves to a page that says how wrong I was.

## DOS with an EGA card
{: #ega}

{% include fissure/soon.html console="ega" %}

The [DOS version](/beyond-the-fissure/dos/) runs on the program of 1991. It shows its best on a VGA card, which lets a game choose its own colours. Many PCs of the time still had the card from before: EGA.

### What I expect

**Easy:** the size and the number. 320x200 with 16 colours is exactly what the game draws.

**Hard:** *which* 16. At this size an EGA screen of the time shows the same 16 for every game: bright, hard ones that IBM picked. Our scenes live from warm tones that are close to each other. A sunset out of brown, light red and yellow needs choosing by eye.

The DOS files already have colours for this card. My program picked the nearest of the 16 for each of ours, one by one, and never looked at the picture. It shows.

### The plan

Palettes of their own for this card, chosen scene by scene so that nothing you have to tell apart becomes one. Later cards and screens can show 16 of 64 colours. Where that works, they should get the better set.

## Game Boy Color
{: #gbc}

{% include fissure/soon.html console="gbc" %}

The Game Boy Color is the strongest of the 8-bit machines on this list. Its processor can run at 8.4 MHz, it has 32 KB of memory of its own, and it can send tiles to the screen by itself while the program does something else.

### What I expect

**Easy:** room. A picture of 160 pixels in width fits in memory and twice in the video memory. One can be built while the other is on show, so nothing should tear.

**Hard:** colour, in an odd way. There are 32,768 of them, but a tile can only have four, from one of eight sets. Our scenes have 16, and they meet wherever they like. On the [NES](/beyond-the-fissure/on/nes/) that was the hardest part, and here it will be again, with somewhat more freedom.

**Hard:** the sound. There are two channels of beeps, one of noise, and one that can play very short recordings. The game's own recordings have to be made over for that.

### The plan

Sets of colours chosen for every scene when the cartridge is made, as on the NES, and shapes drawn ahead of time, as on the Mega Drive.

{% include fissure/console-foot.html %}
