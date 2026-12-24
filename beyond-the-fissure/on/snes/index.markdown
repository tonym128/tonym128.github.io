---
layout: single
title: "Beyond the Fissure on the Super Nintendo"
permalink: /beyond-the-fissure/on/snes/
console: snes
clip: snes
author_profile: true
excerpt: "Two cartridges: one with a second processor in it, and one that does it all alone."
header:
  teaser: /images/2026/12/fissure/on/snes-chase.png
  og_image: /images/2026/12/fissure/on/snes-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/snes-ring.png" alt="The laboratory of the prologue, on the Super Nintendo" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/snes-grass.png" alt="The triceratops in the long grass, on the Super Nintendo" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/snes-eye.png" alt="Something has noticed, on the Super Nintendo" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/snes-chase.png" alt="The raptor chase, on the Super Nintendo" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/snes-title.png" alt="The title, on the Super Nintendo" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

There are two versions here. One is for a cartridge with an **SA-1**, a second and faster processor of the same family that Nintendo put into some games. The other is for a **plain cartridge**, where the console's own 65816 does everything.

The inspiration was [Fabien Sanglard's article](https://fabiensanglard.net/another_world_polygons_SNES/) about the 1992 version, which Rebecca Heineman made by rewriting the engine for this processor by hand. No source for it is public that I could find, so ours is written from nothing: more than 5,000 lines of assembly.

## What makes this one special

**With the SA-1**, the two processors share the work. The SA-1 runs the script and draws into the cartridge's memory. The console's own processor copies finished pictures to the screen, reads the controller and keeps the sound fed. It runs at 97 to 98% of full speed.

**Without it**, the first attempt ran at 44%, and the sound broke up. What saved it was drawing less:

- Most shapes are drawn when the cartridge is made.
- The pages that take turns on the screen remember what they were made from. Only the tiles where something is different get their background and shapes again.
- Each sound has the lowest rate that keeps it whole, up to 8,000 samples a second, because the sound chip has 64 KB for everything.

It now runs at 97%. It shows about 18 pictures a second of the game's 25, and in the busiest late scenes between 6 and 12. The game itself stays in time.

## Easy and hard

**Easy:** colour. The SNES has 32,768 of them, so the 16 in a palette come out very close.

**Hard:** everything about moving pixels. A tile here keeps its colours in four separate layers of bits, so one pixel is spread over four bytes. The picture is 224x160, and the 4 MB of the plain cartridge are full. More speed would need a bigger cartridge, or the chip.

**Harder than expected:** speed off the beaten path. The first fast version was only fast along my recorded playthrough. With random keys it fell to 5 pictures a second in one place. That place now does about 17.

{% include fissure/console-foot.html %}
