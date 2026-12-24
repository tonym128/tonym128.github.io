---
layout: single
title: "The Same Game, as Photographs"
excerpt: "DLSS 5 on a Radeon card, on Linux, over a game with 16 colours. What a neural renderer can do with a flat triangle, what it cannot, and what we did about it."
author_profile: true
permalink: /beyond-the-fissure/neural/
toc: true
toc_label: "On this page"
header:
  teaser: /images/2026/12/fissure/neural/valley.jpg
  overlay_image: /images/2026/12/fissure/neural/valley.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/neural/valley.jpg
---
{% include fissure/style.html %}
After the NES I wanted to go the other way. NVIDIA's DLSS 5 has a network that does not only sharpen a picture. It lights it again. I have a game made of flat triangles in 16 colours, and a Radeon RX 9070 XT, which is the wrong brand. The question was simple: can it make my game look *real*, while I play it?

<video class="btf-video" controls playsinline preload="metadata" poster="/images/2026/12/fissure/neural/valley.jpg" width="1600" height="500"><source src="/images/2026/12/fissure/neural/compare.mp4" type="video/mp4"></video>
*Left: the game. Right: the same game at the same moment, on the graphics card, at 1080 lines.*

## Running it at all

[DLSSNR-AMD](https://gitlab.com/mochizuki0323/DLSSNR-AMD) by mochizuki0323 is the network written again as Vulkan shaders. That makes it run on a Radeon, on Linux, without Windows or Wine. The weights are NVIDIA's. They are taken out of your own copy of the file, and are not in our project or on this page.

A network wants more than 320x200 pixels, so the engine draws every polygon a second time from the same corners, as large as the window. The original picture is still made, and does not change.

## A drawn triangle stays a triangle

The first result was impressive and disappointing at once. The network is very good at light and at materials. Rock got a surface, and the glow of the ring lay on the floor. But it does not invent: a flat triangle that stands for a leaf becomes a beautifully lit flat triangle.

So the things themselves had to be painted beforehand.

## Painting it

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/neural/ring.jpg" alt="The laboratory" width="640" height="400" loading="lazy"><figcaption>The laboratory</figcaption></figure><figure><img src="/images/2026/12/fissure/neural/grass.jpg" alt="The long grass" width="640" height="400" loading="lazy"><figcaption>The long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/neural/chase.jpg" alt="The way out" width="640" height="400" loading="lazy"><figcaption>The way out</figcaption></figure><figure><img src="/images/2026/12/fissure/neural/title.jpg" alt="The title" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

A second network, **FLUX.2 klein**, runs on the same card and paints from a picture and a description:

- **80 backgrounds.** Each was painted three times from the game's own picture, and the one that kept its edges best was used. What you can stand on is still decided by the game.
- **1,193 figures**: every pose of the hero, every animal, every piece of a scene. People and animals are painted in sheets, many poses at once on a green screen, so that a face stays the same face.
- **Light is not painted.** Portals, beams and sparks are drawn as light, brighter than the screen can show, and they glow on whatever is near.

When the game fades, flashes or turns to night, it only changes its 16 colours. For each painting the engine works out what that change means as light, so a desert painted at noon can be seen at dusk.

## Generalising, and why not

I asked whether we were only replacing pictures with pictures, and whether a network could learn it in general. So we tried that too. A small network of our own trained for 40 minutes on the paintings. It learned moss, rock and glow in rooms it had never seen, at 15 ms a picture. It also looked like an oil painting left in the rain. The paintings won.

## A night of finding faults

Most of the work was not painting but looking. The painter turned backs into faces and birds into dinosaurs. And most faults **did not show in stills at all**: a cliff that changed its looks when the game drew it another way, two halves of a rock that did not match, a line down the screen.

So there are two tools that watch the whole film. One looks for moments where the new picture jumps and the original does not. The other looks for straight lines that the original does not have.

## Does it keep up?

The game makes a new picture about every 40 ms. This is one card, an RX 9070 XT, over a whole playthrough:

| | Average | 95% within | Worst | Over 40 ms |
|---|---|---|---|---|
| Real, 1080 lines | 30 ms | 37 ms | 90 ms | 237 of 12,629 |
| Real, 1440 lines | 45 ms | 55 ms | 114 ms | nearly all |

So yes, at 1080, and no at 1440. When it is late, a picture is left out and the game stays in time.

The second row was measured over the first three minutes only.

## What I think of it

It is astonishing, and it is a different game. The flat version leaves room, and you fill it in. The photographs fill it in for you, and now and then they are wrong. I am glad that both exist, and that F3 switches between them.

{% include fissure/series.html %}
