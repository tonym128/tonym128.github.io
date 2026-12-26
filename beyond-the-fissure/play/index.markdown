---
layout: single
title: "Beyond the Fissure: Play the Demo"
excerpt: "In the browser, on your computer, or on a console: the prologue and the first stage, for every system."
author_profile: true
permalink: /beyond-the-fissure/play/
header:
  teaser: /images/2026/12/fissure/poster.jpg
  overlay_image: /images/2026/12/fissure/poster.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/fissure/poster.jpg
---
{% include fissure/style.html %}
Everything on this page is the **demo**: the prologue and the whole first stage, on every system the game runs on.

{% include fissure/itch.html %}

## Play here

<div class="btf-buttons"><a class="btn btn--primary btn--large" href="/beyond-the-fissure/web/">Play the demo in your browser</a></div>

This is the PC version, with the picture at its best. Arrows or WASD to move, up to jump, down to duck, **Space** to act, **F** for full screen, **R** to restart the stage. On a phone, buttons appear.

## On your computer

<div class="btf-buttons">
{% for f in site.data.fissure.pc %}<a class="btn btn--info btn--large" href="{{ f.url }}" download>{{ f.label }}, {{ f.size }}</a>{% endfor %}
</div>

One file each, with nothing to install. Windows may warn you because the file is not signed: *More info*, then *Run anyway*. On Linux, `chmod +x` it first; it needs Ubuntu 22.04, Debian 12 or newer.

## On a console

**Play online** opens the real cartridge in an emulator in your browser: **Z** acts, **X** or up jumps. It is there only for the versions that run at full speed in a browser. The others are better in an emulator on your own computer.

<ul class="btf-grid">
{% for c in site.data.fissure.consoles %}{% if c.files.size > 0 %}
<li><img src="{{ c.badge }}" alt="" loading="lazy"><h3 class="no_toc"><a href="{{ c.url }}">{{ c.title }}</a></h3>
<p>{{ c.picture }}.{% if c.state == "untested" %} <strong>Experimental: never started yet.</strong>{% endif %}</p>
<div class="btf-links">{% for p in c.play %}<a href="{{ p.url }}"><strong>{{ p.label }}</strong></a>{% endfor %}{% for f in c.files %}<a href="{{ f.url }}" download>{{ f.label }}, {{ f.size }}</a>{% endfor %}</div></li>
{% endif %}{% endfor %}
</ul>

The [3DO version](/beyond-the-fissure/on/3do/) plays, and is not here yet. Its page says why.

You need an emulator, or a console that runs home-made programs. Each console's page says what to do with its file.

## On the program of 1991, and other engines for Another World

<div class="btf-buttons">
{% for f in site.data.fissure.dos %}<a class="btn btn--info btn--large" href="{{ f.url }}" download>{{ f.label }}, {{ f.size }}</a>{% endfor %}
</div>

For a DOS PC there is [a version of its own](/beyond-the-fissure/on/dos/) in the list above, which needs nothing else. These two are only the demo's data. The first is for the program of the DOS demo of *Out of This World*, which you have to bring yourself. The second is for rawgl and Fabien Sanglard's interpreter. A README in each says how, and [the article](/beyond-the-fissure/dos/) says why.

## The neural version

It is not a download. It needs Linux, a Radeon RX 9000 card, and a file of NVIDIA's that I may not hand on. [The article](/beyond-the-fissure/neural/) has a film of it.

## Checksums

[SHA256SUMS.txt](/beyond-the-fissure/files/SHA256SUMS.txt) lists all files of the demo, version {{ site.data.fissure.version }}.

{% include fissure/series.html %}
