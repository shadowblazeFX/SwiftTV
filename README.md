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
  <strong>SwiftTV</strong> is an ultra-lightweight, zero-bloat, ad-free Android TV &amp; Google TV launcher featuring a refined Apple tvOS obsidian-glass 1/5 Setup Sidebar with 1-click native <strong>Connect ADB</strong> system popup pairing, official <strong>AerialViews</strong> Apple TV flyover screensaver with <strong>0 MB idle RAM</strong>, official Google/Android location-backed tvOS Weather, and ADB-free IPTV number dialing.
</p>

</div>

---

## 🎬 Live Demo

<div align="center">
  <img src="docs/media/swifttv-demo.gif" alt="SwiftTV v1.4.3 Live Demo — Refined 1/5 Setup Sidebar with Connect ADB Popup, Control Center, AerialViews Screensaver Preview, Official-Location tvOS Weather, Apple TV Mode, and Simple Box IPTV Dial Pad" width="92%" />
  <br />
  <sub>
    <em>Captured directly from SwiftTV v1.4.3: Home Screen → Control Center (Setup &amp; Settings at Top) → Refined tvOS Obsidian 1/5 Setup Sidebar (Connect ADB System Popup + Fast Continue Focus) → AerialViews Screensaver Preview (0 MB Idle RAM) → Auto-Location tvOS Weather → Simple Box IPTV Dial Pad</em>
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
      <sub>Clean 6-app frosted glass dock (no right-edge clutter), Continue / Trending / New in India shelves, live RAM &amp; Storage meters, and direct Home Weather access.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-weather.png" alt="SwiftTV Official-Location tvOS Weather" width="100%" />
      <br />
      <strong>Google/Android-Location tvOS Weather (0 MB Idle RAM)</strong>
      <br />
      <sub>Uses official Android/Google <code>LocationManager</code> (Fused / Network / GPS) + official <code>Geocoder</code> for exact local city &amp; temperature, D-pad inspectable 8-hour strip &amp; 6-day thermal bars, built-in 12-city picker, °C / °F toggle, and zero idle background threads.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-setup.png" alt="SwiftTV Refined 1/5 Vertical Setup Sidebar" width="100%" />
      <br />
      <strong>Refined tvOS 1/5 Setup Sidebar &amp; Connect ADB Popup</strong>
      <br />
      <sub>Apple tvOS neutral obsidian glass with crisp white focus, unobstructed left 4/5 live screen, persistent <strong>Continue</strong> focus for fast setup, calm <strong>Maybe later</strong> footer, stub-safe Accessibility shortcut, and native <strong>Connect ADB</strong> that pops up Android's official <em>"Allow USB debugging?"</em> dialog directly on TV.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/demo-control-center.png" alt="SwiftTV Control Center with Top Setup & Settings" width="100%" />
      <br />
      <strong>Control Center · Setup &amp; Settings at Top</strong>
      <br />
      <sub>Setup wizard appears at the very top until completed, followed directly by SwiftTV settings, honest Clear RAM reporting (<code>0 MB</code> when nothing clearable), FIFO Background Limit (Rec. 2), and instant Aerial Screensaver launch.</sub>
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
| **⚡ Ultra-Light · ~310 KB** | Zero external runtime libraries, cached Outfit fonts across every view, O(1) cached-drawable focus updates, and minimal RAM usage—fluid even on 1 GB–2 GB streaming sticks. |
| **🌍 AerialViews Screensaver (0 MB Idle RAM)** | Default Aerial screensaver streams official [theothernt/AerialViews](https://github.com/theothernt/AerialViews) Apple TV 1080p H.264 flyovers via hardware-decoded `SurfaceView` + `MediaPlayer`, also integrates seamlessly if the standalone AerialViews app is installed, and releases **100% of streams, bitmaps, playlists, and views when stopped (0 MB idle RAM)**. |
| **📐 Refined tvOS 1/5 Setup & Native Connect ADB** | Neutral obsidian-glass 1/5 right sidebar leaves the **left 4/5 of the TV 100% live**. Focus stays on **Continue** for fast setup with a calm **Maybe later** option. Step 1 features a stub-safe **Accessibility** launcher (no *"No application can handle"* errors) and a native pure-Java **Connect ADB** client that triggers Android TV's official ***"Allow USB debugging?"*** system popup directly on screen. |
| **🌤️ Google/Android-Location Weather (0 MB Idle RAM)** | Resolves your exact city and local temperature using official Android/Google `LocationManager` (`FUSED_PROVIDER` / `NETWORK_PROVIDER` / `GPS_PROVIDER` with single 5 s live fix) + official `android.location.Geocoder`, removing distant-airport METAR drift and shutting down all worker threads and overlay memory when closed. |
| **🎛️ Smart Top Control Center** | **Setup wizard** sits at the very top of Control Center until finished, with **SwiftTV settings** right below it—followed by honest **Clear RAM now** (`0 MB` when nothing is clearable), FIFO Background Apps Limit (Rec. 2), and instant Screensaver preview. |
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

1. Download **`SwiftTV-v1.4.3.apk`** (or `swifttv.apk`) from the [**Latest Release**](https://github.com/shadowblazeFX/SwiftTV/releases/latest).
2. Install on your Android TV / Google TV using **Downloader**, **Send Files to TV**, USB drive, or ADB:
   ```bash
   adb install -r SwiftTV-v1.4.3.apk
   ```
3. Launch **SwiftTV** and breeze through the fast **1/5 Setup Sidebar** (press **OK** on **Continue** to move right through, or press **Up** to customize any step; choose **Maybe later** anytime):
   - Tap **Accessibility** (recommended) or **Connect ADB** to trigger Android's official ***"Allow USB debugging?"*** popup right on your TV and configure Screensaver + permissions automatically.
   - *(Optional)* Enable Location permission once when opening Weather so Google/Android location pinpoints your exact city.

> **Google Play Store**: Official Play Store release is planned. Until then, signed release APKs are published exclusively on this repository's [**Releases**](https://github.com/shadowblazeFX/SwiftTV/releases) page.

---

<details>
<summary><strong>❓ FAQ &amp; Quick Tips</strong></summary>

- **How does Connect ADB work without a PC?** Turn on USB Debugging in Android TV Developer Options once, then tap **Connect ADB** inside SwiftTV Setup. SwiftTV's built-in loopback ADB client sends a real RSA handshake to `127.0.0.1:5555` so Android TV displays its official ***"Allow USB debugging?"*** prompt right on screen—tap **Allow** and SwiftTV configures itself automatically.
- **How do I inspect hourly/daily Weather or change cities?** Highlight the **Weather** pill on the top-left of Home and press **OK**. Press **D-pad Down** to inspect each hourly slot (with rain %) and 6-day forecast row, or select **City** / **Unit: °C / °F** in the top bar.
- **How do I open Recent Apps?** Double-press the **Home** button (or open **Control Center → Recent apps**). Press **Up** on any card to clear it immediately.
- **How do I re-run Setup?** Open **Control Center → Setup wizard** (or **SwiftTV settings → Setup wizard**) anytime.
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
