---
layout: single
title: "Beyond the Fissure on the Game Boy Advance"
permalink: /beyond-the-fissure/on/gba/
console: gba
clip: gba
author_profile: true
excerpt: "Full speed in your hand: a 240x150 picture on a 16.8 MHz ARM."
header:
  teaser: /images/2026/12/fissure/on/gba-chase.png
  og_image: /images/2026/12/fissure/on/gba-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/gba-ring.png" alt="The laboratory of the prologue, on the Game Boy Advance" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gba-grass.png" alt="The triceratops in the long grass, on the Game Boy Advance" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gba-eye.png" alt="Something has noticed, on the Game Boy Advance" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gba-chase.png" alt="The raptor chase, on the Game Boy Advance" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/gba-title.png" alt="The title, on the Game Boy Advance" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The Game Boy Advance has had *Another World* before: Cyril Cogordan made a homebrew version in the 2000s, and [Fabien Sanglard wrote about it](https://fabiensanglard.net/another_world_polygons_GBA/). Its source can be had, but with no licence that lets anyone build on it. So nothing of it is in here. This is our own engine, which began on the Mega Drive.

## What makes this one special

It is the whole game at 100% speed on a 16.8 MHz processor. The picture is 240x150, the full width of the screen in the game's own shape. What is run most sits in the 32 KB of fast memory, and the pages in the large, slow one. The full game's cartridge is 8 MB, the largest of all.

About 1% of the pictures are left out, in the busiest scenes. The game itself never slows down.

## Easy and hard

**Easy:** after the Mega Drive, nearly everything. A byte for a pixel, more memory, a faster processor.

**Hard:** sound and drawing at once. The mixer has to deliver 304 samples for every picture of the screen, on time, so the drawing is cut into short pieces that let it in.

There was also a bug that every check had let through: in part of one stage the hero was invisible, on this console and three others. Now a check looks for a missing hero.

The original screen has no light and shows colours darker than an emulator does. This version is not adjusted for that.

{% include fissure/console-foot.html %}
