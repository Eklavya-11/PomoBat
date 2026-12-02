<div align="center">
  <img alt="PomoBat" src="./images/logo.png" width="150px">
</div>
<div align="center">
  <img alt="PomoBat in action" src=".github/images/pomobat-screen.png" width="800px">
</div>
<p align="center">A clean and elegant Pomodoro timer for focused work.</p>

---

- [Overview](#overview)
- [Features](#features)
- [Statistics](#statistics)
- [Themes](#themes)
- [Install](#install)

## Overview

PomoBat is a lightweight, customizable Pomodoro timer designed to help you stay productive with a distraction-free and polished interface.

It’s built using [Tauri 2](https://tauri.app), [Rust](https://www.rust-lang.org), and [Svelte 5](https://svelte.dev).

## Features

- **Flexible timer settings** — adjust focus time, short/long breaks, and how many cycles trigger a long break  
- **Session tracking** — view daily, weekly, and lifetime stats with charts and a full 52-week heatmap  
- **Built-in themes (38 total)** — includes popular palettes like Dracula, Nord, Tokyo Night, Catppuccin, Gruvbox, Rose Pine, and more; adapts automatically to your system theme  
- **User-defined themes** — add a JSON file to the themes directory and see changes instantly without restarting  
- **Multi-language support** — available in 8 languages (English, Spanish, French, German, Japanese, Simplified Chinese, Turkish, Portuguese); auto-detects system language  
- **Global hotkeys** — manage the timer even when the app isn’t in focus  
- **Custom alert sounds** — swap default notifications with your own audio files  
- **Optional ticking audio** — enable or disable ticking separately for work and break sessions  
- **Live tray icon updates** — shows progress visually and reflects current state (active/paused/break)  
- **Run in background** — minimize or close to tray while keeping the timer active  
- **Native notifications** — receive system alerts when sessions change  
- **Compact layout** — simplified controls when the window is resized smaller  
- **Always-on-top mode** — keep the timer visible above other windows if needed  
- **WebSocket support** — optional local server for integrations, overlays, or automation  
- **Logging system** — rotating logs with quick access to the log directory  
- **Quotes Section** - Batman quotes
  
## Statistics

PomoBat records each completed session and presents insights across three perspectives:  
a daily breakdown (including hourly distribution), a weekly summary with streaks, and a year-long heatmap covering 52 weeks.

## Themes

The app includes 38 ready-to-use themes and also allows fully custom themes with instant updates.
For the complete theme list and instructions on creating your own, check [THEMES.md](./THEMES.md).

## Install

### Download

Get the latest version from the [releases](https://github.com/Eklavya-11/pomobat/releases) page.

Supported platforms:
- **Windows** (installer and standalone executable)  
- **macOS** (universal DMG)  
- **Linux** (`.deb` and AppImage)  

> **Note:** The app is not code-signed yet. Some operating systems may display a warning on first launch—this is normal and safe to bypass.

### Linux notes

**Tray icon on GNOME:**  
GNOME doesn’t include tray icon support by default. To enable it (Settings → System → Show in System Tray), install the [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/) extension and restart your session.

- Fedora: `sudo dnf install gnome-shell-extension-appindicator`  
- Debian/Ubuntu: already included  

Other environments like KDE Plasma, XFCE, Cinnamon, and MATE support tray icons out of the box.

### Homebrew (macOS)

```sh
brew install --cask pomobat
```

## Personal Customisation & Acknowledgements

PomoBat is a version I customised for my own workflow and productivity needs, with additional features, tweaks, and personal touches.
Special thanks to **Christopher Murphy** for the original project and inspiration that made this customisation possible.
