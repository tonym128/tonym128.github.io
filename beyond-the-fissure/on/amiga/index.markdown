---
layout: single
title: "Beyond the Fissure on the Amiga 1200"
permalink: /beyond-the-fissure/on/amiga/
console: amiga
clip: amiga
author_profile: true
excerpt: "Home. This kind of game began on the Amiga, and this one has come back to it."
header:
  teaser: /images/2026/12/fissure/on/amiga-chase.png
  og_image: /images/2026/12/fissure/on/amiga-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/amiga-ring.png" alt="The laboratory of the prologue, on the Amiga 1200" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/amiga-grass.png" alt="The triceratops in the long grass, on the Amiga 1200" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/amiga-eye.png" alt="Something has noticed, on the Amiga 1200" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/amiga-chase.png" alt="The raptor chase, on the Amiga 1200" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/amiga-title.png" alt="The title, on the Amiga 1200" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

*Another World* came out on the Amiga in 1991, and its engine was made for that machine: four pages to draw on, 16 colours, four voices of sound. Every other version in this list pretends to be an Amiga in some way. This one does not have to.

## What makes this one special

- **The picture is the real one**: 320x200 in 16 of 4096 colours. A page is shown by pointing the display at it, with nothing to copy.
- **The four voices are the sound chip's own.** Nothing is mixed. The chip fetches the recordings from memory by itself.
- **It behaves.** The system stays alive underneath, so Esc brings you back to it.

It wants a plain Amiga 1200 with the 2 MB it was sold with, and a hard disk.

## Easy and hard

**Easy:** the shape of everything. The engine and the machine were made for each other.

**Hard:** speed. The 68020 has a cache of 256 bytes for its program, and code that fits in it runs far faster than code that does not. The part that fills the shapes did not fit. Now it is a set of small loops in assembler, one for each colour, and they do.

The full game runs at 96% of full speed from start to finish, with no picture missing. In places in the last stages it drops to a little under 90%.

{% include fissure/console-foot.html %}
