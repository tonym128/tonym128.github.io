---
author: tonym128
comments: false
date: 2026-12-15 00:00:00+00:00
title: "CHGame Uber Console: 16 Retro & Handheld Games in One Browser Console (Hosted on Sovereign Forge)"
layout: single
toc: true
toc_label: "In This Post"
excerpt: "I put all 16 of my handheld and retro games — CHGame, Arduboy, Arduboy FX, NES and ESP32 — into one offline-capable browser console with anonymised global leaderboards and private friend teams, running in Rust on a $0 Oracle Cloud VM."
header:
  teaser: /images/2026/12/chgame-hero-og-opt.jpg
  overlay_image: /images/2026/12/chgame-overlay-bg-opt.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/chgame-hero-og-opt.jpg
---

Over the last few years I've built a pile of small games for many little machines: the Arduboy, Arduboy FX, a custom conference badge, an ESP32 TTGO T-Display, the CHGame handheld, and an actual NES cartridge in 6502 assembly. Most of them lived scattered across separate GitHub repos, `.hex` files, and firmwares that nobody without a soldering iron or an emulator was ever going to touch.

So I put all **16** of them into one place: the **[CHGame Uber Console](https://myforge-apps.duckdns.org/app/chgame-home/)**.

<p style="display:flex;flex-wrap:wrap;gap:10px;margin:1.25rem 0;">
  <a href="https://myforge-apps.duckdns.org/app/chgame-home/" class="btn btn--primary btn--large">Visit CHGame Site</a>
  <a href="https://myforge-apps.duckdns.org/app/chgame/" class="btn btn--info btn--large">Play in Browser</a>
  <a href="https://myforge-apps.duckdns.org/app/chgame-leaderboard/" class="btn btn--inverse btn--large">Leaderboards</a>
  <a href="/chgame-guide/" class="btn btn--light-outline btn--large" style="color:#ffb000;border-color:#ffb000;">Player &amp; Teams Guide</a>
</p>

You open a link on your phone or laptop, tap Play, and you're straight into a unified handheld console running all 16 games offline as a PWA (or as a native Android APK, desktop binary, or flashed onto real ESP32 hardware). Every high score, lap time, speedrun split and achievement syncs automatically to live leaderboards — **globally anonymised by default**, with **private teams** so you can race your mates or work colleagues by name without putting anyone's handle on a public scoreboard.

And the whole thing is hosted on **Sovereign Forge**, a Rust game studio and hosting server I've been building, running happily inside a **750 MB memory cap on a $0 Oracle Cloud Always Free VM**.

![CHGame Front Page showing Play buttons and anonymised This Week leaderboard strip](/images/2026/12/chgame-home-top.png)
*The live CHGame front page on Sovereign Forge: one-click browser play, Android APK download, private team quick-play, and an anonymised "This week" leaderboard strip.*

Here's a quick walkthrough of the web console switching across all four console carousels and launching straight into a game:

<video controls playsinline muted loop preload="metadata" style="width:100%;max-width:760px;border-radius:8px;display:block;margin:1rem auto;">
  <source src="/images/2026/12/chgame-console-demo.mp4" type="video/mp4">
</video>
*Switching between CHGame, Arduboy, NES and ESP32 carousels in the browser console — compiled from the exact same C++ codebase that runs on real hardware.*

---

## The 16 Games Across Five Retro & Handheld Families

The console groups everything into four playable carousels (**CHGame**, **Arduboy / Arduboy FX**, **NES**, and **ESP32 Badge**) plus a **System** carousel for Bluetooth controllers, live leaderboards and settings.

![All 16 games in the CHGame Uber Console](/images/2026/12/chgame-all-games-mosaic-opt.jpg)
*All 16 playable titles across CHGame, Arduboy, Arduboy FX, NES and ESP32.*

| Console | How It Runs | Games Included |
| :--- | :--- | :--- |
| **CHGame** *(CH32V 128×128 4-bpp)* | Unmodified C++ `.ino` via `chgame-esp32-shim` + verbatim CHGfx | **Sky Whale Salvage**, **Veinhold**, **ArduRacer CH**, **Vertex GP**, **Iron Rift** |
| **Arduboy** *(ATmega32U4, 2.5 KB RAM)* | Unmodified `.hex` / `.arduboy` ROMs on vendored **Ardens** core | **ArduRacer**, **DownDraft** |
| **Arduboy FX** *(+ 16 MB external flash)* | Unmodified `.arduboy` FX ROMs (C++ & ABC) on **Ardens** | **ArduRacer FX**, **Sticks of Rage**, **Bananarama**, **Ether Echoes**, **Stick Fighter** |
| **NES** *(6502 @ 1.79 MHz, 2 KB RAM)* | Unmodified `.nes` NROM ROM on vendored **agnes** core (256×240) | **Lantern Moth** |
| **ESP32 Badge / T-Display** | Original C/C++ badge sources unchanged over `BadgePlatform.h` | **Honey Hunter**, **Maze Runner**, **Asteroids** |

Some of these go back to my [BSides Cape Town 2019 hardware badge]({% post_url 2019-12-15-making-a-badge %}) (*Maze Runner* and *Asteroids*) and my early [Arduboy games]({% post_url 2026-04-23-stick-fighter-arduboy %}). Others — *Sky Whale Salvage*, *Veinhold*, *Vertex GP*, *Iron Rift*, *ArduRacer CH* and *Lantern Moth* — came out of the hardware-ladder rabbit hole I wrote about in [From Arduboy to PlayStation]({% post_url 2026-10-29-from-arduboy-to-playstation-building-games-with-ai %}).

### A Few Promo Reels & Gameplay Samples

The five native CHGame titles all draw into a tiny 128×128 4-bit-per-pixel (16-colour) framebuffer — which makes squeezing 3D racing, an arena shooter, and a mining roguelite onto it half the fun:

**Sky Whale Salvage** — grapple crates from the clouds, build chains onto Marguerite the sky whale's deck, and fight off sky pirates across a 14-stop roguelite map:

<video controls playsinline muted loop preload="metadata" style="width:100%;max-width:512px;border-radius:8px;display:block;margin:1rem auto;">
  <source src="/images/2026/12/skywhale-sizzle.mp4" type="video/mp4">
</video>

**Veinhold** — pilot a mining mech down through a frozen moon, manage fuel, deploy deep relays, fight strata bosses, and uncover one of three endings:

<video controls playsinline muted loop preload="metadata" style="width:100%;max-width:512px;border-radius:8px;display:block;margin:1rem auto;">
  <source src="/images/2026/12/veinhold-sizzle.mp4" type="video/mp4">
</video>

**Vertex GP** — early-90s arcade 3D polygon racing across eight courses against six rivals (runs at 60+ FPS on an actual ESP32 over SPI):

<video controls playsinline muted loop preload="metadata" style="width:100%;max-width:512px;border-radius:8px;display:block;margin:1rem auto;">
  <source src="/images/2026/12/vertexgp-sizzle.mp4" type="video/mp4">
</video>

**ArduRacer CH** — 50 top-down drift time-trial circuits across 10 biomes with ghosts, mini-turbos, car tuning and Dev Times on every single track:

<video controls playsinline muted loop preload="metadata" style="width:100%;max-width:512px;border-radius:8px;display:block;margin:1rem auto;">
  <source src="/images/2026/12/arduracerch-preview.mp4" type="video/mp4">
</video>

**Iron Rift** — a 3D arena shooter with four weapons, jump pads, strafe-jumping and a 6-tier gladiator ladder, all in 128×128:

![Iron Rift 3D arena shooter screenshots](/images/2026/12/ironrift-strip.png)
*Iron Rift running in 128×128 4-bpp colour: title screen, Slag Pit duel, and Arc Lance.*

And alongside them sit the Arduboy & FX games (*DownDraft*, *ArduRacer*, *ArduRacer FX*, *Sticks of Rage*, *Stick Fighter*, *Bananarama*, *Ether Echoes*), my 6502 assembly NES game (*Lantern Moth*), and the 2019 BSides badge games:

![Lantern Moth NES gameplay](/images/2026/10/30/lantern-moth-title.gif)
![DownDraft Arduboy gameplay](/images/2026/10/30/downdraft-gameplay.gif)
*Left: Lantern Moth running on the vendored NES core at 256×240. Right: DownDraft running unmodified on the Ardens Arduboy core.*

---

## How It Was Built & The Tech Powering It

This didn't start as a website. It started as **`chgame-esp32`** — a thin C++ hardware shim (`chgame-esp32-shim`) so I could take CHGame handheld games written for the RISC-V CH32V boards and compile them straight onto a LilyGO TTGO T-Display ESP32 without editing a single line of game code.

The rule that made everything else possible was simple: **never fork the games**.

* Every CHGame `.ino` is `#include`d verbatim inside a namespace. `CHGfx_draw.cpp`, `CHGfx_extras.cpp`, `CHGfx_palette.cpp`, and `CHGfx_textfx.cpp` are the real CHGfx primitives verbatim — only the framebuffer flush, input, audio and save backends change per target.
* Arduboy and Arduboy FX games aren't ported at all. The console vendors the MIT-licensed **Ardens** emulator core and embeds the locked `.hex` and `.arduboy` ROMs directly, complete with sampled audio and live EEPROM/FX flash saves.
* NES games run unmodified `.nes` ROMs inside the vendored **agnes** 6502/PPU/APU core at the full 256×240 resolution.
* The 2019 BSides Cape Town ESP32 badge games (*Maze Runner*, *Asteroids*) and *Honey Hunter* compile their original C/C++ sources unchanged on top of `BadgePlatform.h` and `BadgeGlue.h`.

Once all four console families sat behind one `MultiGameCH` registry, adding build targets became surprisingly clean. The exact same C++ codebase compiles to **four shipping targets** sharing one set of compiler flags:

![CHGame Uber Console Architecture Diagram](/images/2026/12/chgame-architecture.png)
*One codebase, four console families, four shipping targets, and an automated memory-tracking pipeline feeding Sovereign Forge.*

1. **WebAssembly PWA (`./build_web.sh`)** — Compiled with Emscripten into a single **~2 MB `chgame.wasm`** with zero `SharedArrayBuffer` requirements (so it works everywhere, including iPhone Safari), RGBA8888 canvas output, Web Audio synthesis, IDBFS saves over IndexedDB, keyboard + touch + gamepad support, and an offline Service Worker.
2. **Android APK (`./build_android.sh`)** — Native C++ via SDL2 + NDK, packaged as `CHGameUberConsole.apk`.
3. **Desktop PC (`./play_pc.sh`)** — Native Linux, macOS and Windows SDL2 binary with `libcurl` leaderboard sync, plus a headless build (`./build_headless.sh`) that boots every single game in CI and verifies it draws real frames.
4. **Real ESP32 Hardware (`./flash_multigame.sh`)** — Multi-game firmware for LilyGO TTGO T-Display, the BSides Cape Town 2019 badge, and custom ST7789/74HC165 handhelds, complete with NimBLE Bluetooth HID gamepad pairing.

<div style="display:grid;grid-template-columns:1.6fr 1fr;gap:16px;align-items:center;margin:1.25rem 0;">
  <img src="/images/2026/12/chgame-console-desktop.png" alt="CHGame Web Console on Desktop" style="width:100%;border-radius:8px;">
  <img src="/images/2026/12/chgame-console-mobile.png" alt="CHGame Web Console on Mobile" style="width:100%;border-radius:8px;">
</div>
*The same WebAssembly console on desktop (left) and mobile portrait (right) with responsive touch controls, fullscreen toggle, and auto-pause on tab switch.*

On the Sovereign Forge server, `tools/deploy_forge.sh` publishes the site as **four side-by-side apps** linked relatively:

* `/app/chgame-home/` — The front page (generated by `make_forge_home_app.py` from `games.json` + `games_info.json`): covers, stories, how to play, controls, "This week" strip, and quick-play.
* `/app/chgame/` — The installable WebAssembly PWA console + its server-enforced `boards.json` schema.
* `/app/chgame-leaderboard/` — Standalone dark-mode leaderboard viewer with overall standings, per-game boards, 30-day SVG graphs, achievement rarity, private teams, and a `#times` head-to-head challenger view.
* `/app/chgame-android/` — Android APK download page.

---

## The Hard Parts: Hardware vs. Browser, and Tying Leaderboards to Unmodified Games

Getting a game to compile is the easy half. Making 16 games from four different eras feel right on both real hardware and a phone browser — and wiring every one of them into live online leaderboards without editing the games — threw up some genuinely gnarly problems.

### 1. Tying Leaderboards to Unmodified Games (Peeking Into Emulated RAM)

I didn't want to hack leaderboard API calls into 16 different games — especially not into compiled Arduboy `.hex` files, ABC bytecode games, or a hand-assembled 6502 NES ROM.

Instead, every game's records live declaratively in `multigame/MultiGameCH/games.json`. At build time, `tools/gen_multigame.py` code-generates C++ extractor functions that `stats/Tracker.cpp` calls **after every `loop()`**:

* For **native C++ games** (CHGame & ESP32), the expression runs directly inside the game's namespace (`hiScore`, `sd.bestTimes[i] * 10`, or `P.time * 1000UL + P.sub * 1000UL / 60` for 1/60th-second precision in *Veinhold*).
* For **Arduboy, Arduboy FX, and NES ROMs**, the tracker peeks directly into live emulator RAM and EEPROM via `mem8()`, `mem16()`, and `mem32()`:
  * **ArduRacer (Arduboy)** reads 10 lap times straight out of emulated EEPROM (`EEPROM_BASE + 816 + 2 * i`).
  * **Bananarama** (written in the ABC language) reads the ABC interpreter's `saved` struct in RAM at `0x0202` / `0x0203`.
  * **Lantern Moth (NES)** decodes 6-digit BCD score bytes straight out of the 6502's 2 KB work RAM at `0x736` and tracks stage progression from `mem8(0x89)`.
* For games that don't have a built-in stopwatch (like *Sky Whale Salvage*, *Sticks of Rage*, *Honey Hunter*, and *Maze Runner*), the console runs its own **external speedrun timer** driven by state-machine expressions — pausing cleanly when you open a menu or switch browser tabs, and splitting individual acts/stages automatically.
* On startup, the tracker snapshots the game's existing save as a **baseline**, so a high score already sitting on a shared device is never falsely credited to whoever picks it up next.

#### The 14-Byte Memory-Map Bite

Peeking raw emulator RAM works brilliantly — right up until you rebuild a ROM.

*ArduRacer FX* keeps its save in the external FX flash chip, so the tracker reads the RAM copy of `SaveData`. Between v1.3.0 and v1.4.1, a rebuilt *ArduRacer FX* ROM shifted `saveData` by **14 bytes** (`0x0786` → `0x0778`). Nobody noticed at first, because the code kept reading valid-looking numbers — except it was reading the game's *settings struct* and happily uploading settings values as sub-second lap times on the last tracks.

The fix in v1.4.2 was checking the locked commit's `.elf` with `avr-nm` to pin the exact address (`0x0778`) and bumping `recordsEpoch` in `Tracker.cpp` so every device automatically drops the corrupted records. That's also why `games.lock.json` pins exact commits and SHA-256 hashes for every game.

From the exact same generated `GameRegistry.h`, the build also emits `boards.json` into the Sovereign Forge app. That gives the server a strict allowlist of every valid board ID, every achievement ID, and each game's **`headline`** boards — so when the server computes overall standings using F1-style points (`25, 18, 15, 12, 10, 8, 6, 4, 2, 1`), each game is weighted equally. *ArduRacer CH* with 50 tracks doesn't drown out *DownDraft* with one high score.

### 2. Real Hardware vs. Emulated & Browser Gotchas

Every platform bit back in a different way:

* **Audio lost between frames (Web):** Early web builds polled one buzzer frequency per 16.6 ms animation frame. On PC and ESP32, the buzzer updates every 1 ms — so rapid chiptune arpeggios and short hit SFX completely vanished in the browser. Fixed in v1.4.1 by switching to a shared **1 ms `ToneStream`** and scheduling every 1 ms tick back-to-back on the Web Audio clock 30 ms ahead.
* **Single-threaded WASM & clean resets:** Arduino games love static globals and `delay()`. In single-threaded WebAssembly you can't block, and switching from one game to another without leaking static state is asking for trouble. So `wasm_runner.cpp` uses `setjmp` for clean exits, flushes IDBFS saves to IndexedDB, stores the next game ID in `sessionStorage`, and reloads the page cleanly. I also caught a subtle clock bug: deriving `millis()` from 32-bit `micros()` wrapped after 71 minutes, so elapsed time now stays in 64 bits (wrapping at ~49 days like a real Arduino).
* **Two browser tabs fighting over one account:** Because Sovereign Forge uses single-use rotating refresh tokens, having two console tabs open meant one tab could overwrite the other's IDBFS saves and burn its refresh token, silently logging the player out or spinning up a duplicate account. The fix: single-tab ownership takeover (a new tab notifies the old one to flush saves and halt), plus waiting up to 6 seconds for an in-flight sign-up or token refresh before switching games.
* **Offline PWA vs. live sign-in:** Every game switch reloads the page. If the Service Worker served a cached HTML page, it overwrote the fresh session Sovereign Forge injects into top-level navigations; if it always hit the network, offline play died at the first game launch. Sovereign Forge v0.24.1 solved this cleanly with **navigation preload** plus a dedicated `/app/<app>/_forge/offline` shell — online reloads get fresh sessions, offline boots seamlessly from cache and queues records locally with `achieved_at` timestamps until you're back online.
* **Hosting binaries inside a text-only app platform:** Sovereign Forge stores app files as UTF-8 text (under 1 MiB per file, 16 MiB per import) so its Merkle-DAG VCS and code validator can diff everything cleanly. For CHGame, that meant shipping the ~2 MB `chgame.wasm` as base64 inside `chgame.wasm.js` (fed into Emscripten's `Module.instantiateWasm`), embedding cover art as data URIs, and chunking the ~14.7 MB Android APK into 900 KB base64 text parts that the download page reassembles and **SHA-256 verifies** right in your browser.
* **Real ESP32 quirks:** On the TTGO T-Display, the official Arduino variant's `pins_arduino.h` has MOSI on the wrong pin (`23` instead of `19`); the 135×240 ST7789 active window sits at `RASET = 53` (not `52`) when rotated 90°; capacitive touch pins vary wildly by PCB trace length so they calibrate 32 samples at boot (75% drop threshold); and hitting 60+ FPS in *Vertex GP* took a **dual-core async DMA SPI flush** at 40 MHz on Core 0 while the game runs on Core 1.

Even flashing real hardware works from the browser: `make_forge_flasher.py` bundles **ESP Web Tools** (Web Serial) with chunked board firmware (`flash.html`) that writes the bootloader (`0x1000`), partition table (`0x8000`) and app (`0x10000`) while deliberately skipping `0x9000–0x10000` so updating firmware never wipes your NVS save games.

![CHGame ESP32 Web Flasher](/images/2026/12/chgame-flasher.png)
*Browser-based ESP32 flashing via Web Serial (ESP Web Tools) — skips the NVS partition so saved games survive updates.*

---

## Privacy First: Globally Anonymised by Default, Private Teams for Friends

I wanted to share this publicly on LinkedIn and Facebook without turning it into a privacy headache or a moderation job. Nobody wants their real name sitting on a random public scoreboard forever, and I didn't want to moderate usernames from the open internet.

So the leaderboards work in two layers:

1. **Globally anonymised by default.** The first time you open the console, it silently creates a local device account (`chg-xxxxxx`) so your scores start syncing with zero friction. On the global "Everyone" standings, per-game charts, and the front page's "This week" strip, **every player is anonymised** as `Player #1`, `Player #2`, etc. Even when someone steals a world record, the feed just says *"Player 16.260 on ArduRacer CH: 4. Switchback, took it from another player"*. You get the fun of chasing global benchmarks without any usernames exposed publicly.
2. **Private Teams for friends, family and work.** Want to trash-talk your mates over a 0.04-second lap-time gap? Create a **Team** in the [Leaderboards](https://myforge-apps.duckdns.org/app/chgame-leaderboard/) (or in **Settings → Online → Teams**). Sovereign Forge generates a three-word invite code like `otter-maple-rocket` and a one-click **Copy join link** (`?join=...`) you can paste into WhatsApp or Slack — or enter straight into the front page's **Play with name / team** box.

![CHGame Anonymised Overall Leaderboards](/images/2026/12/chgame-leaderboard-standings.png)
*The global leaderboard view: 30-day SVG rank history, F1-style overall points, 8-day sparklines, and completely anonymised players until you switch into a private team.*

Inside a team, you see everyone's real display names, team-only standings, 30-day SVG rank charts, per-game record progression, and my favourite addition: the **Times** tab, which compares all your lap times and speedruns head-to-head against your teammates and tells you exactly who is closest to catching you (and who you're about to overtake).

![CHGame Per-Game Leaderboards](/images/2026/12/chgame-leaderboard-games.png)
*Per-game boards with SVG best-over-time charts — times are stored as negative milliseconds on the server and formatted cleanly from the console's registry.*

A few nice details under the hood:
* Invite codes are stored keyed-hashed and sealed with a key outside `leaderboard.redb`, rate-limited to 5 join attempts per hour, and owners can rotate a code without kicking existing members (or opt a team completely off the global anonymised tables).
* A player can join up to **5 teams** (up to 50 players per team).
* Playing on both your laptop and your phone? **RFC 8628 Device Sign-In** (`Settings → Online → Load profile`) shows a short code you approve at `/device` on your phone — transferring all your records and teams onto one account and automatically deleting the temporary device account.

For step-by-step instructions on setting up teams, installing the offline PWA, or pairing devices, see the **[CHGame Player & Teams Guide](/chgame-guide/)**.

---

## How the Server Works: Rust on a $0 Oracle Cloud 1 GB VM

People often assume a live gaming platform with OAuth, leaderboards, historical charts, teams, offline PWA hosting and automated backups needs a cluster of microservices and a monthly cloud bill.

The public CHGame site runs on a single **Oracle Cloud Always Free AMD Micro VM** in Johannesburg: **1 OCPU and 1 GB of RAM**. Monthly cost: **$0**.

Because Sovereign Forge is a single compiled **Rust** binary (`axum` + `tokio`) backed by embedded **`redb`** key-value databases (`auth.redb`, `leaderboard.redb`, `social.redb`, `kv.redb`), there is no Postgres, no Redis, no Node server, and no JVM chewing through memory.

Here's the exact production stack on that 1 GB box:

* **Reverse Proxy & TLS:** **Caddy** handles automatic HTTPS over DuckDNS and routes **two separate origins**:
  * `myforge-studio.duckdns.org` — Studio, admin API, and user login (`/login`, `/device`).
  * `myforge-apps.duckdns.org` — Hosted apps (`chgame-home`, `chgame`, `chgame-leaderboard`, `chgame-android`), strictly isolated with Content-Security-Policy headers and per-app bearer tokens so hosted app code can never touch Studio cookies.
* **Hardened Container (`compose.public.yml`):** Because strangers on the internet play on this box, Docker locks the `forge` container down hard:
  * **`750 MB` RAM limit** (leaving breathing room for Caddy and the OS)
  * **Read-only root filesystem** (`read_only: true`) with small `tmpfs` scratch mounts
  * **`cap_drop: [ALL]`**, `no-new-privileges: true`, and `pids_limit: 512`
  * A systemd firewall unit (`forge-block-metadata.service`) blocking the container from reaching the cloud metadata endpoint
  * Per-visitor rate limits behind Caddy via `trusted_proxies`, plus gzip/compressed responses and `304` caching.
* **Encrypted Off-Site Backups:** Sovereign Forge snapshots all `redb` databases consistently while live, encrypts them locally with **XChaCha20-Poly1305** using a workspace secret that never leaves the machine, and pushes them daily to **Cloudflare R2**.
* **One-Command Deploys with Auto-Rollback:** Pushing a new release runs `cargo xtask deploy`, which tags the previous image `rollback-<version>`, backs up data, swaps the container, polls `/healthz`, and automatically rolls back if the server doesn't come up healthy within 3 minutes.

---

## What Is Sovereign Forge — And What You *Don't* See Here

If you've read my earlier posts this year, Sovereign Forge is where four of those experiments finally grew up and merged into one Rust workspace:

1. **CerberAI** — local/cloud LLM orchestration with a VRAM lease scheduler.
2. **[TexGen]({% post_url 2026-03-04-texgen-procedural-texture-generator %})** — procedural PBR texture synthesis.
3. **[Promptyly]({% post_url 2026-06-21-promptyly-prompt-driven-single-page-apps-with-git-and-hot-reload %})** — prompt-driven web apps with built-in version control and hot reload.
4. **[SovereignS3nc]({% post_url 2026-05-25-sovereigns3nc-building-a-decentralized-network-without-a-backend %})** — content-addressed FastCDC + BLAKE3 encrypted S3 sync.
5. Plus **Spritely** — a procedural generator for 2D sprites, voxels, levels and sound effects.

The workspace enforces a strict star topology (`cargo xtask check-deps`), zero `unwrap()`/`expect()`/`panic!` in library code, and an **≥ 80% test coverage gate** across Rust and TypeScript.

The funny thing is that **CHGame only uses a small slice of what Sovereign Forge can actually do**. Because the public Oracle VM has no GPU and only 1 GB of RAM, it runs purely as a locked-down hosting, auth, and leaderboard node. Behind the scenes, the full Sovereign Forge stack (which I run on my home workstation with an AMD RX 9070 XT and a home server) does a lot more:

![Sovereign Forge: What CHGame Uses vs What Lives Under the Hood](/images/2026/12/sovereign-forge-stack.png)
*Left: the slice powering CHGame on the $0 1 GB VM. Right: the rest of Sovereign Forge running on my home GPU box.*

* **Prompt-to-Game Studio with AI Self-Play & Vision Critique:** Give it a prompt and it plans an `AppSpec`, generates a 2D, 3D or multiplayer game using local models (Ollama / `llama.cpp` over Vulkan) or Claude/Gemini, validates the AST with `oxc`, launches it in headless Chromium, lets the game's own AI bot (`forge.bot`) play it for several seconds to verify scoring actually works, runs an opt-in **vision critique** on the screenshot to catch broken cameras or black screens, and repairs issues automatically.
* **Procedural PBR Materials & Sprites:** `texgen` evaluates `.mat.ron` graphs deterministically on CPU or as `wgpu` compute shaders (translating GLSL → WGSL via `naga`), complete with live parameter sliders and version-wipe comparisons. `spritely` generates sprites, textures, voxels and sound effects alongside it.
* **Real Authoritative Multiplayer Netcode (`forge-net`):** Not just a dumb WebSocket relay — server-run deterministic matches inside an embedded **QuickJS (`rquickjs`)** sandbox with **server-side lag compensation** (30-frame state history), **delta-compressed states**, **WebTransport datagrams** (with packet redundancy and automatic WebSocket fallback), **remote-player interpolation**, **2-second-delayed spectator mode**, a **built-in STUN/TURN server**, and **Glicko-2** ranked matchmaking.
* **Merkle-DAG Version Control & Distributed Mesh:** Every generated file carries full prompt lineage, supports branching and 3-way merging (text + `.mat.ron`), and can link multiple Forge servers over an encrypted S3/R2 mesh — letting a tiny low-RAM cloud server offload heavy AI generation jobs to a home GPU box.
* **Social & One-Click Export:** Built-in chat, DMs and friends (`social.redb`), plus `forge-packager` to fuse any app into a **standalone single binary** (`forge-runtime-host`) or daemonless **OCI container image**.

I'll do a dedicated deep-dive post on Sovereign Forge itself soon — it's easily the biggest engineering project I've built all year.

---

## Where It Can Go From Here

CHGame Uber Console v1.4.2 is live and playable right now, and there's plenty of room to push it further:

* **Publishing the ESP32 Web Flasher live** right alongside the front page so anyone with a $10 TTGO T-Display can plug in a USB cable and flash all the native hardware games directly from Chrome.
* **More consoles and games:** Adding new titles is now mostly a `games.json` entry and a cover image. *Bridget* (my Mega Drive bridge-builder) and future handheld builds are natural candidates.
* **Seasons, weekly challenges & ghosts:** Sovereign Forge's `leaderboard.redb` already supports seasons and score histories — adding curated weekly track challenges or downloadable racing ghosts for *ArduRacer CH* and *Vertex GP* is well within reach.
* **Live head-to-head multiplayer:** Sovereign Forge already has authoritative QuickJS rooms, WebTransport datagrams and Glicko-2 ratings ready to go — tying a future CHGame racer or arena shooter directly into live multiplayer rooms would bring both projects full circle.

If you've made it this far, go have a crack at beating the top lap times on *ArduRacer CH* or escaping the *Maze Runner* corridors — and if you want to compete with your friends or workmates by name, spin up a private team and send them the join link!

* **Play now:** [https://myforge-apps.duckdns.org/app/chgame-home/](https://myforge-apps.duckdns.org/app/chgame-home/)
* **Leaderboards & Teams:** [https://myforge-apps.duckdns.org/app/chgame-leaderboard/](https://myforge-apps.duckdns.org/app/chgame-leaderboard/)
* **Quick-start, Teams & Hardware Guide:** [CHGame Player & Teams Guide](/chgame-guide/)
* **More of my projects:** [github.com/tonym128](https://github.com/tonym128)
