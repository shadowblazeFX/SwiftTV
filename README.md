<div align="center">

<img src="docs/media/swifttv-hero.svg" alt="SwiftTV — Ultra-Fast Android TV & Google TV Launcher" width="100%" />

<br />

[![GitHub Stars](https://img.shields.io/github/stars/shadowblazeFX/SwiftTV?style=for-the-badge&logo=github&color=38BDF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/shadowblazeFX/SwiftTV?style=for-the-badge&logo=android&color=34D399&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/shadowblazeFX/SwiftTV/total?style=for-the-badge&color=818CF8&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases)
[![APK Size](https://img.shields.io/badge/APK_Size-~310_KB-0EA5E9?style=for-the-badge&labelColor=0F172A)](https://github.com/shadowblazeFX/SwiftTV/releases/latest)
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
  <strong>SwiftTV</strong> is an ultra-lightweight, zero-bloat, ad-free Android TV &amp; Google TV launcher featuring a refined Apple tvOS obsidian-glass 1/5 Setup Sidebar with 1-click <strong>Connect ADB</strong> full auto-provisioning &amp; <strong>Turn Off ADB</strong> security toggle, official <strong>AerialViews</strong> Apple TV flyover screensaver with <strong>0 MB idle RAM</strong>, multi-source consensus Apple tvOS Weather, automatic update notifications, and ADB-free IPTV number dialing.
</p>

</div>

---

## 🎬 Live Demo

<div align="center">
  <img src="docs/media/swifttv-demo.gif" alt="SwiftTV v1.4.5 Live Demo — Refined 1/5 Setup Sidebar with Connect ADB Auto-Setup & Turn Off ADB, Control Center, AerialViews Screensaver Preview, Apple tvOS Slate Weather, Apple TV Mode, and Simple Box IPTV Dial Pad" width="92%" />
  <br />
  <sub>
    <em>Captured directly from SwiftTV v1.4.5: Home Screen → Control Center (Setup &amp; Settings at Top) → Refined tvOS Obsidian 1/5 Setup Sidebar (Connect ADB Auto-Provision + Turn Off ADB) → AerialViews Screensaver Preview (0 MB Idle RAM) → Redesigned Apple tvOS Slate Weather → Simple Box IPTV Dial Pad</em>
    <br />
    📹 <a href="docs/media/swifttv-demo.mp4">Watch full-resolution 720p MP4 Demo Video</a>
  </sub>
</div>

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-home.png" alt="SwiftTV Home Screen Dark Cinema Mode" width="100%" />
      <br />
      <strong>Home Screen · Dark Cinema Mode</strong>
      <br />
      <sub>Clean 6-app frosted glass dock (no right-edge clutter), Continue / Trending / New in India shelves, live RAM &amp; Storage meters, subtle new-update banner, and direct Home Weather access.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-weather.png" alt="SwiftTV Redesigned Apple tvOS Midnight-Slate Weather" width="100%" />
      <br />
      <strong>Redesigned Apple tvOS Weather (0 MB Idle RAM)</strong>
      <br />
      <sub>Accuracy-filtered Android/Google location (≤ 25 km) + multi-provider HTTPS IP consensus eliminates wrong-city drift. Calm midnight-slate obsidian glass, hourly rain %, 6-day thermal bars, contextual hints, and 18-city neutral picker.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-setup.png" alt="SwiftTV Refined 1/5 Vertical Setup Sidebar with Connect ADB and Turn Off ADB" width="100%" />
      <br />
      <strong>Refined tvOS 1/5 Setup · ADB Auto-Setup &amp; Turn Off ADB</strong>
      <br />
      <sub>Pairing ADB in Step 1 automatically sets Default Home, safely disables stock launcher (restorable in Step 6), enables Accessibility, sets Screensaver &amp; 0.5× animations—then focuses <strong>Turn off ADB (Recommended)</strong> to secure your TV in 1 tap.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-control-center.png" alt="SwiftTV Control Center with Top Setup & Settings" width="100%" />
      <br />
      <strong>Control Center · Updates, Setup &amp; Settings at Top</strong>
      <br />
      <sub>Automatically surfaces <strong>Update available</strong> (when a new release is live) and <strong>Setup wizard</strong> (until finished) right above <strong>SwiftTV settings</strong>, followed by honest Clear RAM reporting (<code>0 MB</code> when nothing clearable) and FIFO Background Limit.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-appletv.png" alt="SwiftTV Apple TV Mode" width="100%" />
      <br />
      <strong>Apple TV Mode &amp; Per-App Channels</strong>
      <br />
      <sub>Instant per-app featured channel shelves with multi-channel switching, Day/Night themes, 9 live dock colours, and cyclic Neon focus rings.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-dialpad.png" alt="SwiftTV Simple Box IPTV Dial Pad" width="100%" />
      <br />
      <strong>Compact Simple Box IPTV Dial Pad</strong>
      <br />
      <sub>Symbol-only 1/3-smaller floating keypad (<code>123 / 456 / 789 / ★ 0 ↵</code>) with <code>LEANKEY</code> hardware key injection—dial channels inside TiviMate, OTT Navigator &amp; IPTV Smarters without ADB.</sub>
    </td>
  </tr>
</table>

---

## ✨ Key Features

| Area | What SwiftTV Delivers |
| :--- | :--- |
| **⚡ Ultra-Light · ~315 KB** | Zero external runtime libraries, cached Outfit fonts across every view, O(1) cached-drawable focus updates, and minimal RAM usage—fluid even on 1 GB–2 GB streaming sticks. |
| **🌍 AerialViews Screensaver (0 MB Idle RAM)** | Default Aerial screensaver streams official [theothernt/AerialViews](https://github.com/theothernt/AerialViews) Apple TV 1080p H.264 flyovers via hardware-decoded `SurfaceView` + `MediaPlayer`, detects the standalone AerialViews app if installed, and releases **100% of streams, bitmaps, playlists, and views when stopped (0 MB idle RAM)**. |
| **📐 Refined tvOS 1/5 Setup · Full ADB Auto-Setup & Turn Off ADB** | Neutral obsidian-glass 1/5 right sidebar leaves the **left 4/5 of the TV 100% live**. Tapping **Connect ADB** opens Android's official ***"Allow USB debugging?"*** popup, automatically sets **Default Home**, disables the stock launcher (1-tap restorable in Step 6), enables **Accessibility**, sets **Screensaver** + **Notifications** + **0.5× animations**, and immediately highlights **Turn off ADB** so your TV stays locked down. |
| **🌤️ Accurate Apple tvOS Weather (0 MB Idle RAM)** | Combines accuracy-filtered (`≤ 25 km`) Android/Google `LocationManager` + `Geocoder` with **multi-provider HTTPS IP consensus** (`ipinfo.io`, `ipwho.is`, `freeipapi.com`, `get.geojs.io`) filtered by TV region/country to stop wrong-city ISP drift—presented in calm midnight-slate obsidian glass with 18-city picker and 0 MB idle RAM when closed. |
| **🔔 Automatic Update Notifications (0 MB Idle RAM)** | Quietly checks GitHub Releases every 6 hours while active and surfaces a subtle top-of-Home notice + top-of-Control-Center **`Update available · vX.Y.Z`** 1-click installer whenever a newer release ships—zero background services and 0 MB idle RAM when up to date. |
| **🎛️ Smart Top Control Center** | **Update available** (when new) and **Setup wizard** (until finished) appear right above **SwiftTV settings**, followed by honest **Clear RAM now** (`0 MB` when nothing is clearable), FIFO Background Apps Limit (Rec. 2), and instant Screensaver preview. |
| **🏠 4 Home Modes & 2 Dock Edge Behaviours** | **Normal**, **Apple TV**, **Ultra Fast**, and **Custom** modes; 9 live dock colours; 3 dock styles; clean dock with no extra right-edge button—choose **Auto go All Apps** (default) or **Cyclic wrap** at the dock edges. |
| **📺 Simple Box IPTV Dial Pad** | Compact symbol-only floating keypad (`123 / 456 / 789 / ★ 0 ↵`) powered by LeanKeyboard's IME bridge—zero ADB, zero root, 0 MB idle RAM when closed. |
| **🗂️ Cyclic Categories & Pro Wi-Fi** | Seamless cyclic D-pad wrapping across All Apps categories (`All → Streaming → Live TV → Games → Tools → All`). Pro Wi-Fi indicator glows **emerald green** on strong signal/Ethernet, **warm orange** on fair/weak signal, and shows a crisp `/` slash when offline. |
| **🔄 Built-in Self-Updater & Backup** | Verified GitHub Releases self-updater (`SwiftTV settings → Updates`) plus 1-click local JSON backup/restore (`Downloads/SwiftTV-backup.json`). |

---

## 🔢 ADB-Free IPTV Dial Pad

Modern TV &amp; streaming remotes omit physical `0–9` buttons. **SwiftTV** includes a single, ultra-clean **Simple Box** floating keypad powered by a **zero-ADB LeanKeyboard IME bridge**:

```text
  1   2   3
  4  [5]  6
  7   8   9
  ★   0   ↵
```

- Starts centered on **`5`**—navigate with D-pad and press **OK** to queue digits.
- Tap **`★`** to save or cycle favorite channels.
- Tap **`↵`** (or pause briefly) to automatically hide the overlay first and dial each digit cleanly one-by-one into your IPTV player.

### 2-Step Setup for IPTV Apps (No ADB, No Root)
1. Open **Control Center → Remote &amp; IPTV pad → IPTV key input (LeanKeyboard)**.
2. Tap **Install from Play Store** (or **Direct APK install (GitHub)** right inside SwiftTV), then tap **Set as default keyboard** and select **LeanKeyboard**.
3. Tap **Toggle key (Enable / Disable)** and press any spare remote button to summon/dismiss the Dial Pad inside TiviMate, OTT Navigator, IPTV Smarters, Televizo, Sparkle TV, and more.

---

## 📥 Installation

1. Download **`SwiftTV-v1.4.5.apk`** (or `swifttv.apk`) from the [**Latest Release**](https://github.com/shadowblazeFX/SwiftTV/releases/latest).
2. Install on your Android TV / Google TV using **Downloader**, **Send Files to TV**, USB drive, or ADB:
   ```bash
   adb install -r SwiftTV-v1.4.5.apk
   ```
3. Launch **SwiftTV** and breeze through the fast **1/5 Setup Sidebar** (press **OK** on **Continue** to move right through, or press **Up** to customize any step; choose **Maybe later** anytime):
   - Tap **Connect ADB** to trigger Android's official ***"Allow USB debugging?"*** popup right on your TV—SwiftTV automatically sets Default Home, disables the stock launcher (restorable in Step 6), enables Accessibility, sets Screensaver + 0.5× speed, and then highlights **Turn off ADB** so you can lock debugging back off in 1 click.
   - *(Optional)* Enable Location permission once when opening Weather for exact GPS/network pinpointing, or choose from 18 built-in cities + Phone QR inside the Weather screen.

> **Google Play Store**: Official Play Store release is planned. Until then, signed release APKs are published exclusively on this repository's [**Releases**](https://github.com/shadowblazeFX/SwiftTV/releases) page.

---

<details>
<summary><strong>❓ FAQ &amp; Quick Tips</strong></summary>

- **How does Connect ADB work without a PC?** Turn on USB Debugging in Android TV Developer Options once, then tap **Connect ADB** inside SwiftTV Setup. SwiftTV's built-in loopback ADB client sends a real RSA handshake to `127.0.0.1:5555` so Android TV displays its official ***"Allow USB debugging?"*** prompt right on screen—tap **Allow** and SwiftTV sets Default Home, disables the stock launcher safely, enables Accessibility &amp; Screensaver, and prompts you to tap **Turn off ADB** right away.
- **How do I restore the stock TV launcher later?** Open **Setup wizard → Step 6 (Default Home) → Stock launcher** and press OK to re-enable it cleanly at any time.
- **How do I inspect hourly/daily Weather or change cities?** Highlight the **Weather** pill on the top-left of Home and press **OK**. Press **D-pad Down** to inspect each hourly slot (with rain %) and 6-day forecast row, or select **City** / **°C / °F** in the top-right segmented bar.
- **How do I open Recent Apps?** Double-press the **Home** button (or open **Control Center → Recent apps**). Press **Up** on any card to clear it immediately.
- **Does SwiftTV show ads or collect telemetry?** Never. SwiftTV is 100% ad-free and tracker-free.

</details>

---

## 🤝 Credits

**SwiftTV** is created and maintained by [**shadowblazeFX**](https://github.com/shadowblazeFX) — Copyright © 2026 shadowblazeFX. **All Rights Reserved.**

SwiftTV gratefully acknowledges open-source tools, APIs, and inspiration from across the Android TV ecosystem (full third-party notices available inside the app under **SwiftTV settings → About**):

- **Third-Party Open-Source Projects &amp; Ecosystem**:
  [AerialViews](https://github.com/theothernt/AerialViews) ·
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
