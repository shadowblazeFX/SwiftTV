<div align="center">

<img src="docs/media/swifttv-hero.svg" alt="SwiftTV — Ultra-Fast Android TV & Google TV Launcher" width="100%" />

<br />

[![GitHub Stars](https://img.shields.io/github/stars/shadowblazeFX/SwiftTV?style=for-the-badge&logo=github&color=38BDF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/shadowblazeFX/SwiftTV?style=for-the-badge&logo=android&color=34D399&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/shadowblazeFX/SwiftTV/total?style=for-the-badge&color=818CF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases)
[![APK Size](https://img.shields.io/badge/APK_Size-~320_KB-0EA5E9?style=for-the-badge&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
[![Android TV](https://img.shields.io/badge/Android_TV-8.0%2B-14B8A6?style=for-the-badge&logo=android&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)

<h3>
  <a href="#-live-demo">Demo</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-simple-box-iptv-dial-pad">IPTV Dial Pad</a> •
  <a href="#-installation">Install</a> •
  <a href="#-credits">Credits</a>
</h3>

<p>
  <strong>SwiftTV</strong> is an ultra-lightweight, zero-bloat, ad-free Android TV &amp; Google TV home screen engineered for instant responsiveness, tvOS-grade polish, FIFO background RAM control, fullscreen tvOS Weather, and ADB-free IPTV number dialing.
</p>

</div>

---

## 🎬 Live Demo

<div align="center">
  <img src="docs/media/swifttv-demo.gif" alt="SwiftTV Live Demo — Home Screen, Control Center, Apple TV Mode, Custom Dock Colours, and ADB-Free IPTV Dial Pad" width="92%" />
  <br />
  <sub>
    <em>SwiftTV in action: Home Screen → Control Center &amp; FIFO RAM Limit → Apple TV Mode &amp; Emerald Dock → Compact Simple Box IPTV Dial Pad → Weather &amp; Recent Apps</em>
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
      <sub>Clean frosted glass dock with Auto-All-Apps or Cyclic edge navigation, Continue &amp; Trending shelves, live RAM/Storage meters, Bing Picture of the Day, and fullscreen tvOS Weather.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-control-center.png" alt="SwiftTV Control Center" width="100%" />
      <br />
      <strong>Control Center · Instant ◀ / ▶ Tuning</strong>
      <br />
      <sub>Honest RAM cleaner (shows exact clearable MB or <code>0 MB</code>), FIFO Background Apps Limit (Rec. 2), Remote &amp; IPTV pad, Home mode, Effects, Sleep timer, and Bluetooth audio.</sub>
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
      <img src="docs/media/demo-dialpad.png" alt="SwiftTV Compact Simple Box IPTV Dial Pad" width="100%" />
      <br />
      <strong>Simple Box IPTV Dial Pad (No ADB)</strong>
      <br />
      <sub>Compact symbol-only keypad (<code>123 / 456 / 789 / ★ 0 ↵</code>) powered by LeanKeyboard's IME bridge—type channel numbers inside TiviMate, OTT Navigator &amp; IPTV Smarters without ADB.</sub>
    </td>
  </tr>
</table>

---

## ✨ Key Features

| Area | What SwiftTV Delivers |
| :--- | :--- |
| **⚡ Ultra-Light · ~320 KB** | Zero heavy runtime libraries, cached Outfit fonts, O(1) menu focus, and minimal RAM footprint—silky smooth even on 1 GB–2 GB streaming sticks. |
| **🧭 Skippable First-Time Setup Wizard** | Guided 6-step onboarding (**Home Mode → Looks → Screensaver → Accessibility or ADB *(Accessibility recommended)* → Remote Keys → Default Home Screen**) where every step is 100% skippable and re-openable anytime from **SwiftTV settings → Setup wizard**. |
| **🏠 4 Home Modes** | **Normal** (clean shelves + Bing wallpaper), **Apple TV** (instant per-app channel shelves with multi-channel switching), **Ultra Fast** (zero-bloat speed), and **Custom** (toggle every module individually). |
| **🌤️ Fullscreen tvOS Weather** | Press **Left** from Control Center to open a cinematic fullscreen Apple tvOS-style Weather experience featuring an atmospheric sky gradient, sculptural hero temperature, 8-hour frosted strip, 6-day forecast with thermal range bars, and Feels Like / Humidity / Wind / Daylight cards. |
| **🎨 9 Live Dock Colours &amp; 2 Dock Edge Modes** | Real-time dock themes (`Glass`, `Obsidian`, `Midnight`, `Emerald`, `Crimson`, `Violet`, `Amber`, `Frost`, `App sync`), 3 dock styles, cyclic Neon focus ring, 5 effect presets (**Swift · Fastest** default), and zero right-edge dock clutter—choose **Auto go All Apps** *(default)* or **Cyclic** wrap when pressing Right past the last dock app. |
| **📺 Simple Box IPTV Dial Pad** | Compact 1/3-smaller symbol-only floating keypad (`123 / 456 / 789 / ★ 0 ↵`) powered by LeanKeyboard's IME bridge—zero ADB, zero root, 0 MB idle RAM when closed. |
| **🧹 Honest Clear RAM &amp; FIFO Cap** | **Clear RAM now** displays **only** the actual clearable RAM (showing **`0 MB`** when nothing can be cleared). Forced FIFO Background Apps Limit automatically clears the **very 1st (oldest) opened app** beyond your limit (default: **2 apps, Rec.**), while protecting active LeanKeyboard IME. Double-tap **Home** for compact full-width Recent Apps (`Up` dismisses one by one). |
| **📶 Pro Colour-Coded Wi-Fi** | Glows **emerald green** on strong signal/Ethernet, **warm orange** on fair/weak signal (upper arcs hidden when weak), and shows a crisp monochrome **`/` slash** when offline. |
| **🗂️ Smart Categories &amp; All Apps** | Hold **OK** on any app to move, hide, uninstall, or assign a category (`Streaming`, `Live TV`, `Games`, `Tools`). |
| **🔄 Built-in Self-Updater &amp; Backup** | Verified GitHub Releases self-updater (`SwiftTV settings → Updates`) plus 1-click local JSON backup/restore (`Downloads/SwiftTV-backup.json`). |

---

## 🔢 Simple Box IPTV Dial Pad

Modern TV &amp; streaming remotes omit physical `0–9` buttons. **SwiftTV** replaces them with a single, fast, unobtrusive **Simple Box** floating keypad powered by **LeanKeyboard's zero-ADB IME bridge**:

```text
  1   2   3
  4  [5]  6
  7   8   9
  ★   0   ↵
```

- **Centered on `5`**: Opens right on `5` for 1-hop reach to every digit.
- **Type with `OK`**: Navigate with D-pad and press **OK** to queue channel digits.
- **Favorites (`★`)**: Press **★** to save the current channel or cycle through your favorite IPTV channels.
- **Hide-then-Dial (`↵` or brief pause)**: Press **↵** (or stop typing for `1.15 s`)—the overlay hides first so your IPTV app regains focus cleanly, then dials every digit smoothly one-by-one.

### 2-Step Setup for IPTV Apps (No ADB, No Root)
1. Open **Control Center → Remote &amp; IPTV pad → IPTV key input (LeanKeyboard)**.
2. Tap **Install from Play Store** (or **Direct APK install (GitHub)** right inside SwiftTV), then tap **Set as default keyboard** and select **LeanKeyboard**.
3. Tap **Toggle key (Enable / Disable)** and press any spare remote button to summon/dismiss Simple Box inside TiviMate, OTT Navigator, IPTV Smarters, Televizo, Sparkle TV, and more.

---

## 📥 Installation

1. Download **`SwiftTV-v1.4.0.apk`** (or `swifttv.apk`) from the [**Latest Release**](https://github.com/shadowblazeFX/SwiftTV/releases/latest).
2. Install on your Android TV / Google TV using **Downloader**, **Send Files to TV**, USB drive, or ADB:
   ```bash
   adb install -r SwiftTV-v1.4.0.apk
   ```
3. Launch **SwiftTV** and walk through the skippable **Setup Wizard**:
   - Pick your **Home mode**, **Looks**, and **Screensaver**.
   - Enable **Accessibility → SwiftTV** *(recommended)* or use ADB to route **Home** directly to SwiftTV and enable Recent Apps, Remote Keys, and Simple Box Dial Pad.
   - Set **SwiftTV** as your **Default Home Screen**.

> **Google Play Store**: Official Play Store release is planned. Until then, signed release APKs are published exclusively on this repository's [**Releases**](https://github.com/shadowblazeFX/SwiftTV/releases) page.

---

<details>
<summary><strong>❓ FAQ &amp; Quick Tips</strong></summary>

- **How do I open Recent Apps?** Double-press the **Home** button (or open **Control Center → Recent apps**). Press **Up** on any card to clear it immediately.
- **How do I open the tvOS Weather screen?** Navigate up to the top bar, press **Left** past Control Center to highlight the **Weather** pill, and press **OK**.
- **How do I switch between Auto go All Apps and Cyclic dock wrap?** Open **SwiftTV settings → Apps &amp; grid → Dock edge**.
- **Can I re-run the First-Time Setup Wizard later?** Yes—open **SwiftTV settings → Setup wizard** anytime.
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
