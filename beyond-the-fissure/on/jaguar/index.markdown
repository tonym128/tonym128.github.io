---
layout: single
title: "Beyond the Fissure on the Atari Jaguar"
permalink: /beyond-the-fissure/on/jaguar/
console: jaguar
clip: jaguar
author_profile: true
excerpt: "Five processors, and the art is in deciding which one does what."
header:
  teaser: /images/2026/12/fissure/on/jaguar-chase.png
  og_image: /images/2026/12/fissure/on/jaguar-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/jaguar-ring.png" alt="The laboratory of the prologue, on the Atari Jaguar" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/jaguar-grass.png" alt="The triceratops in the long grass, on the Atari Jaguar" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/jaguar-eye.png" alt="Something has noticed, on the Atari Jaguar" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/jaguar-chase.png" alt="The raptor chase, on the Atari Jaguar" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/jaguar-title.png" alt="The title, on the Atari Jaguar" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

Atari's last console came out in 1993 and called itself the first with 64 bits. Inside is an ordinary 68000, meant to keep an eye on things, and four more processors on two chips of Atari's own. Few games ever got all of them to work together.

## What makes this one special

Everybody has a job:

- **The 68000** runs the script.
- **The graphics processor** works out where each line of a shape begins and ends.
- **The blitter** fills those lines.
- **The object processor** shows the finished page where it lies.
- **The sound processor** mixes the four voices.

The picture is the full 320x200.

## Easy and hard

**Easy:** the start. The engine came over from the [Amiga version](/beyond-the-fissure/on/amiga/), as both have a processor of the same family.

**Hard:** the wires between the parts. The 68000 was too slow when it read its program from the cartridge, so the engine moves into memory first and runs there. After that it was still too slow at working out lines, so the graphics processor took that over.

The full game runs at 97% of full speed, with no picture missing. That is an emulator's word, with its timing set as close to the real machine as it goes. A real Jaguar may see it differently.

{% include fissure/console-foot.html %}
