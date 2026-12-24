---
layout: single
title: "Beyond the Fissure on the Nintendo 3DS"
permalink: /beyond-the-fissure/on/3ds/
console: 3ds
clip: 3ds
author_profile: true
excerpt: "Pixel for pixel on the upper screen, which lies on its side."
header:
  teaser: /images/2026/12/fissure/on/3ds-chase.png
  og_image: /images/2026/12/fissure/on/3ds-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/3ds-ring.png" alt="The laboratory of the prologue, on the Nintendo 3DS" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/3ds-grass.png" alt="The triceratops in the long grass, on the Nintendo 3DS" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/3ds-eye.png" alt="Something has noticed, on the Nintendo 3DS" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/3ds-chase.png" alt="The raptor chase, on the Nintendo 3DS" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/3ds-title.png" alt="The title, on the Nintendo 3DS" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The upper screen of the 3DS is 400 pixels wide and 240 high, so the game's 320x200 fits without any scaling. Every pixel of the game is a pixel of the screen.

## What makes this one special

It is exact: 0.0% off over a whole playthrough, at full speed. It uses [libctru](https://github.com/devkitPro/libctru) directly, with a layer of some 80 lines between the PC version's engine and the console.

No, it is not in 3D. Every room is made of flat layers, so it could be, one day.

## Easy and hard

**Easy:** it was the first of its batch to run, on the first try.

**Hard:** the screen is mounted on its side. Memory runs up the columns and not along the lines, so the picture is written one column at a time from its lower end up. At first the picture sat one line too low, which nobody would have noticed, except the check.

On a real console the sound needs a file with the firmware of its sound processor, which homebrew setups make from the console itself. Without it the game is silent.

{% include fissure/console-foot.html %}
