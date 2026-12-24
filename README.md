<div align="center">

![MARIUS Logo](logo.png)

</div>

---

# MARIUS Board Configurator

<div align="center">

![Version](https://img.shields.io/badge/version-3.8-yellow)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-blue)
![Windows](https://img.shields.io/badge/Windows-10%2F11-blue)
![License](https://img.shields.io/badge/license-Proprietary-red)

**All-in-one configurator for MARIUS controllers — Controller Setup, USB Latency Analyzer, polling tools and more**

Official Application by [@EODBruz](https://github.com/EODBruz)

</div>

---

## 🚀 Quick Install (New Users)

### Method 1: One-Liner (Recommended)

Open PowerShell and paste:

Main app:
```powershell
iwr -useb https://raw.githubusercontent.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/main/MARIUS.ps1 | iex
```

Lite edition:
```powershell
iwr -useb https://raw.githubusercontent.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/main/MARIUSLite.ps1 | iex
```

No downloads, no security prompts — runs instantly and installs itself automatically.

### Method 2: BAT Launcher

1. Download [Launch_MARIUS.bat](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/raw/main/Launch_MARIUS.bat)
2. Double-click the file

The launcher downloads and runs the latest version automatically.

### Method 3: Desktop Shortcut

Created automatically on first run. It launches the installed script at `%APPDATA%\MARIUS\MARIUS.ps1` with no PowerShell window.

### Method 4: Direct Script Download

1. Download `MARIUS.ps1` from [GitHub](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR)
2. Right-click → **Run with PowerShell**
3. When prompted press **R** then Enter to run once

---

## 🗑️ Uninstall

```powershell
iwr -useb https://raw.githubusercontent.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/main/MARIUS_Uninstall.ps1 | iex
```

**What the uninstaller removes:**
- `%APPDATA%\MARIUS` folder (script and icon)
- Desktop shortcut
- Start Menu shortcut and folder
- Any leftover temp update files in `%TEMP%`

---

## ✨ Features

### 🎮 Main Menu

A dark-themed GUI with RGB border animation. Press **Escape** to exit.

| Tile | Action |
|------|--------|
| **Controller Setup** | Calibrate and configure your controller. A switch on the tile picks [Standard](https://devsetup.mariusheier.com/) or [SEIDR (closed beta)](https://devsetup.mariusboard.com/), and the choice is saved |
| **Joystick Tester** | Opens [hardwaretester.com/gamepad](https://hardwaretester.com/gamepad) — test inputs, buttons and stick precision |
| **Polling Rate Checker** | Opens the polling rate checker at tools.mariusheier.com |
| **Firmware Updater** | Opens [update.mariusheier.com](https://update.mariusheier.com/) — update to latest or beta firmware |
| **Beta Portal** | Opens [beta.mariusheier.com](https://beta.mariusheier.com/) — enroll in early firmware access |
| **Marius Toolbox** | Opens the Toolbox submenu |
| **USB Latency Analyzer** | Shows the path between each input device and your CPU |
| **Creator Twitter** | Opens [@mariusheier](https://x.com/mariusheier) on X |
| **Update Script** | Downloads and installs the latest version |
| **App Information** | App details, developer info and the full license agreement |
| **Exit** | Closes the application |

### 🧰 Marius Toolbox

| Tile | Action |
|------|--------|
| **Auto Calibration** | Edit your controller's calibration config (xMin/yMin/xMax/yMax) for better stick results |
| **DeepPoll** | Measures USB polling rate with microsecond precision using kernel-level ETW tracing (requires admin) |
| **DeepLog** | Logs USB input events with microsecond timestamps (requires admin) |
| **Join Marius Discord** | Opens the Marius community Discord |
| **Troubleshooting** | Common issues and solutions for MARIUS controllers |
| **FR33THY Ultimate Optimization Guide** | Opens [FR33THY/Ultimate](https://github.com/FR33THYFR33THY/Ultimate) — optimise and debloat Windows |
| **Setup Guide By Parasite** | Legacy option — manually set up your sticks/controller |
| **EODBruz Socials** | Opens [linktr.ee/EODBruz](https://linktr.ee/EODBruz) |
| **Back** | Returns to the main menu |

### 🔄 Updating

Click **Update Script**. The app gets the latest release from the GitHub Releases API, checks the file is larger than 10 KB, swaps it in and relaunches. If the release has no `.ps1` asset, it downloads from the `main` branch instead.

### 🖥️ Auto Install & Shortcuts

On first run the script copies itself to `%APPDATA%\MARIUS\MARIUS.ps1`, extracts the MBC icon, and creates Desktop and Start Menu shortcuts.

### 🎵 Background Music

Music is **muted by default** at 38% volume. Use the speaker icon and slider at the bottom right. Settings are saved to `%APPDATA%\MARIUS\Settings.ini` and kept through updates.

---

## 📊 USB Latency Analyzer

Click **USB Latency Analyzer**, then **SCAN USB DEVICES**.

```
🟢  0 CHIPS — Direct to CPU          (BEST — lowest latency)
🟠  1 CHIP  — Chipset or one hub     (GOOD)
🔴  2+ CHIPS — Extra hops            (try another port)
```

The count describes the path to the CPU. It does not measure latency; use DeepPoll to check your actual polling rate.

### Supported Hardware

**Intel** — CPU and chipset USB controllers, plus Thunderbolt 3/4/5

**AMD** — CPU and chipset USB controllers across Ryzen desktop, mobile and Steam Deck

**Add-in controllers** — ASMedia, VIA, Renesas and Fresco Logic

Unknown controllers are marked **unverified**, counted as one chip, and shown with their `vendor:device` ID. Please include that ID in a bug report.

**Known limits:** X670/X670E boards chain two chipsets, so some ports show 1 chip when the real path is 2. Add-in cards are always counted as 1 chip.

---

## 🌐 Browser Support

Browser tiles open in app mode using your default browser if it supports it, otherwise Chrome, Edge, Brave, Vivaldi or Arc. Opera and Opera GX open normal windows. If none is found, the Windows default URL handler is used.

---

## 📋 Requirements

- Windows 10 or 11 (PowerShell 5.1 included)
- Windows 8/8.1/7 need a manual PowerShell 5.1 upgrade
- Administrator rights only for DeepPoll and DeepLog

---

## 🔧 Troubleshooting

**Execution policy error** — use the one-liner or BAT launcher.

**Script won't run** — check `$PSVersionTable.PSVersion` is 5.1 or higher.

**Analyzer shows no devices** — make sure they're plugged in and working, then try running as administrator.

**Browser doesn't open** — install a Chromium browser for app-mode windows.

**Update not appearing** — check your connection. If it still fails, uninstall and reinstall with the one-liner. Never use letters in version numbers.

**GameBar popup fix from an older version** — v3.8 no longer includes it or its restore option. If you applied it and want GameBar back, run the restore from your old version before updating.

### Reporting a bug

Please include:

1. Script version and Windows version
2. CPU and motherboard or laptop model
3. What you clicked, what happened, and a screenshot
4. For analyzer issues: the port used, any hub or dock, and the `vendor:device` ID if shown
5. `update.log` and `Settings.ini` from `%APPDATA%\MARIUS`

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/issues)
- **Developer:** [@EODBruz on GitHub](https://github.com/EODBruz)
- **Discord:** [Join the Marius Community](https://discord.gg/zDkNxusajK)

---

## 📝 Files in This Repo

- `MARIUS.ps1` — Main script (v3.8) with embedded MBC icon and USB controller database
- `MARIUS_Uninstall.ps1` — Removes all files, shortcuts and folders
- `Launch_MARIUS.bat` — Double-click launcher
- `README.md` — This file
- `logo.png` — MARIUS logo
- `Title.png` — Title banner shown inside the app
- `MMusic.mp3` — Background music, cached to `%APPDATA%\MARIUS` on first run

---

## ❓ FAQ

**"Security warning — Do you want to run this script?"**
Normal for downloaded PowerShell scripts. Press **R** to run once, or use the one-liner or BAT launcher.

**"Is this safe?"**
The script is open source, so you can read every line on GitHub. It installs itself to `%APPDATA%\MARIUS` and creates shortcuts. DeepPoll and DeepLog download separate programs and ask for admin rights.

**"Is this an official app?"**
Yes, developed and maintained by @EODBruz. Only versions from the official GitHub repository are official.

---

## 📋 Changelog

### v3.8
- **Controller Setup** — Setup Controller and SEIDR are now one tile with a Standard / SEIDR switch that remembers your choice
- **Beta Portal** moved from the Marius Toolbox to the main menu, below Firmware Updater
- **Marius Toolbox** moved above USB Latency Analyzer
- Removed **GameBar Notification Removal** and all related code
- Removed the **HORNS** tile
- **USB Latency Analyzer:**
  - Identical controllers are listed separately, and one controller is no longer listed twice
  - Hubs are detected by driver and USB class instead of by name
  - Faster device tree scan
  - Many more Intel, AMD and add-in controller IDs
  - Unknown controllers are marked unverified and show their ID
  - Clearer chip count wording
- Script cleanup and settings save hardening

### v3.7.7
- Replaced **Setup Guide By Parasite** on the main menu with **HORNS** (horns.fyi), an unofficial third-party tool
- Moved the Parasite guide into the Marius Toolbox as a legacy option
- Added **EODBruz Socials** to Marius Toolbox
- Removed **Uninstall HIDUSBF** and **HID Telemetry Diagnostic Tool** from Marius Toolbox

### v3.7.6
- Added **Uninstall HIDUSBF** to Marius Toolbox
- Auto Calibration stick buttons expanded to ±2/±5/±10/±20
- Fixed devices behind a hub never being detected in the USB Latency Analyzer
- Reordered Marius Toolbox
- Re-enabled the USB Latency Analyzer tile

### v3.7.5
- **Auto Calibration** is now a full release feature
- Added **DeepLog**
- DeepPoll and DeepLog now auto-update from GitHub releases
- Tool version tracking moved to `Settings.ini`

### v3.7.4
- General improvements and stability updates
- Added **Auto Calibration (Beta)**

### v3.7.3
- Added **DeepPoll**, launched in a separate window to avoid admin permission conflicts

### v3.7.2
- Fixed background music starting twice on launch

### v3.7.1
- Fixed volume slider alignment
- Removed the RGB glow around the speaker icon
- Fixed Troubleshooting window RGB border flickering
- Removed the X button from Troubleshooting (close with OK or Escape)
- Shifted the credits text

### v3.7
- Added **Background Music** with mute button and volume slider
- Added **Troubleshooting** and **DeepPoll** to Marius Toolbox

### v3.6
- Added **HID Telemetry Diagnostic Tool** by [@TheQuest818](https://github.com/TheQuest818)
- Moved **USB Latency Analyzer** back to the main menu
- Added **Join Marius Discord**
- Removed the silent auto-updater; updates are manual via **Update Script**

### v3.5
- General updates and improvements

### v3.4
- Added **App Information** with full EULA
- Moved **Beta Portal** into the Marius Toolbox
- Updated RGB border animation speed

### v3.3
- Added **FR33THY Ultimate Optimization Guide**
- Fixed the RGB border not cycling in the Marius Toolbox
- Made the Marius Toolbox window more compact

### v3.2
- Added the **Marius Toolbox** submenu
- Improved updater fallback for releases without `.ps1` assets

### v3.1
- Initial public release with USB Latency Analyzer V3, auto-updater and embedded MBC icon

---

## 🙏 Credits

| Role | Contributor |
|------|-------------|
| **App Creator** | [@mariusheier](https://x.com/mariusheier) — Creator of the MARIUS Board |
| **Script Developer** | [@EODBruz](https://github.com/EODBruz) — PowerShell development and tooling |
| **Optimization Scripts** | [FR33THY](https://github.com/FR33THYFR33THY/Ultimate) — Ultimate Windows optimization guide |

---

## ⚖️ License Agreement

**Copyright (c) 2026 @EODBruz. All rights reserved.**

This is an official application developed and maintained by @EODBruz. By using this software you agree to the following terms:

**1. Grant of License**
This software is provided free of charge for personal, non-commercial use. You are granted a non-exclusive, non-transferable licence to run this script on any Windows machine you own or control.

**2. Restrictions**
You may NOT:
- Redistribute, resell, or sublicence this software or any modified version without prior written permission from @EODBruz
- Remove or alter any copyright notices or credits contained within the script
- Claim authorship or ownership of this software or any portion thereof
- Use this software to develop a competing product without explicit consent

**3. Modifications**
You may modify this script for personal use only. Any publicly distributed fork or derivative must clearly credit @EODBruz and must not be presented as an official release.

**4. Official Status**
Only versions distributed via the official repository at [github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR) are considered official. @EODBruz accepts no responsibility for modified or unofficial copies.

**5. No Warranty**
This software is provided "AS IS" without warranty of any kind. @EODBruz shall not be liable for any damages arising from the use or inability to use this software.

**6. Termination**
This licence is effective until terminated. Your rights under this licence will terminate automatically if you fail to comply with any of its terms.

**7. Governing Law**
This agreement shall be governed by applicable international software licensing standards. Any disputes shall be resolved in good faith between the parties involved.

By continuing to use this software, you confirm that you have read, understood, and accept all terms of this agreement.

---

<div align="center">

**Optimize your USB ports. Minimize your latency. Maximize your performance.** 🎮⚡

[⭐ Star this repo](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR) | [🐛 Report Bug](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/issues) | [✨ Request Feature](https://github.com/EODBruz/MARIUS-BOARD-CONFIGURATOR/issues) | [💬 Discord](https://discord.gg/zDkNxusajK)

---

*Copyright (c) 2026 @EODBruz. All rights reserved. Unauthorised redistribution or modification is prohibited.*

</div>
