---
layout: single
title: "Beyond the Fissure on the CHGame"
permalink: /beyond-the-fissure/on/chgame/
console: chgame
clip: chgame
author_profile: true
excerpt: "20 KB of memory. The whole game. Full speed."
header:
  teaser: /images/2026/12/fissure/on/chgame-chase.png
  og_image: /images/2026/12/fissure/on/chgame-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/chgame-ring.png" alt="The laboratory of the prologue, on the CHGame" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/chgame-grass.png" alt="The triceratops in the long grass, on the CHGame" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/chgame-eye.png" alt="Something has noticed, on the CHGame" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/chgame-chase.png" alt="The raptor chase, on the CHGame" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/chgame-title.png" alt="The title, on the CHGame" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The CHGame is a small open handheld around the CH32X035, a small microcontroller. It has 48 MHz, **20 KB of memory** and 62 KB for the program. It already has [a collection of my games]({% post_url 2026-12-15-chgame-uber-console-on-sovereign-forge %}). This one should not fit.

## What makes this one special

The PC version of the game's data is 2.6 MB, and a single picture at 320x200 with 16 colours takes 32 KB, more than all the memory there is. So:

- **The picture is 128x80**, in the middle of the 128x128 display. Outlines are thinned to suit.
- **The program is about 20 KB.** Everything else is one file of 700 KB on the SD card.
- **Flash as a cache.** What a scene needs is read from the card into the flash that the program leaves free, and what was used longest ago makes way.
- **One background and one picture** fit in memory. The other pages are put away in flash as well.

It runs at 24.7 to 25 pictures a second. The longest pause in the whole game is 0.19 seconds.

## The proof

In the tests, **every variable of the game is the same as on the PC after every tick**, in all eight parts. It is the same game, in 20 KB.

## Easy and hard

**Easy:** the buttons.

**Hard:** everything that had to be put away in time and fetched back. And the buzzer: effects are beeps, and the music is a single voice.

The demo is also in the **CHGame Uber Console**, where you can play it in the browser: press left once from the first game. It has been tested in the emulator, not yet on a real handheld.

{% include fissure/console-foot.html %}
