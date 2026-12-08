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
  <strong>SwiftTV</strong> is an ultra-lightweight, zero-bloat, ad-free Android TV &amp; Google TV home screen engineered for instant responsiveness, a 1/5-width live Setup Sidebar with direct ADB &amp; Accessibility tools, default low-RAM Aerial screensaver with native preview, 0 MB idle-RAM Auto-Location tvOS Weather, and ADB-free IPTV number dialing.
</p>

</div>

---

## 🎬 Live Demo

<div align="center">
  <img src="docs/media/swifttv-demo.gif" alt="SwiftTV v1.4.2 Live Demo — 1/5 Setup Sidebar, Control Center with Top Settings & Setup, Aerial Screensaver Preview, Auto-Location tvOS Weather, Apple TV Mode, and Simple Box IPTV Dial Pad" width="92%" />
  <br />
  <sub>
    <em>Captured directly from SwiftTV v1.4.2: Home Screen → Control Center (Setup &amp; Settings at Top) → 1/5 Live Setup Sidebar (Access &amp; ADB First) → Default Low-RAM Aerial Screensaver Preview → Auto-Location tvOS Weather → Simple Box IPTV Dial Pad</em>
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
      <img src="docs/media/demo-weather.png" alt="SwiftTV Interactive Auto-Location tvOS Weather" width="100%" />
      <br />
      <strong>Auto-Location tvOS Weather (~0 MB Idle RAM)</strong>
      <br />
      <sub>Auto-detects your location via Android LocationManager + keyless HTTPS IP geolocation, D-pad inspectable 8-hour strip &amp; 6-day thermal bars, built-in 12-city picker, instant °C / °F toggle, and zero idle background threads.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/demo-setup.png" alt="SwiftTV 1/5 Vertical Setup Sidebar with Live 4/5 Preview" width="100%" />
      <br />
      <strong>1/5 Vertical Setup Sidebar · Live 4/5 Screen</strong>
      <br />
      <sub>Right-anchored 1/5 sidebar leaves the left 4/5 live while customizing: Step 1 Access &amp; ADB (direct Dev Options, TV LAN IP &amp; 1-tap ADB apply), Home Mode, Looks &amp; Dock, Aerial Screensaver (with inline manual TV guide &amp; live preview), Remote &amp; Default Home.</sub>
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
| **⚡ Ultra-Light · ~300 KB** | Zero heavy runtime libraries, cached Outfit fonts across every view (including Meters &amp; Screensaver), O(1) cached-drawable focus updates, and minimal RAM usage—fluid even on 1 GB–2 GB streaming sticks. |
| **🌤️ Auto-Location Weather (~0 MB Idle RAM)** | Auto-detects location via Android `LocationManager` + keyless HTTPS IP fallbacks. Shuts down its worker thread after 5 s idle and releases 100% of overlay views/drawables on close. Includes built-in 12-city picker, °C / °F toggle, and D-pad inspectable 8-hour &amp; 6-day forecasts. |
| **📐 1/5 Setup Sidebar &amp; Direct ADB** | Right-anchored 1/5 vertical bar keeps the **left 4/5 of the TV live** as you customize. Asks **Access &amp; ADB** in Step 1 (Accessibility recommended, direct Developer Options/Wireless Debugging opener, TV LAN IP, 1-tap ADB auto-apply), with inline **Manual TV Steps** whenever ADB is skipped or a TV blocks Screensaver redirects. |
| **🌍 Default Low-RAM Aerial Screensaver &amp; Preview** | Open-source-inspired **Aerial** drone flyovers are now default—hardware-decoded 1080p SDR streams via native `SurfaceView` + `MediaPlayer` (~0 Java heap overhead, instant offline ambient fallback) plus a 100% reliable in-app fullscreen **Screensaver Preview** that works on every Android 8–15 TV. |
| **🎛️ Smart Top Control Center** | **Setup wizard** sits at the very top of Control Center until finished, with **SwiftTV settings** right at the top for 1-click access—followed by honest **Clear RAM now** (`0 MB` when nothing is clearable), FIFO Background Apps Limit (Rec. 2), and instant Screensaver preview. |
| **🏠 4 Home Modes &amp; 2 Dock Edge Behaviours** | **Normal**, **Apple TV**, **Ultra Fast**, and **Custom** modes; 9 live dock colours; 3 dock styles; clean dock with no extra right-edge button—choose **Auto go All Apps** (default) or **Cyclic wrap** at the dock edges. |
| **📺 Simple Box IPTV Dial Pad** | Compact symbol-only floating keypad (`123 / 456 / 789 / ★ 0 ↵`) powered by LeanKeyboard's IME bridge—zero ADB, zero root, 0 MB idle RAM when closed. |
| **🗂️ Cyclic Categories &amp; Pro Wi-Fi** | Seamless cyclic D-pad wrapping across All Apps categories (`All → Streaming → Live TV → Games → Tools → All`). Pro Wi-Fi indicator glows **emerald green** on strong signal/Ethernet, **warm orange** on fair/weak signal, and shows a crisp `/` slash when offline. |
| **🔄 Built-in Self-Updater &amp; Backup** | Verified GitHub Releases self-updater (`SwiftTV settings → Updates`) plus 1-click local JSON backup/restore (`Downloads/SwiftTV-backup.json`). |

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

1. Download **`SwiftTV-v1.4.1.apk`** (or `swifttv.apk`) from the [**Latest Release**](https://github.com/shadowblazeFX/SwiftTV/releases/latest).
2. Install on your Android TV / Google TV using **Downloader**, **Send Files to TV**, USB drive, or ADB:
   ```bash
   adb install -r SwiftTV-v1.4.1.apk
   ```
3. Launch **SwiftTV** and walk through the skippable **First-Time Setup Studio** (you can re-open it anytime under **SwiftTV settings → Setup wizard**):
   - Turn on **Settings → Accessibility → SwiftTV** (recommended: routes **Home** directly to SwiftTV and enables Turn Off, Recent Apps, Remote Keys, and Dial Pad).
   - *(Optional)* Set **SwiftTV** as your TV's Screensaver and enable **Notification access** for Watch Next / Now Playing.

> **Google Play Store**: Official Play Store release is planned. Until then, signed release APKs are published exclusively on this repository's [**Releases**](https://github.com/shadowblazeFX/SwiftTV/releases) page.

---

<details>
<summary><strong>❓ FAQ &amp; Quick Tips</strong></summary>

- **How do I inspect hourly/daily Weather or change cities?** Highlight the **Weather** pill on the top-left of Home and press **OK**. Press **D-pad Down** to inspect each hourly slot (with rain %) and 6-day forecast row, or select **City** / **Unit: °C / °F** in the top bar.
- **How do I open Recent Apps?** Double-press the **Home** button (or open **Control Center → Recent apps**). Press **Up** on any card to clear it immediately.
- **How do I re-run First-Time Setup?** Open **SwiftTV settings → Setup wizard** anytime.
- **How do I go back to my TV's stock home screen?** Uninstall SwiftTV from **Settings → Apps → SwiftTV → Uninstall** (or turn off SwiftTV's Accessibility service).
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
