---
layout: single
title: "Beyond the Fissure on the Sega Saturn"
permalink: /beyond-the-fissure/on/saturn/
console: saturn
clip: saturn
author_profile: true
excerpt: "A crowd of processors, one of which does the work, and a sound chip that needs no help."
header:
  teaser: /images/2026/12/fissure/on/saturn-chase.png
  og_image: /images/2026/12/fissure/on/saturn-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/saturn-ring.png" alt="The laboratory of the prologue, on the Sega Saturn" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/saturn-grass.png" alt="The triceratops in the long grass, on the Sega Saturn" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/saturn-eye.png" alt="Something has noticed, on the Sega Saturn" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/saturn-chase.png" alt="The raptor chase, on the Sega Saturn" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/saturn-title.png" alt="The title, on the Sega Saturn" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The Saturn is famous for being hard to program: two main processors, two video chips, a sound processor and a few more. This version avoids nearly all of that.

## What makes this one special

One of the two SH-2s runs the script and draws. The picture is a plain bitmap on the background chip, at the full 320x200. The best part is the sound: the chip has 512 KB of its own memory and 32 voices, and **every recording that a part of the game needs fits in there uncompressed**. The game says which sound and how loud, and the chip does the rest by itself. It needs four of its 32 voices, and the sound processor beside it never even starts.

It is our own engine, the one first written for the Mega Drive and then for the Game Boy Advance.

## Easy and hard

**Easy:** the drawing. A processor of 28.6 MHz and a byte for a pixel is plenty: 97% of full speed, with 0.17% of the picture off.

**Hard:** the disc. The kit's own reader fetched zeros, because it reads the drive 16 bits at a time, and what I tested in only answers when asked for 32, as the games of the time did. So this version has its own small reader.

Each part takes one to three seconds to come off the disc, on the last picture of the part before.

{% include fissure/console-foot.html %}
