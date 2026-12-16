---
layout: single
title: "CHGame Uber Console: Player, Teams & Hardware Guide"
permalink: /chgame-guide/
author_profile: true
toc: true
toc_label: "Quick Guide"
excerpt: "How to play CHGame in your browser, install it offline on your phone, set up private friend/work teams, pair multiple devices, and flash real ESP32 hardware."
header:
  overlay_color: "#0b1022"
  overlay_image: /images/2026/12/chgame-overlay-bg-opt.jpg
  overlay_filter: 0.55
  og_image: /images/2026/12/chgame-hero-og-opt.jpg
---

Want to jump straight in? Start at the **[CHGame Front Page](https://myforge-apps.duckdns.org/app/chgame-home/)** or open the **[Web Console](https://myforge-apps.duckdns.org/app/chgame/)** directly.

This is the companion how-to guide for the main write-up: [CHGame Uber Console: 16 Retro & Handheld Games in One Browser Console]({% post_url 2026-12-15-chgame-uber-console-on-sovereign-forge %}).

---

## 1. Playing in Your Browser or Phone (Zero Setup)

You don't need to create an account or install anything to play:

1. Open the **[CHGame Web Console](https://myforge-apps.duckdns.org/app/chgame/)** (or pick a game from the [front page](https://myforge-apps.duckdns.org/app/chgame-home/)).
2. On first load, the console quietly creates a device account (like `chg-k3p9xa`) saved in your browser's local storage so your high scores and fastest laps start syncing straight away.
3. **Controls:**
   - **Phone / tablet:** Use the on-screen D-pad, `A`, `B`, `START`, and `SELECT` buttons. Rotate your phone for landscape mode, or toggle `D-PAD: FIXED` / `FULLSCREEN` along the top bar.
   - **Desktop keyboard:** Arrow keys or `WASD` for D-pad, `Z` / `J` for `A`, `X` / `K` for `B`, `Enter` for `START`, `Shift` / `Backspace` for `SELECT`.
   - **Controllers:** Any USB or Bluetooth gamepad supported by the browser works automatically.
4. **Navigating the console:**
   - `Left` / `Right` moves along a console's game carousel.
   - `Up` / `Down` switches console family (**CHGame**, **Arduboy**, **NES**, **ESP32**, and **System**).
   - `START` launches the selected game.
   - Inside a game, press **`MENU`**, **`Esc`**, or hold **`START + SELECT`** to pause or return to the carousel (switching browser tabs pauses automatically).

### Installing Offline (PWA)

The web console is a full **Progressive Web App (PWA)**:

- **iPhone / iPad (Safari):** Open the console, tap **Share → Add to Home Screen**.
- **Android (Chrome / Edge):** Tap **Install app** / **Add to Home screen**, or grab the native **[Android APK](https://myforge-apps.duckdns.org/app/chgame-android/)** (the page downloads base64 chunks, reassembles the APK, and verifies its SHA-256 hash in your browser).

Once opened once, the service worker caches the entire console locally. You can boot it and switch between all 16 games on a plane with zero signal; any records you set offline stay saved on your device and upload with their original timestamps the next time you launch online.

---

## 2. Competing With Friends: Private Teams & Anonymised Boards

By default, **every global leaderboard is anonymised**. On the public "Everyone" table and the front page's "This week" strip, players appear as `Player #1`, `Player #2`, etc. — no handles or display names are exposed to strangers.

To see real names and race your friends, family, or workmates, use a **Private Team**:

### Fastest way (from the front page)
1. Go to the **[CHGame Front Page](https://myforge-apps.duckdns.org/app/chgame-home/)** and click **Play with name / team**.
2. Type the display name you want teammates to see (up to 12 characters).
3. If someone gave you a 3-word team code (like `otter-maple-rocket`), paste it in — or leave it blank to set your name now and join a team later.
4. Hit Play. Your console sets your name and joins the team automatically.

### Creating and sharing a team
1. Open the **[Leaderboards](https://myforge-apps.duckdns.org/app/chgame-leaderboard/)** and click **Sign in for your teams** (or inside the console go to **Settings → Online → Teams**).
2. Click **Make a team** and give it a name (e.g. `Work` or `Family`).
3. Sovereign Forge generates a three-word invite code (like `otter-maple-rocket`) and a one-click **Copy join link** (`?join=...`) you can drop into WhatsApp, Slack, or Discord.
4. Once teammates join, pick your team's pill at the top of the leaderboard to see:
   - **Overall standings** ranked using F1-style points (`25, 18, 15, 12, 10, 8, 6, 4, 2, 1`) weighted per game so a 50-track racer doesn't drown out a single-score arcade game.
   - **30-day SVG graphs** of rank moves and record progressions.
   - **By game** boards and achievement unlock rarity.
   - **Times** tab — a head-to-head challenger view showing every track and speedrun time where a teammate is right ahead of or behind you.

> **Privacy note:** Team owners can rotate the invite code at any time (old links stop working immediately while existing members stay), remove members, or even opt the whole team off the global anonymised tables. A player can belong to up to 5 teams (up to 50 players per team).

---

## 3. Syncing One Profile Across Phone, Browser & PC

Playing on your laptop at lunch and your phone on the couch? Link them to the same account using RFC 8628 **Device Sign-In**:

1. On your first device (the one with the scores/teams you want to keep), go to **Settings → Online → Phone sign-in** to view your handle and password (or sign in via **My account** on the web).
2. On the second device, open **Settings → Online → Load profile**.
3. The console displays a short code and the server's `/device` URL. Open that link on your phone, sign in, enter the code, and approve.
4. Your second device merges its local records and teams onto your account, and deletes its temporary auto-generated account automatically.

---

## 4. Running on Real Hardware (ESP32, PC & DIY Porting)

The same C++ codebase compiles natively for **Linux, macOS, Windows, Android, WebAssembly, and real ESP32 handhelds** (LilyGO TTGO T-Display, BSides Cape Town 2019 badge, and custom ST7789/74HC165 boards).

- **Flashing an ESP32 from the browser:** Run `tools/make_release.sh --all-boards <version>` in `chgame-esp32` and open `flash.html` in Chrome or Edge over USB (Web Serial via ESP Web Tools). It writes the bootloader (`0x1000`), partition table (`0x8000`), and app (`0x10000`) while skipping `0x9000–0x10000` so your NVS save games stay intact.
- **Bluetooth gamepads on ESP32:** Open the **System → BT Controller** tile on the hardware carousel to pair a BLE HID controller and verify every button live.

### Under-the-Hood Quick Reference

* **How records are tracked without editing games:** `games.json` declares each game's score expressions, external speedrun timers, and achievements. At build time, `gen_multigame.py` compiles those into C++ extractors run by `stats/Tracker.cpp` after every `loop()` — reading variables directly for native C++ CHGame/ESP32 titles, and peeking live RAM/EEPROM via `mem8`/`mem16`/`mem32` for Arduboy, Arduboy FX, and NES ROMs.
* **How overall standings are weighted:** Each game marks its main boards as `headline` in `boards.json`. Sovereign Forge ranks each game's top ten (`25, 18, 15, 12, 10, 8, 6, 4, 2, 1`) and sums across games so a 50-track racer weighs the same as a single-board arcade game.
* **Offline play:** Installed as a PWA (or opened once), the service worker caches the console via Sovereign Forge's `/_forge/offline` shell. Offline records stay in local storage and upload with their original `achieved_at` timestamps the next time you launch online.
* **Related write-ups:** [From Arduboy to PlayStation]({% post_url 2026-10-29-from-arduboy-to-playstation-building-games-with-ai %}), [Making a BSides Hardware Badge]({% post_url 2019-12-15-making-a-badge %}), [Promptyly]({% post_url 2026-06-21-promptyly-prompt-driven-single-page-apps-with-git-and-hot-reload %}), [SovereignS3nc]({% post_url 2026-05-25-sovereigns3nc-building-a-decentralized-network-without-a-backend %}), and [TexGen]({% post_url 2026-03-04-texgen-procedural-texture-generator %}).
