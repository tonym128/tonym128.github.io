---
layout: single
title: "Beyond the Fissure on the Mega Drive"
permalink: /beyond-the-fissure/on/megadrive/
console: megadrive
clip: megadrive
author_profile: true
excerpt: "No port existed, so this one has its own engine: 21% of full speed, then 69%, then 99%."
header:
  teaser: /images/2026/12/fissure/on/megadrive-chase.png
  og_image: /images/2026/12/fissure/on/megadrive-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/megadrive-ring.png" alt="The laboratory of the prologue, on the Mega Drive" width="640" height="400" loading="lazy"><figcaption>The laboratory of the prologue</figcaption></figure><figure><img src="/images/2026/12/fissure/on/megadrive-grass.png" alt="The triceratops in the long grass, on the Mega Drive" width="640" height="400" loading="lazy"><figcaption>The triceratops in the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/megadrive-eye.png" alt="Something has noticed, on the Mega Drive" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/megadrive-chase.png" alt="The raptor chase, on the Mega Drive" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/megadrive-title.png" alt="The title, on the Mega Drive" width="640" height="400" loading="lazy"><figcaption>The title</figcaption></figure></div>

The Mega Drive had *Another World* in 1992. I found no engine for it that I could build on, so this version has one of its own, written against [SGDK](https://github.com/Stephane-D/SGDK) after reading [Fabien Sanglard's description of the original](https://fabiensanglard.net/another_world_polygons_Genesis/).

## What makes this one special

The 68000 draws into ordinary memory and the finished picture is copied to video memory in one go. The picture is 208x160, and its bytes already lie in the order of the tiles, so nothing has to be converted on the way.

There is room for three pages in 64 KB. The game uses four. Two of them turned out to be the same thing here, because the page on show already lives in video memory.

## Three steps to full speed

| | Speed | What changed |
|---|---|---|
| First version | 21% | It worked, at two or three pictures a second in busy scenes |
| Second | 69% | What is to be drawn is written down first. If the game runs late, it leaves a picture out, and the script and music go on in time |
| Third | 99% | Most shapes are drawn when the cartridge is made, as small programs that put them straight on the page |

That last step took the slowest scenes from about 250 ms a picture to about 15. It moved the work from the player's 68000 to my PC, which has more time.

## The sound

The music is a chain of short recordings started by the script. In the first versions it stuttered whenever a picture was being copied, because the sound processor could not get at the cartridge. The driver now running on the Z80 is our own: four voices at 8,008 samples a second, mixed 32 ms ahead, so it plays from its own memory while the copy goes on. It has a test that checks every sample.

## Easy and hard

**Easy:** the 68000 itself. It is a pleasant processor, and close to the one the game was first written for in 1991.

**Hard:** the colours. There are 512 to choose from, eight steps for each of red, green and blue, and our palettes are subtle. The dusk is the scene where you can tell.

A few scenes off the recorded path still dip to about 15 pictures a second for a moment.

{% include fissure/console-foot.html %}
