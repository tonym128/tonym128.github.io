---
layout: single
title: "Beyond the Fissure on the Xbox"
permalink: /beyond-the-fissure/on/xbox/
console: xbox
experimental: true
author_profile: true
excerpt: "A PC in a very large box. It froze, then it was silent, and now it plays."
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/console.html %}

The first Xbox is a PC inside: a Pentium III and an NVIDIA graphics chip. This is the PC version's engine on SDL2, built with [nxdk](https://github.com/XboxDev/nxdk), the open kit that uses none of Microsoft's.

## What makes this one special

It feeds the sound chip by hand. The usual way is to wait until the chip asks for more. This version looks up how far the chip has played, and hands it the next piece in time.

## Easy and hard

**Easy:** compiling for a processor that every PC still understands.

**Hard:** time, and silence.

- **It froze after 25 seconds.** The kit's clock counts in very large numbers, and soon they no longer fit. It jumped back, and the game waited for a moment that would never come. The game uses the console's own clock now.
- **It made no sound.** In the emulator the chip never asks for more, so the usual way stays silent. That is why it is fed by hand.

**If you try it in xemu, you will most likely still hear nothing.** That is [a known gap in the emulator](https://github.com/xemu-project/xemu/issues/1529). We recorded the sound with a special setting, and it is there. It has not been tried on a real Xbox.

{% include fissure/console-foot.html %}
