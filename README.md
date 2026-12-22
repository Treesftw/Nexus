<p align="center">
  <img src="icon.png" alt="Nexus icon" width="160">
</p>

<h1 align="center">Nexus</h1>

<p align="center"><em>Your game, your settings, your updates — looked after by one tiny launcher.</em></p>

<p align="center">
  <a href="https://github.com/Treesftw/Nexus/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Treesftw/Nexus?style=for-the-badge&color=%23ff5e7a"></a>
  <img alt="Platform: Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-2b7de9?style=for-the-badge&logo=windows&logoColor=white">
  <img alt="Single file, no installer" src="https://img.shields.io/badge/Single%20EXE-No%20installer-36b37e?style=for-the-badge">
  <img alt="Signed and verified updates" src="https://img.shields.io/badge/Updates-Signed%20%26%20verified-f2a93b?style=for-the-badge">
</p>

---

Nexus is a single-file launcher for players who already have the game and its graphics pack on their PC. It finds your folders, sets everything up, launches the game the way you like it, keeps the pack up to date, backs up your saves, and updates **itself** — no installer, nothing to configure by hand.

No game files are included. You bring your own copy; Nexus just makes it effortless to play.

## ✨ At a glance

| | |
|---|---|
| 🎮 **One-click play** | Pick a console-style mode, press **PLAY**, done |
| ⚙️ **Every setting in one place** | Resolution, frame rate, upscaling, picture fixes and more |
| 🔄 **Two kinds of updates** | The graphics pack *and* Nexus itself update from inside the app |
| 💾 **Automatic save backups** | Timestamped backups you can restore any time |
| 🧰 **Built-in repairs** | Verify, fix and diagnose problems without touching files yourself |
| 📴 **Works offline** | The newest stable builds travel inside the exe, ready to install |

---

## 🎮 Playing

- **Series X / Series S modes** — choose the console-style profile you want; your saved resolution is always respected and never silently rewritten.
- **One big PLAY button** — launches through the pack's own loader, with the game log live in the app while you play.
- **Stop button & session timer** — see how long you've been playing, and let Nexus save the session when you finish.

## ⚙️ Settings, without the config files

Everything lives in friendly menus instead of a text file:

- **Resolution** up to 4K, or leave the game's own size alone
- **Frame rate** — 30, 40, 60, any custom cap, or uncapped
- **Streaming budget** for texture detail, for cards with less memory
- **Add-ons you own** — tell Nexus which editions/packs you have licences for
- **Shader warm-up** — compile everything up front for the smoothest start, only what's needed, or on the fly
- **Upscalers & frame generation** are handled in the game's own menu, and your choices there are kept between sessions

## 🖼️ Picture & performance

- **Performance presets** — one-click *Quality*, *Balanced* and *Max FPS* looks
- **Borderless or windowed** display, your choice
- **Picture fixes** — turn off the vignette, fix the yellow-green tint, and optionally install visual filters (film grain, lens effects, heat haze, colour prompts)
- **Controller prompts** — Auto, PC, PS5 or Xbox button symbols, following your connected controller
- **Mouse & keyboard mode** for keyboard players

## 🔧 Maintenance & repairs

- **Graphics fix** — selects your high-performance GPU and configures the shader heap
- **Verify install** — checks every pack file and re-fetches anything missing or damaged
- **Repair files** — compares every file against the official build and restores any that differ
- **Clear shader cache** — a clean rebuild for stubborn stutter (shaders rebuild on next launch)
- **Last-launch triage** — after a crash or failed start, Nexus reads the log and tells you the likely cause in plain English
- **Live game log** and a **diagnostic report** you can copy and share when asking for help

## 🔄 Updates — the pack

- A **“New” badge** appears when a newer pack build exists; nothing installs until you click
- Optional **auto-update on launch** for the pack
- **Restore tab** — install *any* previously published build over your current one, with its changelog, to roll back or experiment
- Saves, settings, cache and upscalers are always kept
- Every installed archive is kept as a **checksum-verified local copy**, so a build can be reinstalled later even if it disappears from the internet

## 🚀 Updates — Nexus itself

Nexus updates *itself* from GitHub Releases, safely:

- At launch it checks a small signed manifest, then verifies the download's **signature, SHA-256 checksum and file integrity** before anything is replaced
- **Off (default):** a bar at the top of the app offers the update — **Download**, then **Restart to update**
- **On:** *Settings → Automatic launcher updates* does it all at launch by itself — and politely waits if the game is currently running
- The swap keeps the old file as a fallback until the new one is proven running

> **Coming from an older copy?** Replace your `Nexus.exe` with the download below **once**. Older copies predate the update system and can't check in by themselves — after that one swap, every future version arrives inside the app.

## 💾 Save backups

- Timestamped save backups, taken automatically around play sessions
- Restore any backup from a list, with a health/signature check before restoring

## 🛡️ Safe by design

- Downloads are checked against their published **SHA-256 checksums** before use — optional components (upscalers, runtimes, filters) are individually verified and simply skipped if blocked
- Nexus **never** disables your antivirus, adds exclusions, or restores quarantined files for you
- If antivirus software blocks a download, the app stops *before* extracting anything and points you to Windows Security → Protection history, so the decision stays yours
- Builds carry the two newest stable pack releases **inside the exe**, so first-time setup works even with no internet

## 📍 Portable & tidy

- **Single exe, nothing to install** — no Rust, no SDK, no extras needed to run (just the WebView2 runtime that ships with Windows 11)
- Paths are detected automatically, stored per-user, and can be changed in *Settings → Paths* — or moved as a whole folder, saves and settings included
- Optional **NEXUS_PACK / NEXUS_GAME** environment overrides for unusual setups
- **Start with Windows**, **start minimised to tray**, and **on-close** behaviour (Ask / Tray / Quit) are all yours to choose

---

## 📥 Getting started

1. Download **`Nexus.exe`** from the [latest release](https://github.com/Treesftw/Nexus/releases/latest) — that's the whole app
2. Run it. If your game and pack folders can't be found, a first-run setup asks where they are (or downloads a fresh pack from its official release and points it at your game, fetching the needed runtimes/upscalers for you)
3. Press **PLAY**

**Requirements:** Windows 10/11 (64-bit) and your own copy of the game. The [WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2) is needed to run the window — it already ships with Windows 11 and modern Windows 10.

**Verify your download:** every release ships with `SHA256SUMS.txt` beside the exe, so you can confirm you received exactly the published file.

---

<p align="center"><em>Nexus — set it up once, then just press PLAY.</em></p>
