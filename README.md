<div align="center">

# easyPLAY for Samsung TV (Tizen)

**The ultra-fast, cinema-grade, Bring-Your-Own-Sources media, Stremio-addon & IPTV player built specifically for Samsung Tizen 5.0–10.0 Smart TVs.**

[![Latest Release](https://img.shields.io/github/v/release/mjyoke1111/EasyPlay-Tizen?style=flat-square&color=E50914&label=Release)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mjyoke1111/EasyPlay-Tizen/total?style=flat-square&color=22C55E&label=Downloads)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases)
[![Samsung Tizen](https://img.shields.io/badge/Samsung_Tizen-5.0_%E2%80%93_10.0-1428A0?style=flat-square)](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest)
[![Real Tizen 10.0 CI](https://img.shields.io/github/actions/workflow/status/mjyoke1111/EasyPlay/emulator-e2e.yml?branch=main&style=flat-square&label=Real%20Tizen%2010.0%20KVM)](https://github.com/mjyoke1111/EasyPlay/actions/workflows/emulator-e2e.yml)
[![Cold Boot JS](https://img.shields.io/badge/Cold_Boot_JS-%3C900_KB-0EA5E9?style=flat-square)](#-technical-specifications)
[![Price](https://img.shields.io/badge/Free_%26_Ad--Free-Zero_Account-A855F7?style=flat-square)](#-why-easyplay)
[![License: Prebuilt BYO Dist](https://img.shields.io/badge/License-Prebuilt%20BYO%20Dist-A78BFA?style=for-the-badge)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/mjyoke1111/EasyPlay-Tizen?style=for-the-badge&color=FBBF24&label=Stars)](https://github.com/mjyoke1111/EasyPlay-Tizen/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/mjyoke1111/EasyPlay-Tizen?style=for-the-badge&color=38BDF8&label=Forks)](https://github.com/mjyoke1111/EasyPlay-Tizen/network/members)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=071222&labelColor=0B192E)](https://buymeacoffee.com/mjyoke1111)

<br />

<img src="assets/screenshots/01-home-midnight.jpg" alt="easyPLAY for Samsung Tizen TV — Cinema Home Screen" width="100%" />

<br />

<a href="https://mjyoke1111.github.io/EasyPlay/#demos?platform=smart-tv">
  <img src="assets/demos/demo-smart-tv-thumb.jpg" alt="▶ Watch easyPLAY Samsung Smart TV Voiced Demo (1080p + Captions)" width="760" />
</a>

<br />

> **▶ Watch the Voiced Samsung Smart TV Demo (1080p + Captions):** [Interactive Demo Theater](https://mjyoke1111.github.io/EasyPlay/#demos?platform=smart-tv) · [Play `demo-smart-tv.mp4`](assets/demos/demo-smart-tv.mp4) · [English Captions (`.vtt`)](assets/demos/demo-smart-tv.vtt)

</div>

> **100% Bring-Your-Own-Sources (BYO):** **easyPLAY** ships with **zero media content**, **zero preset streaming sites**, **zero ads**, and **zero required accounts**. Bring your own Stremio / Nuvio HTTP stream addons, AIOMetadata catalogs, M3U / Xtream / Stalker IPTV playlists, direct HLS/DASH/MP4 streams, or pair with your own local easyPLAY LAN server. Public Tizen privileges only.

---

## Why easyPLAY

Most Samsung TV media players are either slow, locked behind paid subscriptions, limited to a single protocol (only IPTV *or* only Stremio), or crash on Tizen 5.0–5.5 (2019–2020) sets. **easyPLAY combines everything into one featherweight 10-foot cinema app:**

| Capability | easyPLAY Tizen (`v3.9.10`) | Typical Samsung TV Players |
|---|---|---|
| **Cold-Boot Weight** | **< 800 KB** (`686 KB` BYO cold-boot JS, `900 KB` `.wgt`, pre-paint `.is-tv`, GPU outline focus rings, lazy-loads `vendor/{standalone,i18n-locales,party-engine,hls,dash,mpegts}.js`, `prelaunch.support`, zero idle rail observers) | 2.5–6 MB upfront parse or broken ESM on `file://` |
| **Stremio & Nuvio HTTP Stream Addons + Multi-Debrid** | **Standalone on TV** (`https://…/manifest.json`, `stremio://…`, `nuvio://…`, up to 24 stream / 16 catalog / 8 parallel subtitle addons, **Real-Debrid / TorBox / AllDebrid / Premiumize**, **Smart Auto-Play & Dolby Vision Fallback**) | Requires PC proxy, paid subscription, or account login |
| **AIOMetadata + Customizable Home Rows** | **Standalone on TV** (reorder/toggle Home rails, title logos, age ratings, cast, `/platform/*` hubs, **Surprise Me** discovery) | Hardcoded catalogs only |
| **Living-Room Player Controls** | **Auto-Recovery Watchdog**, **Progressive Hold-Seek**, **Trailer-Free 4K Source Racing**, **Video Enhancer**, **Audio DSP**, **Dual Subtitles**, **Overlay Swipe Watch Party Lounge**, **Sleep Timer** (`15–90m`), **Auto-Skip Intro/Recap** & quick `-0.5s/+0.5s` subtitle timing | Basic play/pause only |
| **Live IPTV (M3U, Xtream Codes, Stalker)** | **Built-in** virtualized 100k channel engine, **24h EPG Timeline Grid**, **2-Up Multi-View**, category filtering & **`0–9` numpad channel zapping** | Separate paid IPTV app required |
| **1-URL Universal Bundle Import** | Paste **one URL** (addon, AIOMetadata, M3U, or multi-addon JSON bundle) | Retype every link individually on TV remote |
| **Themes & TV Ergonomics** | **6 Cinema Themes × 6 Accents** (incl. OLED Black & Daylight) + **5% Overscan safe-margin** + modal D-pad focus traps | Fixed single dark theme |
| **Controls** | Full **Samsung Remote** (`0–9`, Back/Return, Media keys, Ch +/-) + **Gamepad** + Samsung IME Done/Cancel (`65376`/`65385`) & spatial input escape | Partial D-pad only |
| **Optional LAN Server Companion** | **6-digit QR Quick-Pair**, Wi-Fi auto-discovery, cross-device Continue Watching & My List sync, **34-op FastAnything Rust-accelerated companion server** (with `matchDebridCloudBatchNative` & `probeManifestNative`) | Cloud account required |
| **Languages** | **7 languages** (English, German, Spanish, Portuguese, Indonesian, Hindi, Arabic RTL) | English only |
| **Cost & Privacy** | **100% Free, Ad-Free, Zero Telemetry, Zero Account** | Paid tiers / ads / tracking |

---

## Interface & Screen Tour (Real 1080p Samsung Tizen Captures)

### 1. Cinema Home Screen
Full-bleed widescreen hero carousel, quick category shortcuts, Continue Watching, My List, custom AIOMetadata Home rails, and Streaming Platform hubs — tuned for crisp 10-foot readability and instant D-pad focus rings.

![easyPLAY Tizen Home Screen](assets/screenshots/01-home-midnight.jpg)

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
One input box in **Settings → Sources** auto-detects whatever you paste: a **Stremio / Nuvio HTTP stream addon** (`https://…/manifest.json`, `stremio://…`, or `nuvio://…`), **AIOMetadata**, up to **8 parallel Stremio subtitle addons**, an **M3U IPTV playlist**, a custom source index, or an **easyPLAY JSON bundle** that configures all of them in one click.

![Settings Sources and Universal Importer](assets/screenshots/06-settings-sources.jpg)

---

### 7. Six Cinema Themes × Six Accents (+ OLED Black & 5% Overscan)
Tailor the interface to your living room with **Midnight**, **OLED Black** (`#000000` true black for Samsung QD-OLED sets), **Obsidian**, **Aurora**, **Ember**, and **Daylight**, paired with **6 accent colors**, adjustable card density, reduced-motion mode, and a **5% TV overscan safe-margin** toggle.

![Appearance Themes and Accent Colors](assets/screenshots/07-themes-appearance.jpg)

---

## Install on Samsung TV

### Option 1: Via Apps2Samsung (Recommended — No Tizen Studio Needed)
1. On your Samsung TV: open **Apps** → press **`1` `2` `3` `4` `5`** on the remote → enable **Developer Mode**, enter your PC's IP address, and reboot the TV.
2. Open **Apps2Samsung**, search for **easyPLAY Tizen** in the community catalog, and click **Install**.
3. Launch **easyPLAY** from the TV Apps row.

> **Automatic Updates via Apps2Samsung:** Every tagged GitHub Release published in [`mjyoke1111/EasyPlay-Tizen/releases`](https://github.com/mjyoke1111/EasyPlay-Tizen/releases) attaches the single verified `EasyPlay-Tizen.wgt` package (with its SHA-256 checksum published in the release notes). Apps2Samsung's automated `sync-packages.yml` workflow polls published releases every **2 hours**, automatically updating the community catalog to the latest verified release with no manual intervention required.

### Option 2: Direct `.wgt` Download (Tizen Studio / Device Manager)
1. Download `EasyPlay-Tizen.wgt` from the [Latest Release](https://github.com/mjyoke1111/EasyPlay-Tizen/releases/latest) and verify its SHA-256 checksum.
2. Sign with your Samsung distributor certificate (public-level privileges only — no partner certificate needed) and install:
   ```bash
   tizen install -n EasyPlay-Tizen.wgt -t <your-tv-name>
   ```

---

## 30-Second BYO Setup Guide

**easyPLAY** works **100% standalone on your Samsung TV** (no PC required), or paired with your own self-hosted LAN server:

1. **Stremio / Nuvio HTTP Stream Addons (Standalone on TV):**
   Open **Settings → Sources** → paste any Stremio-protocol HTTP stream addon URL (`https://…/manifest.json`, `stremio://…`, or `nuvio://…`, e.g., Debrid-backed addons, AIOStreams, Nuvio HTTP stream addons, or your self-hosted Jellyfin/Plex Stremio addon) → press **Import**.
   *(Direct HTTP/HLS/DASH/MP4 stream URLs play natively on the TV; raw P2P `infoHash` Debrid auto-resolution and sandboxed Nuvio JS scrapers work automatically whenever paired to your local easyPLAY Desktop/Docker server.)*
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
5. **Optional Local easyPLAY LAN Server (Zero-Typing Quick-Pair QR):**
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

- **Supported TVs:** Samsung Tizen **5.0 – 10.0** (2019–2026+ models; Chromium 63+ ES2017 runtime, CSS fallbacks for older Chromium engines; verified in CI on real Tizen 10.0 OS KVM WRT)
- **Package ID:** `EasyPlayTV` (`EasyPlayTV.EasyPlay`, exact 10-character Tizen compliant)
- **Packaging:** Classic `file://` IIFE bundle (**`686 KB`** BYO cold-boot JS / **`900 KB`** `.wgt`) + lazy-loaded Chrome 63-safe `vendor/{standalone.js,i18n-locales.js,party-engine.js,hls.min.js,dash.all.min.js,mpegts.js}`
- **Tizen Privileges (Public Only):** `internet`, `network.get`, `volume.set`, `display`, `tv.inputdevice`, `productinfo` (4K UHD panel detection) + hardware MSE (`use.mse`, `use.mse.encrypted`) + `prelaunch.support`
- **Documentation & Support:** [easyPLAY Main Repository](https://github.com/mjyoke1111/EasyPlay) · [easyPLAY Homepage](https://mjyoke1111.github.io/EasyPlay/) · [Smart TV Build & Install Guide](https://github.com/mjyoke1111/EasyPlay/blob/main/docs/BUILD-TV.md) · [Addons, Debrid & IPTV Guide](https://github.com/mjyoke1111/EasyPlay/blob/main/docs/ADDONS-AND-DEBRID.md) · [Support & Troubleshooting](https://github.com/mjyoke1111/EasyPlay/blob/main/SUPPORT.md)
- **License:** See [LICENSE](LICENSE)

## Support

<p align="center">
  If <strong>easyPLAY for Samsung TV</strong> saves you time, consider supporting ongoing development:
</p>
<p align="center">
  <a href="https://buymeacoffee.com/mjyoke1111" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="48">
  </a>
</p>
