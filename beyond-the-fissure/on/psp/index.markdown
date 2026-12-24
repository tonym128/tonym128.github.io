---
layout: single
title: "Beyond the Fissure on the PSP"
permalink: /beyond-the-fissure/on/psp/
console: psp
clip: psp
author_profile: true
excerpt: "Too slow, then far too fast: a story about a clock."
header:
  teaser: /images/2026/12/fissure/on/psp-chase.png
  og_image: /images/2026/12/fissure/on/psp-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/psp-ring.png" alt="The laboratory of the prologue, on the PSP" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/psp-grass.png" alt="The triceratops in the long grass, on the PSP" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/psp-eye.png" alt="Something has noticed, on the PSP" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/psp-chase.png" alt="The raptor chase, on the PSP" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/psp-title.png" alt="The title, on the PSP" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The PSP has a wide, bright screen and 333 MHz. This is the PC version's engine on SDL2, scaled to 435x272.

## What makes this one special

It found a real bug in my own engine. After about four seconds the game slowed to a crawl. The clock counted in units so small that a 32-bit number ran over, and the engine then thought it was hopelessly early. No PC had ever shown it.

The fix went into the engine that all versions share. Then I rebuilt the PSP version, and it ran much too fast, because the build had left out the change that was not yet saved in git. The build now warns about that.

It matches the PC version's sound better than any other (0.99, where 1 is the same) and runs at exactly full speed.

## Easy and hard

**Easy:** the game itself. **Hard:** time.

PPSSPP on your own computer or phone runs it with ease.

{% include fissure/console-foot.html %}
