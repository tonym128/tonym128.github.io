---
layout: single
title: "Beyond the Fissure on DOS PCs"
permalink: /beyond-the-fissure/on/dos/
console: dos
clip: ega
author_profile: true
excerpt: "Four ways to see one sunset: VGA, EGA, CGA, and in letters."
header:
  teaser: /images/2026/12/fissure/on/ega-chase.png
  og_image: /images/2026/12/fissure/on/ega-chase.png
---
{% include fissure/console.html %}

There are two ways to play this on DOS. One is [the original program of 1991](/beyond-the-fissure/dos/), which you have to bring yourself. This is the other: an engine of our own, in 16 bits, for a 286 or better. The film above is the EGA version.

## The same ten seconds, four times

<video class="btf-video" controls muted loop playsinline preload="metadata" poster="/images/2026/12/fissure/on/dos-four.png" width="1296" height="896"><source src="/images/2026/12/fissure/clips/dos-four.mp4" type="video/mp4"></video>
<p style="font-size:.75em">The raptor chase with a VGA card, an EGA card, a CGA card, and in coloured text (no sound).</p>

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/dos-grass.png" alt="The triceratops in the long grass, VGA" width="640" height="400" loading="lazy"><figcaption>VGA: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ega-grass.png" alt="The triceratops in the long grass, EGA" width="640" height="400" loading="lazy"><figcaption>EGA: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/dos-cga-grass.png" alt="The triceratops in the long grass, CGA" width="640" height="400" loading="lazy"><figcaption>CGA: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/dos-text-grass.png" alt="The triceratops in the long grass, Text" width="640" height="400" loading="lazy"><figcaption>Text: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/dos-title.png" alt="The title, VGA" width="640" height="400" loading="lazy"><figcaption>VGA: the title</figcaption></figure><figure><img src="/images/2026/12/fissure/on/ega-title.png" alt="The title, EGA" width="640" height="400" loading="lazy"><figcaption>EGA: the title</figcaption></figure><figure><img src="/images/2026/12/fissure/on/dos-cga-title.png" alt="The title, CGA" width="640" height="400" loading="lazy"><figcaption>CGA: the title</figcaption></figure><figure><img src="/images/2026/12/fissure/on/dos-text-title.png" alt="The title, Text" width="640" height="400" loading="lazy"><figcaption>Text: the title</figcaption></figure></div>

## VGA: our own colours

On VGA the game looks as it does on the PC of today. The card lets a program choose its own 16 colours, and eight pixels sit in one byte, so it can fill, copy and show by itself.

## EGA: sixteen that somebody else chose

An EGA card at this size has 16 fixed colours: bright, hard ones. Our scenes live from warm tones that lie close together. Taking the nearest one for each turned whole scenes grey, and things vanished into what was behind them.

So a program looked at recorded games: how much of the screen each colour covers, which ones touch, and what moves. Then it chose a set for every scene in which nothing you have to tell apart becomes one. Where it was still wrong, it was put right by eye: tree trunks are brown and not red, and his hair is not blue.

**The better half of the card.** EGA can show 16 of *64* colours, but only with the timing of its text modes, and only on a monitor made for it. Where that works the game uses it, with 175 lines in place of 200. That is what you see in the film.

## CGA: four

A CGA card shows four colours at a time: one of six fixed sets of three, and one more that is free. For every scene the program tries them all, and mixes our 16 colours from patterns of two by two dots. So the grass is pink and the chase is yellow, and you can still see what is going on.

The card has room for only one picture. The pages are in the PC's own memory, and only the lines that changed are sent.

## Text: because it was there

The last one has no graphics at all. It is the whole game in letters and signs, 80 by 50 in 16 colours. Flat areas get a character that mixes to the right shade, and at an edge the game puts the character that has the *shape* of that edge. With an EGA card it has 43 rows, with CGA 25.

I would not start with this one. But it plays from the prologue to the ending, and I like it more than I should.

## Has it been on a real PC?

Not yet. All of them play the recorded game from start to finish at full speed in DOSBox. The numbers above compare each with the colours that were chosen for its card. If you have a 286 in the attic, I would love a photograph.

{% include fissure/console-foot.html %}
