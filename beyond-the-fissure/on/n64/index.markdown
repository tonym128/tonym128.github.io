---
layout: single
title: "Beyond the Fissure on the Nintendo 64"
permalink: /beyond-the-fissure/on/n64/
console: n64
clip: n64
author_profile: true
excerpt: "A console with a graphics chip that this game leaves alone, and a port that had never made a sound."
header:
  teaser: /images/2026/12/fissure/on/n64-chase.png
  og_image: /images/2026/12/fissure/on/n64-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/n64-ring.png" alt="The laboratory of the prologue, on the Nintendo 64" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/n64-grass.png" alt="The triceratops in the long grass, on the Nintendo 64" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/n64-eye.png" alt="Something has noticed, on the Nintendo 64" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/n64-chase.png" alt="The raptor chase, on the Nintendo 64" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/n64-title.png" alt="The title, on the Nintendo 64" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

This version stands on my own [another_64](https://github.com/tonym128/another_64), made with [libdragon](https://github.com/DragonMinded/libdragon).

## What makes this one special

It is the fastest of them all, at 103% of the PC's pace over a whole playthrough. The main processor draws the picture and shows it at 320x200, with nothing asked of the famous graphics chip. The full game's cartridge is 2.9 MB, where the smallest ones sold for the console had 4.

## The bug it found

There was no sound. At first I blamed the emulator. That was wrong: the library asks for more sound only when a buffer has been played, so if nobody ever hands it a first one, it never asks. The port never had. One buffer of silence at the start fixed it, and my older port has had the same fault all along.

## Easy and hard

**Easy:** speed. 93.75 MHz is far more than this needs.

**Hard:** showing it to you. No emulator that runs in a browser managed this cartridge: both that I tried stopped with an error. So this one is a download.

{% include fissure/console-foot.html %}
