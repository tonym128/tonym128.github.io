---
author: tonym128
comments: false
date: 2026-12-21 10:00:00+00:00
title: "Another World on the 1983 NES: Original Bytecode on a 1.79 MHz 6502"
layout: single
excerpt: "After porting Another World to a $5 ESP32, I went the other direction: running Éric Chahi's original 1991 bytecode natively on a 1.79 MHz NES using a 1 MB MMC5 cartridge, Oklab colour plans, PRG-RAM shadow diffing, and 2A03 DPCM audio."
header:
  teaser: /images/2026/12/another-nes-poster.jpg
  overlay_image: /images/2026/12/another-nes-poster.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/another-nes-poster.jpg
---

Earlier this year I ported Éric Chahi's 1991 classic *Another World* to a [$5 ESP32 with capacitive touch controls]({% post_url 2026-08-26-porting-another-world-to-esp32-50fps-vector-graphics-capacitive-touch %}). Naturally, the next logical question was: **how far back in time can we push it?**

Meet **`another-nes-go`** — the original 1991 *Another World* virtual machine running natively on a **1.79 MHz 6502** inside a **1 MB MMC5 NES 2.0 cartridge** (`102/128` 8 KB banks). Zero gameplay logic rewritten. Every room script, physics tick, cutscene camera, and polygon stream comes straight out of the original game data.

<p style="display:flex;flex-wrap:wrap;gap:10px;margin:1.25rem 0;">
  <a href="https://tonym128.github.io/another-nes-go/" class="btn btn--primary btn--large">Project Site &amp; Downloads</a>
  <a href="https://tonym128.github.io/another-nes-go/blog.html" class="btn btn--info btn--large">Full Engineering Blog</a>
  <a href="https://github.com/tonym128/another-nes-go" class="btn btn--inverse btn--large">Source on GitHub</a>
</p>

## The Trick: Interpret on the 6502, Optimise Offline

The original game splits cleanly into a tiny VM (27 opcodes, 64 cooperative threads, 256 16-bit variables, and a vector polygon engine) and a thin hardware layer. We kept that exact split on the NES:

- **On the NES (6502):** A bytecode interpreter, deferred polygon rasteriser, 5-tile dirty chunk uploader, and MMC5 bank switcher.
- **Offline (Go toolchain):** ByteKiller 1.3 unpacking, Oklab per-scene colour planning, error-diffusion dithering, tracker music conversion, and SFX synthesis — so the 6502 spends almost every cycle drawing polygons and streaming tiles instead of making static decisions.

## A Few Highlights From the Build

### 1. Shadow Chunk Diffing & Pacing (+32.8% FPS in Scene 1)
Profiling revealed that **68% of marked 5-tile chunks in gameplay** (and **74% in the intro**) were already byte-for-byte identical to the hidden pattern table. By upgrading the cartridge header to 64 KB PRG-RAM (`0x0A`) and keeping shadow copies of both pattern tables in banks 4 & 5, `util_shadow_filter` skips unchanged chunks before an IRQ upload even starts. That cut gameplay uploads from **26.0 → 9.7 chunks per flip**, and paired with incremental page-copy masks and pacing fixes, pushed Scene 1 (`Part 16002`, `DEMO3.JOY`) from **5.42 → 7.20 avg FPS (+32.8%)**.

### 2. Dynamic `$3F00` Backdrops & the `$3F10` Mirror Gotcha
Hardcoding the NES universal backdrop `$3F00` to pure black (`$0F`) forced dark-teal intro shots to burn a precious sub-palette slot just to paint the wall. Unlocking `$3F00` immediately freed an extra colour per 16×16 attribute cell — restoring the glowing cyan Ferrari headlight beam at `0:03`, deblocking the hand and keypad at `0:49`, and smoothing Lester's shoulders at `0:51`.

The best hardware bug of the project: our NMI routine was still writing `#$0F` to sprite palette address `$3F10`, which **physically aliases `$3F00` on the NES 2C02 PPU** — silently wiping our dynamic backdrop back to black every single frame. Fixing both writes saved **4 bytes** in the tight `FIXED` bank. Scoping dynamic backdrops to the intro (`Part 16001`) kept pure black silhouettes for gameplay leeches, the beast, guards, and the orange planet.

![Before and after comparison of dynamic $3F00 backdrops in Part 16001 intro](/images/2026/12/another-nes-dynamic-backdrop.png)
*Dynamic `$3F00` backdrops scoped to the `Part 16001` intro, plus the NES 2C02 `$3F10` mirror fix.*

### 3. Hybrid 2A03 Audio
The cartridge packs **28 sampled 2A03 DPCM hero sound effects** alongside **81 synth patches**, plus automatic pausing of shadow diffing whenever DPCM playback is active so bus/IRQ timing stays clean.

## Read the Full Engineering Write-Up

The dedicated project site has the **intro video**, the **2-minute explainer video**, downloads for the zero-dependency static Go builder (Bring Your Own legal game data), and a deep-dive engineering blog with cycle breakdowns, bank-fitting notes, and experiments we tried and reverted (like our parked `feat/lester-sprites` OAM prototype):

- **[another-nes-go on GitHub Pages](https://tonym128.github.io/another-nes-go/)** — Overview, videos, and downloads
- **[Full Engineering Blog](https://tonym128.github.io/another-nes-go/blog.html)** — All 10 sections and 6 visual explainers
