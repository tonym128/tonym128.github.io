---
layout: single
title: "Beyond the Fissure on the PlayStation"
permalink: /beyond-the-fissure/on/ps1/
console: ps1
clip: ps1
author_profile: true
excerpt: "The console built for polygons, drawing them the old way, and the yellow line I found by playing."
header:
  teaser: /images/2026/12/fissure/on/ps1-chase.png
  og_image: /images/2026/12/fissure/on/ps1-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/ps1-ring.png" alt="The laboratory of the prologue, on the PlayStation" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ps1-grass.png" alt="The triceratops in the long grass, on the PlayStation" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ps1-eye.png" alt="Something has noticed, on the PlayStation" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ps1-chase.png" alt="The raptor chase, on the PlayStation" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ps1-title.png" alt="The title, on the PlayStation" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The PlayStation is remembered for polygons, so it should be the natural home for a game made of nothing else. The twist is that this version does not use them. It stands on [rawpsx](https://github.com/fgsfdsfgs/rawpsx) by fgsfds, which draws each picture in memory with the main processor and then hands it to the graphics chip as a finished picture. The chip only knows its own kind of triangle, and this way the shapes come out exactly as the game asks for them.

## What makes this one special

It is one of the most faithful: 0.15% of the picture is off, in two different emulators. It has the full 320x200 picture and plays the game's own recordings through the sound chip.

The full game's disc is 5.4 MB. A CD holds more than a hundred times that.

## The yellow line

When I played it, a yellow line ran down from the title to the bottom of the screen. The automatic check had passed it, because it compares shrunken pictures, and a line one pixel wide disappears in them.

One of the title's shapes has only two corners. Our engine skips such a thing. The port drew its edge and kept going. It now skips them too, and so does everything else that had the same fault.

## Easy and hard

**Easy:** almost all of it. The port was good, and there is power to spare.

**Hard:** loading. The game was written for data in memory, and a disc is not that. With the loading included it comes to 94 to 97% of full speed.

{% include fissure/console-foot.html %}
