---
layout: single
title: "Beyond the Fissure on PICO-8"
permalink: /beyond-the-fissure/on/pico8/
console: pico8
clip: pico8
author_profile: true
excerpt: "31 cartridges for a console that never existed."
header:
  teaser: /images/2026/12/fissure/on/pico8-chase.png
  og_image: /images/2026/12/fissure/on/pico8-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/pico8-ring.png" alt="The laboratory of the prologue, on the PICO-8" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/pico8-grass.png" alt="The triceratops in the long grass, on the PICO-8" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/pico8-eye.png" alt="Something has noticed, on the PICO-8" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/pico8-chase.png" alt="The raptor chase, on the PICO-8" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/pico8-title.png" alt="The title, on the PICO-8" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

PICO-8 is a console that somebody imagined: 128x128 pixels, 16 colours, cartridges of 32 KB, and strict limits on purpose. It is made for small games. This is not one.

## What makes this one special

The full game, prologue to ending, is **31 cartridges**. The first is the program, an engine in Lua that reads the same bytecode as the others. The other thirty are its data, squeezed. A part loads in about half a second.

- **The picture** is 128x80, drawn within PICO-8's own limit on work, at 99% of full speed.
- **The colours** are 16 of the 32 that PICO-8 has, chosen anew for every palette of the game, so that two things you must tell apart never become one.
- **The sounds** are PICO-8's own notes, 32 at most for each, made to follow the game's recordings in pitch and loudness.

## Easy and hard

**Easy:** the web version. PICO-8 makes one by itself, and it works with all 31 cartridges.

**Hard:** room. A cartridge's text has limits on everything, and one part of the game needed more space than its addresses could reach. Putting each shape where it is first used solved that, and packed better too.

At this size the finest lines are gone, such as the grid on the globe in the laboratory.

{% include fissure/console-foot.html %}
