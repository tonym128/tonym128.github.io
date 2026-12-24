---
layout: single
title: "Beyond the Fissure on the Sega 32X"
permalink: /beyond-the-fissure/on/32x/
console: 32x
clip: 32x
author_profile: true
excerpt: "A doomed add-on with two fast processors, and a compiler bug that froze the credits."
header:
  teaser: /images/2026/12/fissure/on/32x-chase.png
  og_image: /images/2026/12/fissure/on/32x-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/32x-ring.png" alt="The laboratory of the prologue, on the Sega 32X" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/32x-grass.png" alt="The triceratops in the long grass, on the Sega 32X" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/32x-eye.png" alt="Something has noticed, on the Sega 32X" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/32x-chase.png" alt="The raptor chase, on the Sega 32X" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/32x-title.png" alt="The title, on the Sega 32X" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The 32X was the add-on that turned a Mega Drive into something nearly as fast as the next generation, for the few months before that generation arrived. It has two SH-2 processors, a frame buffer, and a full 320x200 picture for this game.

This version stands on [AnotherWorld32X](https://github.com/MicroNut99/AnotherWorld32X) by MicroNut99, which brings rawgl to the machine. The credits card at the start names everybody whose code is in it.

## What makes this one special

It started at 76% of full speed and is now at 99%, with the picture almost identical to the PC version: 0.18% off. Four things did it:

- **Only what changed** is copied and converted, block by block, instead of 64,000 pixels for every picture.
- **Eight pixels at a time.** Shapes used to be filled two at a time.
- **Fast memory.** The inner loops run from SDRAM, because reading them from the cartridge is slow.
- **Late pictures are made good** by the next ones. Before, one slow picture put the game behind for ever.

The second processor was already doing the sound, which is why this version never needed a driver of its own.

## Easy and hard

**Easy:** the picture. A frame buffer with a byte for a pixel, after the tiles of the Mega Drive, is a holiday.

**Hard:** the compiler. The game froze at the credits card, and the fault was in the compiler I had built for it, not in the game. After a patch and a rebuild it ran straight through. I would not have looked there first, and did not.

{% include fissure/console-foot.html %}
