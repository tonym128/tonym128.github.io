---
layout: single
title: "Coming Next"
permalink: /beyond-the-fissure/on/coming-next/
group: coming-next
author_profile: true
toc: true
toc_label: "On this page"
excerpt: "EGA, Master System, Game Gear and Game Boy Color: what I expect, before I know better."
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

## Master System
{: #mastersystem}

{% include fissure/soon.html console="mastersystem" %}

Sega's 8-bit console has a Z80 at 3.58 MHz and 8 KB of memory. It is the NES's old rival, and the [NES version](/beyond-the-fissure/on/nes/) shows what to expect: it can be done, and it will not be fast.

### What I expect

**Easier than on the NES:** colour. Each tile can have 16 colours, not three and a background. The palette has 64 to choose from.

**Hard:** moving the picture. There is nothing to draw in, only tiles. The video chip has 16 KB for them, not even enough for a full screen of tiles that are all different. So the picture will be smaller, and only the tiles that changed will be sent.

**Hardest:** memory. One page of the game's own picture is 32 KB, and there are four. The console has 8 KB for everything. Whatever can be drawn ahead of time has to be in the cartridge.

### The plan

One engine for this and the [Game Gear](/beyond-the-fissure/on/coming-next/#gamegear), as they are nearly the same machine inside. The shapes are drawn on my PC when the cartridge is made, as on the [Mega Drive](/beyond-the-fissure/on/megadrive/) and the [plain SNES cartridge](/beyond-the-fissure/on/snes/).

## Game Gear
{: #gamegear}

{% include fissure/soon.html console="gamegear" %}

Inside, the Game Gear is a Master System with a small screen and a larger box of paints. That is a very good trade for this game.

### What I expect

**Easy:** the size. The screen is 160 pixels wide and 144 high. The whole picture fits into the video memory with no tile used twice, which the Master System cannot do.

**Easy, for once:** colour. There are 4096 to choose from, exactly as many as on the Amiga, so our palettes can be taken over as they are.

**Hard:** everything else is as on the [Master System](/beyond-the-fissure/on/coming-next/#mastersystem): a Z80 at 3.58 MHz and 8 KB of memory. The hero will also be very small.

### The plan

The same engine as the Master System's, with another window and other colours. This one will probably come first, because its picture is the smaller of the two.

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
