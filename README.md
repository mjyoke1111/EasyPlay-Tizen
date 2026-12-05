# Easy Play for Samsung TV (Tizen)

**Easy Play** is a lightweight, remote-first, bring-your-own-sources media and IPTV player built for **Samsung Tizen 5.0–8.0+ Smart TVs** (2019 and newer).

> **Easy Play ships with zero media content and zero preset streaming sources.** You supply your own M3U/IPTV playlists, direct HLS/DASH/MP4 stream URLs, Stremio-compatible addons, or pair with your own self-hosted Easy Play server on your local Wi-Fi network.

---

## Features

- **10-Foot Remote UI:** Full Samsung TV remote navigation (D-pad, Back/Return, Exit, Play/Pause/FF/RW, Channel Up/Down, `0–9` direct IPTV channel zapping) plus Gamepad/controller support and optional 5% TV overscan safe-margin.
- **Native Smart TV Compatibility (Tizen 5.0–8.0):** Classic single-file `file://` package (no ESM/CORS boot errors), ES2017 runtime compatibility, Chromium 63+ layout & focus-ring fallbacks, and hardware MSE decoding for HLS, DASH, MP4, and MPEG-TS.
- **Zero-Typing Quick-Pair:** Auto-discover your self-hosted Easy Play server on Wi-Fi or connect via 6-digit code / QR from your phone.
- **Bring Your Own Sources:** Add your own M3U/IPTV playlists (for example, public free-to-air playlists such as [iptv-org](https://github.com/iptv-org/iptv)), direct stream links, Stremio-compatible addons, or your local media server.
- **Cross-Device Sync:** Sync Continue Watching, Favorites, My List, and playlists with your own local Easy Play server.
- **Full Player Controls:** Quality selection, audio & subtitle track switching, styled subtitles, playback speed, zoom/aspect ratio, and low-memory TV HLS buffering.

---

## Install on Samsung TV

### Via Apps2Samsung (Recommended)
1. Open **Apps2Samsung** and enable **Developer Mode** on your Samsung TV (`Apps` → `12345`).
2. Add this repository under **Settings → Installing → Your sources**:
   ```
   https://github.com/mjyoke1111/EasyPlay-Tizen
   ```
   *(Or download `EasyPlay-Tizen.wgt` from [Releases](https://github.com/mjyoke1111/EasyPlay-Tizen/releases) and use **Install a file...**.)*
3. Launch **Easy Play** on your TV, then open **Settings → Sources** to add your own M3U playlist, Stremio addon, or **Settings → Connection** to pair with your local Easy Play server.

### Via Tizen Studio CLI
Sign `EasyPlay-Tizen.wgt` with your Samsung distributor certificate and install:
```bash
tizen install -n EasyPlay-Tizen.wgt -t <your-tv-device>
```

---

## Redistribution Permission & Licensing

- **Redistribution Permission (Apps2Samsung / Tizen Community Packages):** As the author of Easy Play, I explicitly grant permission to **Apps2Samsung** (`Apps2Samsung/tizen-community-packages`), TV-Store, and end users to download, mirror, bundle, and redistribute the unmodified `.wgt` packages published in this repository's GitHub Releases.
- **No Copyleft / GPL Code:** This package contains **no GPL, LGPL, or AGPL** code. Bundled third-party open-source libraries are permissively licensed:
  - `react` & `react-dom` — MIT License
  - `hls.js` & `mpegts.js` — Apache License 2.0
  - `dashjs` — BSD-3-Clause License
- **Public Privileges Only:** `config.xml` requests only standard public Tizen privileges (`internet`, `network.get`, `volume.set`, `display`, `tv.inputdevice`).

See [LICENSE](LICENSE) for full terms.
