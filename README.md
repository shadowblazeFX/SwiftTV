<div align="center">

<img src="docs/media/swifttv-hero.svg" alt="SwiftTV — Ultra-Fast Android TV & Google TV Launcher" width="100%" />

<br />

[![GitHub Stars](https://img.shields.io/github/stars/shadowblazeFX/SwiftTV?style=for-the-badge&logo=github&color=38BDF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/shadowblazeFX/SwiftTV?style=for-the-badge&logo=android&color=34D399&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/shadowblazeFX/SwiftTV/total?style=for-the-badge&color=818CF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases)
[![APK Size](https://img.shields.io/badge/APK_Size-~300_KB-0EA5E9?style=for-the-badge&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
[![Android TV](https://img.shields.io/badge/Android_TV-8.0%2B-14B8A6?style=for-the-badge&logo=android&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)

<h3>
  <a href="#-live-demo">Demo</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-adb-free-iptv-dial-pad">IPTV Dial Pad</a> •
  <a href="#-installation">Install</a> •
  <a href="#-credits">Credits</a>
</h3>

<p>
  <strong>SwiftTV</strong> is an ultra-lightweight, zero-bloat, ad-free Android TV &amp; Google TV home screen engineered for instant responsiveness, tvOS-grade polish, FIFO background RAM control, and ADB-free IPTV number dialing.
</p>

</div>

---

## 🎬 Live Demo

<div align="center">
  <img src="docs/media/swifttv-demo.gif" alt="SwiftTV Live Demo — Home Screen, Control Center, Apple TV Mode, Custom Dock Colours, and ADB-Free IPTV Dial Pad" width="92%" />
  <br />
  <sub>
    <em>Recorded directly from SwiftTV: Home Screen → Control Center &amp; FIFO RAM Limit → Apple TV Mode &amp; Emerald Dock → Floating D-Pad IPTV Dial Pad (Tap &amp; Simple Box) → Home Weather &amp; Compact Recent Apps</em>
    <br />
    📹 <a href="docs/media/swifttv-demo.mp4">Watch full-resolution MP4 Demo Video</a>
  </sub>
</div>

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-home.png" alt="SwiftTV Home Screen Dark Mode" width="100%" />
      <br />
      <strong>Home Screen · Dark Cinema Mode</strong>
      <br />
      <sub>6-app frosted glass dock, Continue &amp; Trending shelves, live RAM/Storage meters, Bing Picture of the Day, and direct Home Weather access.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-control-center.png" alt="SwiftTV Control Center" width="100%" />
      <br />
      <strong>Control Center · Instant ◀ / ▶ Tuning</strong>
      <br />
      <sub>Live RAM cleaner, FIFO Background Apps Limit (Rec. 2), Remote &amp; IPTV pad, Home mode, Effects, Sleep timer, and Bluetooth audio.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-appletv.png" alt="SwiftTV Apple TV Mode & Custom Dock Colours" width="100%" />
      <br />
      <strong>Apple TV Mode &amp; 9 Live Dock Colours</strong>
      <br />
      <sub>Per-app featured channel shelves with multi-channel switching, Day/Night themes, cyclic Neon focus ring, and custom Emerald/Aurora docks.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-dialpad.png" alt="SwiftTV Floating D-Pad Dial Pad" width="100%" />
      <br />
      <strong>ADB-Free IPTV D-Pad Dial Pad</strong>
      <br />
      <sub>Floating obsidian-glass overlay with <code>LEANKEY</code> hardware key injection—type channel numbers inside TiviMate, OTT Navigator &amp; IPTV Smarters without ADB.</sub>
    </td>
  </tr>
</table>

---

## ✨ Key Features

| Area | What SwiftTV Delivers |
| :--- | :--- |
| **⚡ Ultra-Light · ~300 KB** | Zero heavy runtime libraries, cached Outfit fonts, O(1) menu focus, and minimal RAM footprint—silky smooth even on 1 GB–2 GB streaming sticks. |
| **🏠 4 Home Modes** | **Normal** (clean shelves + Bing wallpaper), **Apple TV** (instant per-app channel shelves with multi-channel switching), **Ultra Fast** (zero-bloat speed), and **Custom** (toggle every module individually). |
| **🎨 9 Live Dock Colours & 5 Effects** | Real-time dock themes (`Glass`, `Obsidian`, `Midnight`, `Emerald`, `Crimson`, `Violet`, `Amber`, `Frost`, `App sync`), 3 dock styles, cyclic Neon focus ring, and 5 effect presets (**Swift · Fastest** default). |
| **📺 ADB-Free IPTV Dial Pad** | Compact (1/3-smaller) dual-mode floating D-pad number pad (**D-Pad Tap** &amp; symbol-only **Simple Box** `123 / 456 / 789 / ★ 0 ↵`) powered by LeanKeyboard's IME bridge—zero ADB, zero root, 0 MB idle RAM when closed. |
| **🧹 Forced FIFO RAM Cap & Recents** | Automatically force-clears the **very 1st (oldest) opened app** once you exceed your set background limit (default: **2 apps, Rec.**), while protecting active LeanKeyboard IME. Double-tap **Home** for compact full-width Recent Apps (`Up` dismisses one by one). |
| **🌤️ Top-Bar Weather & Pro Wi-Fi** | Press **Left** from Control Center to open hourly/daily Weather directly from Home. Pro Wi-Fi icon glows **emerald green** on strong signal/Ethernet, **warm orange** on fair/weak signal (upper arcs hidden when weak), and shows a crisp monochrome `/` slash when offline. |
| **🗂️ Smart Categories & All Apps** | Hold **OK** on any app to move, hide, uninstall, or assign a category (`Streaming`, `Live TV`, `Games`, `Tools`), with an auto-hiding sliding All Apps button. |
| **🔄 Built-in Self-Updater & Backup** | Verified GitHub Releases self-updater (`SwiftTV settings → Updates`) plus 1-click local JSON backup/restore (`Downloads/SwiftTV-backup.json`). |

---

## 🔢 ADB-Free IPTV Dial Pad

Modern TV &amp; streaming remotes omit physical `0–9` buttons. **SwiftTV** solves this cleanly with two ergonomic D-pad modes and a **zero-ADB LeanKeyboard IME bridge**:

### Two Ultra-Fast Input Styles

<table>
  <tr>
    <th width="50%">Mode 1: D-Pad Tap Mode (Default)</th>
    <th width="50%">Mode 2: Simple Box (1–9, ★, 0, ↵)</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li><code>▲</code> ×1 = <strong>1</strong> · ×2 = <strong>2</strong> · ×3 = <strong>3</strong></li>
        <li><code>◀</code> = <strong>4</strong> <em>(instant)</em></li>
        <li><code>OK</code> ×1 = <strong>5</strong> · ×2 = <strong>0</strong></li>
        <li><code>▶</code> = <strong>6</strong> <em>(instant)</em></li>
        <li><code>▼</code> ×1 = <strong>7</strong> · ×2 = <strong>8</strong> · ×3 = <strong>9</strong></li>
      </ul>
      <sub>320 ms rhythmic commit · Live dot meter (<code>● ○ ○</code>) · Instant on max tap</sub>
    </td>
    <td>
      <pre>  1   2   3
  4  [5]  6
  7   8   9
  ★   0   ↵</pre>
      <sub>Compact 1/3-smaller symbol-only keypad starting on <strong>5</strong>: navigate freely with D-pad, press <strong>OK</strong> to type digits, <strong>★</strong> to save/cycle favorite channels, and <strong>↵</strong> (or pause briefly) to hide the overlay first and dial each digit smoothly one-by-one. Press <strong>Menu / Info</strong> to switch styles live.</sub>
    </td>
  </tr>
</table>

### 2-Step Setup for IPTV Apps (No ADB, No Root)
1. Open **Control Center → Remote &amp; IPTV pad → IPTV key input (LeanKeyboard)**.
2. Tap **Install from Play Store** (or **Direct APK install (GitHub)** right inside SwiftTV), then tap **Set as default keyboard** and select **LeanKeyboard**.
3. Tap **Toggle key (Enable / Disable)** and press any spare remote button to summon/dismiss the Dial Pad inside TiviMate, OTT Navigator, IPTV Smarters, Televizo, Sparkle TV, and more.

---

## 📥 Installation

1. Download **`SwiftTV-v1.3.1.apk`** (or `swifttv.apk`) from the [**Latest Release**](https://github.com/shadowblazeFX/SwiftTV/releases/latest).
2. Install on your Android TV / Google TV using **Downloader**, **Send Files to TV**, USB drive, or ADB:
   ```bash
   adb install -r SwiftTV-v1.3.1.apk
   ```
3. Launch **SwiftTV** and complete the short **Finish setup** checklist:
   - Turn on **Settings → Accessibility → SwiftTV** (routes **Home** directly to SwiftTV and enables Turn Off, Recent Apps, Remote Keys, and Dial Pad).
   - *(Optional)* Enable **Notification access → SwiftTV** for live Watch Next / Now Playing tracking.

> **Google Play Store**: Official Play Store release is planned. Until then, signed release APKs are published exclusively on this repository's [**Releases**](https://github.com/shadowblazeFX/SwiftTV/releases) page.

---

<details>
<summary><strong>❓ FAQ &amp; Quick Tips</strong></summary>

- **How do I open Recent Apps?** Double-press the **Home** button (or open **Control Center → Recent apps**). Press **Up** on any card to clear it immediately.
- **How do I access Weather from the Home screen?** Navigate up to the top bar, press **Left** past Control Center to highlight the **Weather** pill, and press **OK** for hourly/daily forecasts or to change your city.
- **How do I go back to my TV's stock home screen?** Uninstall SwiftTV from **Settings → Apps → SwiftTV → Uninstall** (or turn off SwiftTV's Accessibility service).
- **Does SwiftTV show ads or collect telemetry?** Never. SwiftTV is 100% ad-free and tracker-free.

</details>

---

## 🤝 Credits

**SwiftTV** is created and maintained by [**shadowblazeFX**](https://github.com/shadowblazeFX) — Copyright © 2026 shadowblazeFX. **All Rights Reserved.**

SwiftTV gratefully acknowledges open-source tools, APIs, and inspiration from across the Android TV ecosystem (full third-party notices available inside the app under **SwiftTV settings → About**):

- **Third-Party Open-Source Projects &amp; Ecosystem**:
  [CleanYourTV](https://github.com/Gathin23/cleanyourtv) ·
  [Free My TV](https://github.com/simbasjungles/free-my-tv) ·
  [GlassLauncher](https://github.com/tlfares/GlassLauncher) ·
  [Home Deck](https://github.com/glidiandev/home-deck) ·
  [LeanKeyboard](https://github.com/yuliskov/LeanKeyboard) ·
  [Luma](https://github.com/0xProbabillity/luma-tv) ·
  [Matinee](https://github.com/Jarvis322/matinee) ·
  [Plume Launcher](https://github.com/aradhyas8/Plume_Launcher) ·
  [Project Nayuki](https://www.nayuki.io/page/qr-code-generator-library) ·
  [Talkies](https://github.com/rajupp/talkies) ·
  [tvOS Launcher](https://github.com/techgenius1/tvOS-Launcher)
- **Public Data &amp; Typography**:
  [TMDB](https://www.themoviedb.org) *(uses TMDB APIs, not endorsed or certified by TMDB)* ·
  [StreamRadar India](https://streamradar.bricksgenius.com) ·
  [Open-Meteo](https://open-meteo.com/) &amp; [MET Norway](https://api.met.no) *(CC BY 4.0)* ·
  [NOAA Aviation Weather](https://aviationweather.gov) ·
  [ESPN](https://www.espn.com) ·
  [Cloudflare](https://speed.cloudflare.com) ·
  [Bing Picture of the Day](https://www.bing.com) ·
  [Outfit Font](https://fonts.google.com/specimen/Outfit) *(SIL OFL 1.1)*

---

<div align="center">
  <sub>If SwiftTV makes your TV faster and cleaner, consider leaving a ⭐ on GitHub!</sub>
</div>
