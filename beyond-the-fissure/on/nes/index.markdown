---
layout: single
title: "Beyond the Fissure on the NES"
permalink: /beyond-the-fissure/on/nes/
console: nes
clip: nes
author_profile: true
excerpt: "The oldest machine on the list: 13 colours, 2 KB of memory, and the same script as the PC."
header:
  teaser: /images/2026/12/fissure/on/nes-chase.png
  og_image: /images/2026/12/fissure/on/nes-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/nes-eye.png" alt="Something has noticed, on the NES" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-chase.png" alt="The raptor chase, on the NES" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-bridge.png" alt="Under the vines, on the NES" width="640" height="400" loading="lazy"><figcaption>Under the vines</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-leap.png" alt="The way out, on the NES" width="640" height="400" loading="lazy"><figcaption>The way out</figcaption></figure></div>

The NES is the oldest console here and the furthest from what this game needs. *Another World* style games are drawn with polygons. The NES has no picture memory to draw a polygon into: it has tiles, and very little time in which to change them.

## What makes this one special

It is not a cut-down game. The cartridge runs the same script as the PC version, tick for tick, on a processor of 1.79 MHz. It stands on my earlier [Another World on the NES]({% post_url 2026-12-21-porting-another-world-to-nes-6502-mmc5 %}): the 6502 interprets the bytecode, works out the polygons, and turns the result into tiles.

- **1 MB cartridge with the MMC5**, the largest and cleverest mapper Nintendo made for the console. It lets nearly every tile on the screen have colours of its own choosing.
- **Up to 13 colours at once**, chosen for each scene before the cartridge is made.
- **27 effects made by hand.** The sound chip has two pulse channels, a triangle, noise and a small sample player. The effects you hear most were written for those, one at a time.

## What it pushes

Everything. A picture is 160x96, in the middle of the screen, because that is about how many tiles can be changed in the time there is. Parts run at 40 to 65% of full speed on average, with moments far below that. That is the honest price of polygons on this machine, and it makes the raptor a little easier to outrun.

## Easy and hard

**Easy:** the script. The virtual machine was already there and did not care whose game it was playing.

**Hard:** colour. A flat-shaded desert at dusk wants many warm tones next to each other, and the NES has few of them and rules about where they may meet. The picture you see is a negotiation between the two.

The recorded playthrough of the whole game takes about 15 minutes here, against 8 and a half on the PC. It gets there: every stage, the ending, and back to the prologue. The pictures and the sound have not been compared with the PC version's yet, only looked at.

{% include fissure/console-foot.html %}
