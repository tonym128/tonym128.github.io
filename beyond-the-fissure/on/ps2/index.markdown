---
layout: single
title: "Beyond the Fissure on the PlayStation 2"
permalink: /beyond-the-fissure/on/ps2/
console: ps2
experimental: true
author_profile: true
excerpt: "It sat here untested. Then it ran, and four things were wrong."
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/console.html %}

The most sold console there has been, and for a long time one of the least tested versions here. It is the PC version's engine on SDL2, in 1.7 MB.

## Built is not the same as working

The emulator for this console, [PCSX2](https://pcsx2.net/), wants the BIOS of a real one. Until I had that set up, this page said that the file was built and had never been started, and that it would probably work: the same engine runs start to finish on the PSP, the Wii and the GameCube.

It did start. This is what the first run showed:

- **Half a minute of black.** Before the game began, 31 seconds went by while the library waited for the disc drive, the USB ports and a hard disk. The game uses none of them. Now it takes 2 seconds.
- **Colours twice as bright.** On most graphics chips 255 means "leave the colour as it is". On this one that number is 128.
- **A tenth of a second of sound, over and over.** The game's own loop was marked as more urgent than the sound, so the sound never got its turn to fetch the next piece.
- **A picture 16 lines too low.**

None of these shows up when you compile. That is why the pages for the other untested versions say so in bold.

## Now

The recorded run of the whole game plays from start to finish at full speed, and its pictures match the PC version. It has not been on a real console yet. If you have a PlayStation 2 that runs homebrew, tell me what you see.

## Easy and hard

**Easy:** compiling. **Hard:** everything that compiling does not tell you.

{% include fissure/console-foot.html %}
