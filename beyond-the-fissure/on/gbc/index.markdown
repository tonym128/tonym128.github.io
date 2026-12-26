---
layout: single
title: "Beyond the Fissure on the Game Boy Color"
permalink: /beyond-the-fissure/on/gbc/
console: gbc
clip: gbc
author_profile: true
excerpt: "Eight bits, eight sets of four colours, and a cartridge with four pages left in it."
header:
  teaser: /images/2026/12/fissure/on/gbc-chase.png
  og_image: /images/2026/12/fissure/on/gbc-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/gbc-ring.png" alt="The laboratory of the prologue, on the Game Boy Color" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gbc-grass.png" alt="The triceratops in the long grass, on the Game Boy Color" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gbc-eye.png" alt="Something has noticed, on the Game Boy Color" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gbc-chase.png" alt="The raptor chase, on the Game Boy Color" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gbc-title.png" alt="The title, on the Game Boy Color" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The Game Boy Color is the strongest of the 8-bit machines on this list. Its processor can run at 8.4 MHz, and it has 32 KB of memory of its own. For a few hours this page held only my notes on what I expected. Now the game is here.

## What I expected, and what happened

**"Room will be easy."** Half right. The picture has a place in memory, and every tile has *two* places in the video memory. The new ones go where they are not seen, and then all change at once, so nothing tears. But the cartridge is 4 MB, and it is full to the last few pages: 251 of 255 are in use.

**"Colour will be hard."** Yes. A tile can have four colours, from one of eight sets, and our scenes have 16 that meet wherever they like. So my PC works out eight sets for every scene when the cartridge is made. The game keeps its picture with all 16 colours, and small programs made for each scene turn the changed parts into tiles.

**"The sound will be hard."** Yes, and I heard it at once. The first time I played it there was static, it was slow, and the openings of the stages stuck. The music now plays as notes on the one channel that can have a shape of its own, its chords one note after another. The noise channel is left to the noises.

## What makes it special

- **His red suit.** It is small, and it is what you look at. In many scenes the best eight sets had no room for it, and he turned grey. So his pixels count 24 times as much as others when the sets are chosen.
- **Scripts as programs.** As on the [Master System](/beyond-the-fissure/on/mastersystem-gamegear/#mastersystem), where this engine began, the game's script is translated into the console's own code, and the shapes are drawn when the cartridge is made.

It runs at 95% of full speed over the whole game. The busiest rooms show fewer pictures, but the game stays in time. At 160x100 the finest lines can be lost.

{% include fissure/console-foot.html %}
