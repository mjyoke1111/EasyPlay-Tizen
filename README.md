<div align="center">

# Easy Play for Samsung TV (Tizen)

**The ultra-fast, cinema-grade, Bring-Your-Own-Sources media, Stremio-addon & IPTV player built specifically for Samsung Tizen 5.0–8.0+ Smart TVs.**

[![Latest Release](https://img.shields.io/github/v/release/mjyoke1111/EasyPlay-Tizen?style=flat-square&color=E50914&label=Release)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mjyoke1111/EasyPlay-Tizen/total?style=flat-square&color=22C55E&label=Downloads)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases)
[![Samsung Tizen](https://img.shields.io/badge/Samsung_Tizen-5.0_%E2%80%93_8.0%2B-1428A0?style=flat-square)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest)
[![Cold Boot JS](https://img.shields.io/badge/Cold_Boot_JS-788_KB-0EA5E9?style=flat-square)](#-technical-specifications)
[![Price](https://img.shields.io/badge/Free_%26_Ad--Free-Zero_Account-A855F7?style=flat-square)](#-why-easy-play)

<br />

<img src="assets/preview.jpg" alt="Easy Play for Samsung Tizen TV — Cinema Home Screen" width="100%" />

</div>

> **100% Bring-Your-Own-Sources (BYO):** Easy Play ships with **zero media content**, **zero preset streaming sites**, **zero ads**, and **zero required accounts**. Bring your own Stremio / Nuvio HTTP stream addons, AIOMetadata catalogs, M3U / Xtream / Stalker IPTV playlists, direct HLS/DASH/MP4 streams, or pair with your own local Easy Play LAN server. Public Tizen privileges only.

---

## Why Easy Play

Most Samsung TV media players are either slow, locked behind paid subscriptions, limited to a single protocol (only IPTV *or* only Stremio), or crash on Tizen 5.0–5.5 (2019–2020) sets. **Easy Play combines everything into one featherweight 10-foot cinema app:**

| Capability | Easy Play Tizen (`v3.0.0`) | Typical Samsung TV Players |
|---|---|---|
| **Cold-Boot Weight** | **788 KB** classic `file://` JS (lazy-loads HLS / DASH / MPEG-TS on play) | 2.5–6 MB upfront parse or broken ESM on `file://` |
| **Stremio & Nuvio HTTP Stream Addons** | **Standalone on TV** (`https://…/manifest.json` & `stremio://…`, pre-play **Stream Picker** with `4K`/`1080p`/`720p` chips) | Requires PC proxy or Stremio account login |
| **AIOMetadata + Streaming Platform Pages** | **Standalone on TV** (custom Home rails, title logos, age ratings, cast, `/platform/*` hubs, **Surprise Me** discovery) | Hardcoded catalogs only |
| **Living-Room Player Controls** | **Built-in Sleep Timer** (`15–90m` + end-of-episode HUD), **Auto-Skip Intro/Recap**, quick `-0.5s/+0.5s` subtitle timing & live stream specs pill | Basic play/pause only |
| **Live IPTV (M3U, Xtream Codes, Stalker)** | **Built-in** with EPG, category filtering & **`0–9` numpad channel zapping** | Separate paid IPTV app required |
| **1-URL Universal Bundle Import** | Paste **one URL** (addon, AIOMetadata, M3U, or multi-addon JSON bundle) | Retype every link individually on TV remote |
| **Themes & TV Ergonomics** | **6 Cinema Themes × 6 Accents** (incl. OLED Black & Daylight) + **5% Overscan safe-margin** | Fixed single dark theme |
| **Controls** | Full **Samsung Remote** (`0–9`, Back/Return, Media keys, Ch +/-) + **Gamepad** | Partial D-pad only |
| **Optional LAN Server Companion** | **6-digit QR Quick-Pair**, Wi-Fi auto-discovery, cross-device Continue Watching & My List sync, Rust-accelerated desktop server (`14×` subtitle sync) | Cloud account required |
| **Languages** | **7 languages** (English, German, Spanish, Portuguese, Indonesian, Hindi, Arabic RTL) | English only |
| **Cost & Privacy** | **100% Free, Ad-Free, Zero Telemetry, Zero Account** | Paid tiers / ads / tracking |

---

## Interface & Screen Tour (Real 1080p Samsung Tizen Captures)

### 1. Cinema Home Screen
Full-bleed widescreen hero carousel, quick category shortcuts, Continue Watching, My List, custom AIOMetadata Home rails, and Streaming Platform hubs — tuned for crisp 10-foot readability and instant D-pad focus rings.

![Easy Play Tizen Home Screen](assets/screenshots/01-home-midnight.jpg)

---

### 2. Individual Streaming Platform Hubs (via AIOMetadata)
Connect your own AIOMetadata manifest to browse dedicated platform pages (Netflix, Disney+, Prime Video, Apple TV+, Max, Hulu, Paramount+, Peacock, Crunchyroll, and more) with infinite scroll directly on your Samsung TV.

![Streaming Platform Hub](assets/screenshots/02-platform-netflix.jpg)

---

### 3. Rich Title Detail Screen
Full-screen artwork, official title logos, IMDb & age-rating badges, runtime, cast pills, season/episode picker, My List toggle, and instant **Play** powered directly by your configured Stremio / Nuvio HTTP stream addons.

![Title Detail Screen](assets/screenshots/03-title-detail.jpg)

---

### 4. 10-Foot 4K Player & On-Screen Controls
Hardware MSE playback for **HLS, DASH, MP4, and MPEG-TS** with lazy-loaded playback engines (`hls.js`, `dashjs`, `mpegts.js`), live source & quality switcher (4K / 1080p / 720p), audio tracks, styled subtitles (size, color, background, timing offset), playback speed, zoom/aspect ratio, and low-memory TV buffer tuning.

![Player On-Screen Controls](assets/screenshots/04-player-osd.jpg)

---

### 5. Live IPTV & Numpad Channel Zapping
Add unlimited **M3U / M3U8**, **Xtream Codes**, or **Stalker Portal** playlists with category sidebar, search, EPG support, and instant **`0–9`** remote number-pad channel zapping.

![Live IPTV Browser](assets/screenshots/05-iptv-live.jpg)

---

### 6. 1-URL Universal Addon, Bundle & Quick-Pair Setup
One input box in **Settings → Sources** auto-detects whatever you paste: a **Stremio / Nuvio HTTP stream addon** (`https://…/manifest.json` or `stremio://…`), **AIOMetadata**, a **Stremio subtitle addon**, an **M3U IPTV playlist**, a custom source index, or an **Easy Play JSON bundle** that configures all of them at once.

![Settings Sources and Universal Importer](assets/screenshots/06-settings-sources.jpg)

---

### 7. Six Cinema Themes × Six Accents (+ OLED Black & 5% Overscan)
Tailor the interface to your living room with **Midnight**, **OLED Black** (`#000000` true black for Samsung QD-OLED sets), **Cinema**, **Slate**, **Ember**, and **Daylight**, paired with **6 accent colors**, adjustable card density, reduced-motion mode, and a **5% TV overscan safe-margin** toggle.

![Appearance Themes and Accent Colors](assets/screenshots/07-themes-appearance.jpg)

---

## Install on Samsung TV

### Option 1: Via Apps2Samsung (Recommended — No Tizen Studio Needed)
1. On your Samsung TV: open **Apps** → press **`1` `2` `3` `4` `5`** on the remote → enable **Developer Mode**, enter your PC's IP address, and reboot the TV.
2. Open **Apps2Samsung**, search for **EasyPlay Tizen** in the community catalog, and click **Install**.
3. Launch **Easy Play** from the TV Apps row.

### Option 2: Direct `.wgt` Download (Tizen Studio / Device Manager)
1. Download `EasyPlay-Tizen.wgt` from the [Latest Release](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest) and verify its SHA-256 checksum.
2. Sign with your Samsung distributor certificate (public-level privileges only — no partner certificate needed) and install:
   ```bash
   tizen install -n EasyPlay-Tizen.wgt -t <your-tv-name>
   ```

---

## 30-Second BYO Setup Guide

Easy Play works **100% standalone on your Samsung TV** (no PC required), or paired with your own self-hosted LAN server:

1. **Stremio / Nuvio HTTP Stream Addons (Standalone on TV):**
   Open **Settings → Sources** → paste any Stremio-protocol HTTP stream addon URL (`https://…/manifest.json` or `stremio://…`, e.g., Debrid-backed addons, AIOStreams, Nuvio HTTP stream addons, or your self-hosted Jellyfin/Plex Stremio addon) → press **Import**.
   *(Direct HTTP/HLS/DASH/MP4 stream URLs play natively on the TV; raw P2P `infoHash`-only torrent links without an HTTP/Debrid proxy are not supported in TV browsers.)*
2. **AIOMetadata Catalogs & Platform Hubs (Standalone on TV):**
   Open **Settings → Sources** (or **Settings → AIOMetadata**) → paste your AIOMetadata `manifest.json` or `stremio://…` link to enable custom Home rails, title logos, age ratings, cast photos, and individual streaming platform pages.
3. **Live IPTV Playlists (Standalone on TV):**
   Open **IPTV** (or paste an `.m3u` / `.m3u8` URL in **Settings → Sources**) to add M3U, Xtream Codes, or Stalker playlists (for example, public free-to-air lists such as [iptv-org](https://github.com/iptv-org/iptv)).
4. **One-URL Multi-Addon Bundle (Zero Repeated Typing):**
   Host your own JSON file (e.g., on a personal gist or LAN HTTP server) and paste its single URL into **Settings → Sources** to configure everything in one click:
   ```json
   {
     "streamAddons": [
       "https://your-stream-addon.example/manifest.json"
     ],
     "aioUrl": "https://your-aiometadata.example/manifest.json",
     "subtitleAddon": "https://your-subtitle-addon.example/manifest.json",
     "playlists": [
       { "name": "My IPTV", "url": "https://your-iptv.example/playlist.m3u" }
     ]
   }
   ```
5. **Optional Local Easy Play LAN Server (Zero-Typing Quick-Pair QR):**
   Open **Settings → Connection** → select your auto-discovered local server or enter its LAN IP → scan the **6-digit QR code** on your phone to pair and sync Continue Watching, My List, Favorites, and Playlists across devices.

---

## Samsung Remote & Gamepad Controls

| Remote / Gamepad Key | Action |
|---|---|
| **D-Pad / Left Stick** | Spatial focus navigation across rows, grids, settings & player controls |
| **Enter / OK / A** | Open title, play/pause, toggle switches & pick tracks |
| **Back / Return / B** | Close menu/player, cancel channel zap, navigate back, or exit app cleanly from Home |
| **`0` – `9` Numpad** | Direct IPTV channel number zapping inside Player |
| **Ch Up / Ch Down** | Next / previous IPTV channel |
| **Play / Pause / FF / RW** | Native Samsung hardware media transport controls |
| **Stop / Exit** | Stop playback / exit Tizen app |

---

## Technical Specifications

- **Supported TVs:** Samsung Tizen **5.0 – 8.0+** (2019–2025+ models; Chromium 63+ ES2017 runtime, CSS fallbacks for older Chromium engines)
- **Package ID:** `EasyPlayTV` (`EasyPlayTV.EasyPlay`, exact 10-character Tizen compliant)
- **Packaging:** Classic `file://` IIFE bundle (**788 KB** cold-boot JS) + lazy-loaded Chrome 63-safe `vendor/{hls.min.js,dash.all.min.js,mpegts.js}`
- **Tizen Privileges (Public Only):** `internet`, `network.get`, `volume.set`, `display`, `tv.inputdevice` + hardware MSE (`use.mse`, `use.mse.encrypted`)
- **License:** See [LICENSE](LICENSE)
