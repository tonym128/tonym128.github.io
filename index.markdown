---
layout: splash
permalink: /
header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /images/big_computer-opt.jpg
excerpt: "Hi, I’m Tony. I’m a software engineer, and this is my digital workshop for technical and creative experiments."

feature_row:
  - image_path: /images/2026/12/fissure/poster.jpg
    alt: "Beyond the Fissure: the title over a valley at sunset"
    title: "Beyond the Fissure"
    excerpt: "My own game on the engine of Another World, on 26 consoles from the NES to the Switch, on Windows, Linux and DOS. Play the demo in your browser, or get it where you want it."
    url: "/2026/12/24/beyond-the-fissure.html"
    btn_label: "Play the Demo"
    btn_class: "btn--primary"
  - image_path: /images/2026/12/another-nes-poster.jpg
    alt: "Another World on the 1983 NES"
    title: "Another World on the NES"
    excerpt: "Running Éric Chahi's original 1991 bytecode natively on a 1.79 MHz 6502 inside a 1 MB MMC5 cartridge — with Oklab colour plans, PRG-RAM shadow diffing (+32.8% FPS), dynamic $3F00 backdrops, and 2A03 DPCM audio."
    url: "/2026/12/21/porting-another-world-to-nes-6502-mmc5.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/12/chgame-hero-og-opt.jpg
    alt: "CHGame Uber Console"
    title: "CHGame Uber Console"
    excerpt: "All 16 of my handheld and retro games (CHGame, Arduboy, Arduboy FX, NES and ESP32) in one offline browser console with anonymised global leaderboards and private friend teams, hosted on Sovereign Forge."
    url: "/2026/12/15/chgame-uber-console-on-sovereign-forge.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/10/30/lantern-moth-title.gif
    alt: "From Arduboy to PlayStation"
    title: "From Arduboy to PlayStation"
    excerpt: "Building games with AI on the Arduboy, ESP32, NES, Mega Drive, N64, PlayStation 1, the web and VR. What each machine's constraints taught me, where the time went, and the pipelines that made it work."
    url: "/2026/10/29/from-arduboy-to-playstation-building-games-with-ai.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/06/promptyly-teaser-opt.jpg
    alt: "Promptyly"
    title: "Promptyly"
    excerpt: "A post-mortem and review of Promptyly, a CLI and local daemon that turns natural language prompts into fully functional, local, version-controlled web apps."
    url: "/2026/06/21/promptyly-prompt-driven-single-page-apps-with-git-and-hot-reload.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/05/25/SovereignS3ncPoster-opt.jpg
    alt: "SovereignS3nc"
    title: "SovereignS3nc"
    excerpt: "How far can you go with just S3 and zero hosted compute? Pushing the limits of sovereign networks with SovereignS3nc."
    url: "/2026/05/25/sovereigns3nc-building-a-decentralized-network-without-a-backend.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/04/debugging-opt.jpg
    alt: "Debugging the Novel"
    title: "Debugging the Novel"
    excerpt: "How a weekend experiment turned into building a nine-book cyberpunk series using AI and LLMs."
    url: "/2026/04/25/debugging-the-novel-how-i-built-a-9-book-cyberpunk-series-with-ai.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/peakylight/main-interface-opt.jpg
    alt: "Peakylight"
    title: "Peakylight"
    excerpt: "An interactive 3D map tool that visualizes terrain shadows and actual sunlight hours."
    url: "/2025/12/07/peakylight-chasing-shadows.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/04/whisper-cpp-opt.jpg
    alt: "Shhh, keep quiet!"
    title: "Shhh, keep quiet!"
    excerpt: "Building a Telegram bot with Whisper.cpp and a Raspberry Pi to automatically transcribe voice notes."
    url: "/2023/08/13/keeping-it-quite-whispercpp-raspberry-pi-python-and-a-telegram-bot.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
  - image_path: /images/2026/04/texgen-opt.jpg
    alt: "TexGen"
    title: "TexGen"
    excerpt: "Creating TexGen, a lightweight JavaScript library for generating procedural GLSL textures on the fly."
    url: "/2026/03/04/texgen-procedural-texture-generator.html"
    btn_label: "Read More"
    btn_class: "btn--primary"
---

{% include feature_row %}

<style>
  /* Flexbox overrides for Minimal Mistakes Feature Row to ensure equal heights and aligned buttons */
  .feature__wrapper {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
  }
  .feature__item {
    display: flex;
    flex-direction: column;
    margin-bottom: 2rem;
  }
  .feature__item .archive__item {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  /* Standardize image sizes and crop them beautifully */
  .feature__item .archive__item-teaser {
    flex-shrink: 0;
    margin-bottom: 0;
  }
  .feature__item .archive__item-title {
    margin-top: 0.25rem;
  }
  .feature__item .archive__item-teaser img {
    height: 200px;
    object-fit: cover;
    width: 100%;
    display: block;
  }
  .feature__item .archive__item-teaser img[src*="texgen-opt"] {
    object-position: top left;
  }
  .feature__item .archive__item-teaser img[src*="lantern-moth-title"] {
    object-position: center 20%;
  }
  .feature__item .archive__item-teaser img[src*="chgame-hero-og"] {
    object-fit: contain;
    background: #0b1022;
  }
  /* Push the button to the bottom of the card */
  .feature__item .archive__item-body {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }
  .feature__item .archive__item-body > p:last-child {
    margin-top: auto;
    margin-bottom: 0;
  }
</style>
