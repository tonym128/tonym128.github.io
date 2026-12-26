---
layout: single
title: "Everywhere: One Game, 28 Consoles"
excerpt: "Why port a game to everything from the NES to the Switch, what a console has to be able to do, and the story of each of them."
author_profile: true
permalink: /beyond-the-fissure/everywhere/
toc: true
toc_label: "On this page"
header:
  teaser: /images/2026/12/fissure/everywhere.jpg
  overlay_image: /images/2026/12/fissure/everywhere.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/everywhere.jpg
---
{% include fissure/style.html %}
*Another World* was carried to more machines than almost any game of its time, because it was made for a machine that did not exist. Ours is made for the same one. So the question was never whether it could go somewhere else. It was how far.

![The raptor chase on sixteen machines at the same moment](/images/2026/12/fissure/wall.png)
*The same moment on sixteen machines.*

## What a console has to do

1. **Run the script**: about 27 instructions. Any processor can.
2. **Fill polygons** with 16 colours, 25 times a second. Here it gets interesting.
3. **Play recordings**, four at a time.
4. **Read five buttons.**

The first and last take an afternoon. The second is the whole history of games consoles. Machines up to the early nineties were built to move tiles about and have no picture to draw in. Those of the late nineties have power to spare. From 2000 on, the hard part is not the game but the door: how a home-made program gets in at all.

## Four ways in

| | Consoles |
|---|---|
| **A port that somebody had made**, with our game in it | [PlayStation](/beyond-the-fissure/on/ps1/), [DS](/beyond-the-fissure/on/ds/), [32X](/beyond-the-fissure/on/32x/), and one of my own: [N64](/beyond-the-fissure/on/n64/) |
| **The PC version's engine**, with a thin layer for the console | [Dreamcast](/beyond-the-fissure/on/dreamcast/), [GameCube](/beyond-the-fissure/on/gamecube-wii/#gamecube), [Wii](/beyond-the-fissure/on/gamecube-wii/#wii), [PSP](/beyond-the-fissure/on/psp/), [3DS](/beyond-the-fissure/on/3ds/), [PS2](/beyond-the-fissure/on/ps2/), [Android](/beyond-the-fissure/on/android/), [OUYA](/beyond-the-fissure/on/ouya/), [Xbox](/beyond-the-fissure/on/xbox/), and the untested [Vita](/beyond-the-fissure/on/first-start/#vita), [Wii U](/beyond-the-fissure/on/first-start/#wiiu), [Switch](/beyond-the-fissure/on/first-start/#switch) |
| **An engine of its own**, for one that had none | [NES](/beyond-the-fissure/on/nes/), [Master System and Game Gear](/beyond-the-fissure/on/mastersystem-gamegear/), [Mega Drive](/beyond-the-fissure/on/megadrive/), [Super Nintendo](/beyond-the-fissure/on/snes/), [Game Boy Advance](/beyond-the-fissure/on/gba/), [Saturn](/beyond-the-fissure/on/saturn/), [Amiga 500](/beyond-the-fissure/on/amiga500/) and [1200](/beyond-the-fissure/on/amiga/), [Jaguar](/beyond-the-fissure/on/jaguar/), [3DO](/beyond-the-fissure/on/3do/) |
| **Something else entirely** | [CHGame](/beyond-the-fissure/on/chgame/), with 20 KB of memory, and [PICO-8](/beyond-the-fissure/on/pico8/), which does not exist |

## All of them

<table>
<thead><tr><th>Console</th><th>Year</th><th>Picture</th><th>Speed</th><th>State</th></tr></thead>
<tbody>{% for c in site.data.fissure.consoles %}
<tr><td><a href="{{ c.url }}">{{ c.title }}</a></td><td>{{ c.year }}</td><td>{{ c.picture }}</td><td>{{ c.speed }}</td><td>{% if c.state == "plays" %}plays to the end{% elsif c.state == "partly" %}starts, buttons work{% else %}never started{% endif %}</td></tr>{% endfor %}
</tbody></table>

Speed is measured with the full game, start to finish, against the PC version, with loading. All of it was measured in emulators.

## What carried over

The best tricks were found on the weakest machine and then moved up:

- **Write down what is to be drawn, and draw it only when somebody looks.** A page that is wiped before it is shown was never needed. A machine that runs late leaves out a picture and stays in time with the music. This came from the Mega Drive, and is now on the SNES, the GBA and the Saturn as well.
- **Draw it at home.** Most shapes on the 16-bit consoles are drawn when the cartridge is made. The player's console only puts them in place.
- **Send only what changed.** On the 32X and the plain SNES this was the difference between slow and playable.

## The ones that said no

- **Commander X16**: there is an engine for it, and I have not looked at it closely yet.

The [3DO](/beyond-the-fissure/on/3do/) said no as well, and then played from start to finish. What it still says no to is a download: every disc has to carry the console's own system files, and nobody can give a licence for them.

Two said *not yet*, and then gave in on the last day: the [Amiga 1200](/beyond-the-fissure/on/amiga/) and the [Atari Jaguar](/beyond-the-fissure/on/jaguar/). The Amiga matters most, because that is where *Another World* came from. A few hours later the older [Amiga 500](/beyond-the-fissure/on/amiga500/) gave in as well, from a floppy disk.

## Coming next

These are not here yet, but there are notes on each: what I expect to be easy, what I expect to be hard, and where I will probably be wrong.

<ul class="btf-grid">
{% for c in site.data.fissure.soon %}
<li><img src="{{ c.badge }}" alt="" loading="lazy"><h3 class="no_toc"><a href="{{ c.url }}">{{ c.title }}</a></h3>
<p>{{ c.year }}. {{ c.machine }}.</p><p>{{ c.state }}</p></li>
{% endfor %}
</ul>

## Yours

Nothing here has been tried on a real console. Three versions have never even been started. If you have the machine, [the demo is here](/beyond-the-fissure/play/), and I would love a photograph.

{% include fissure/series.html %}
