---
layout: single
title: "Beyond the Fissure on the NES"
permalink: /beyond-the-fissure/on/nes/
console: nes
clip: nes
author_profile: true
excerpt: "One console, three cartridges: the port, the rewrite, and the game a NES would have wanted."
header:
  teaser: /images/2026/12/fissure/on/nes-chase.png
  og_image: /images/2026/12/fissure/on/nes-chase.png
---
{% include fissure/console.html %}

<div class="btf-shots"><figure><img src="/images/2026/12/fissure/on/nes-eye.png" alt="Something has noticed, on the NES" width="640" height="400" loading="lazy"><figcaption>Something has noticed</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-chase.png" alt="The raptor chase, on the NES" width="640" height="400" loading="lazy"><figcaption>The raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-bridge.png" alt="Under the vines, on the NES" width="640" height="400" loading="lazy"><figcaption>Under the vines</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-leap.png" alt="The way out, on the NES" width="640" height="400" loading="lazy"><figcaption>The way out</figcaption></figure></div>

The NES is the oldest console here and the furthest from what this game needs. *Another World* style games are drawn with polygons. The NES has no picture memory to draw a polygon into: it has tiles, and very little time in which to change them.

I have now answered that problem three times. All three cartridges play the whole game, prologue to ending, by the game's own rules. What changed each time was the question.

## The same ten seconds, three times

<video class="btf-video" controls muted loop playsinline preload="metadata" poster="/images/2026/12/fissure/on/nes-three.png" width="1568" height="448"><source src="/images/2026/12/fissure/clips/nes-three.mp4" type="video/mp4"></video>
<p style="font-size:.75em">The first, second and third version, from left to right. All three get the same button presses and start at the same moment of the chase. This is the whole screen of the console, at the speed it really runs in an emulator (no sound).</p>

| | First | Second | Third |
|---|---|---|---|
| **The question** | Can it run at all? | How fast can a NES draw it? | What would a NES game do? |
| **The picture** | 160x96, polygons worked out on the console | 160x96, shapes drawn beforehand, put together on the console | fills the screen and scrolls, whole pictures made beforehand |
| **Colours at once** | 13 | 13 | 13, and up to 12 more for the sprites |
| **The script** | interpreted | translated to 6502 code | translated to 6502 code |
| **Cartridge** | 1 MB, MMC5 | 1 MB, MMC5 | 2 MB, MMC5 |
| **The recorded playthrough** (8 and a half minutes on the PC) | about 15 minutes | about 11 minutes | under 9 minutes |

<div class="btf-shots" style="grid-template-columns: repeat(3, 1fr)"><figure><img src="/images/2026/12/fissure/on/nes-v1-grass.png" alt="The long grass, in the first NES version" width="512" height="448" loading="lazy"><figcaption>First: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-v2-grass.png" alt="The long grass, in the second NES version" width="512" height="448" loading="lazy"><figcaption>Second: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-v3-grass.png" alt="The long grass, in the third NES version" width="512" height="448" loading="lazy"><figcaption>Third: the long grass</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-v1-chase.png" alt="The raptor chase, in the first NES version" width="512" height="448" loading="lazy"><figcaption>First: the raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-v2-chase.png" alt="The raptor chase, in the second NES version" width="512" height="448" loading="lazy"><figcaption>Second: the raptor chase</figcaption></figure><figure><img src="/images/2026/12/fissure/on/nes-v3-chase.png" alt="The raptor chase, in the third NES version" width="512" height="448" loading="lazy"><figcaption>Third: the raptor chase</figcaption></figure></div>

## The first: the port

This one stands on my earlier [Another World on the NES]({% post_url 2026-12-21-porting-another-world-to-nes-6502-mmc5 %}). The 6502 reads the same bytecode as the PC version, works out the polygons, and turns the result into tiles, at 1.79 MHz.

It is the purest of the three. Nothing is prepared that the console could do itself, and that is also its price: parts run at 40 to 65% of full speed on average, with moments far below that. It makes the raptor a little easier to outrun.

**What it stands for:** the proof. The virtual machine did not care whose game it was playing, or on what.

## The second: the rewrite

After the [Master System version](/beyond-the-fissure/on/mastersystem-gamegear/#mastersystem) turned out so well, I wanted the NES to have the same. So it got an engine of its own, on the same idea: every shape is drawn on my PC when the cartridge is made, and the script becomes 6502 code. The console compares each picture with the last one, and makes only the tiles that differ.

That brought it to about three quarters of full speed. It also showed me the wall. However clever the engine, it was still painting pixels into tiles, on a machine that was built to never do that. The picture stayed a window in the middle of the screen.

**What it stands for:** the limit. This is about as far as I could take the PC's way of drawing on this console.

## The third: a NES game

So the third one stops drawing. It asks what the NES is good at: large backgrounds of ready-made tiles, smooth scrolling, sprites on top.

When the cartridge is made, my PC plays the game, writes down every picture that comes up, and turns them into tiles, sprites and sets of colours. On the console the game's own scripts still decide everything: where he runs, when the raptor leaps, what a jump costs you. But where the script says "draw these polygons", the engine looks up the picture that goes with them.

- **The whole screen**, scrolling with the hero, who is made of sprites.
- **96% of full speed** over the whole recorded playthrough. The slowest room still runs at two thirds.
- **Music and sounds written for the chip**, the console's channels and the two that the MMC5 adds.
- **No black gaps.** The next scene is loaded behind the one you see, and then they change places in a single picture.

It has its own price. It can only show what was prepared, so if you do something none of my test players ever did, you may see the nearest picture instead of the right one. And at 2 MB it is far bigger than what was sold in 1990.

**What it stands for:** the lesson. The first two asked the NES to be a small PC. This one lets it be a NES.

## Easy and hard

**Easy:** the rules of the game. They came along unchanged, three times.

**Hard:** colour. A flat-shaded desert at dusk wants many warm tones next to each other, and the NES has few of them and rules about where they may meet. The three versions have three different sunsets, and each is a negotiation.

**Hardest:** letting go of the polygons. They are the whole point of a game like this, and the best NES version is the one that does not have any.

## Which one is this?

The download is the **third** version, and so are the film and the pictures at the top. It has a start screen, and the cartridge remembers the stage you reached, also when it is switched off. The first two stay here as the story of how it got there. None of the three has been tried on a real NES so far.

{% include fissure/console-foot.html %}
