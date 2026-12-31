<div align="center">

# ScreenEdge

**Tactile key bump animations & an iPhone-style Volume / Brightness HUD for macOS.**

[![Latest Release](https://img.shields.io/github/v/release/IkyGit/screenedge-releases?style=flat-square&color=2563EB)](https://github.com/IkyGit/screenedge-releases/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-14%2B%20Universal-111827?style=flat-square&logo=apple)](https://github.com/IkyGit/screenedge-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/IkyGit/screenedge-releases/total?style=flat-square&color=16A34A)](https://github.com/IkyGit/screenedge-releases/releases)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/Ikyyyy)


[Download Latest (`.dmg`)](https://github.com/IkyGit/screenedge-releases/releases/latest/download/ScreenEdge.dmg) · [All Releases](https://github.com/IkyGit/screenedge-releases/releases) · [Report a Bug](https://github.com/IkyGit/screenedge-releases/issues) · [Buy Me a Coffee](https://buymeacoffee.com/Ikyyyy)



</div>

---

## Features

- **Physical Key Bump** — Smooth curved edge bumps aligned with your Mac's top-row keys (`F1–F2` Brightness, `F10` Mute, `F11–F12` Volume), with customizable height, width, and peak flatness.
- **iPhone-Style Level HUD** — Crisp floating glass capsules with dynamic SF Symbols, live system volume/brightness tracking, and rubber-band animation at `0%` / `100%`.
- **Hide Native macOS HUD** — Optional toggle to intercept Volume, Brightness, and Mute keys so the stock macOS overlay stays hidden.
- **Glass Styles** — Switch between **Clear**, **Regular**, and **Var 11**, plus sliders for **Extra Blur** and **Dark Tint**.
- **Mute Effects** — Choose between **Genie** and **Icon** animations.
- **Rounded Screen Frame** — Optional corner rounding with adjustable Top Radius, Bottom Radius, and Edge Inset.
- **External Display Aware** — Set Display Mode to **Auto**, **Built-in**, or **External** (bumps automatically turn off on external monitors).
- **Low Overhead** — Animations stop completely when idle to save CPU & battery.
- **Built-In Auto-Updater** — Checks GitHub Releases automatically every 6 hours (or manually via **Check Update**), verifying SHA-256 checksum, bundle ID, and code signature with automatic rollback on failure.
- **Launch at Login** — Quick toggle directly from the Setup Guide.

---

## Requirements

- **macOS 14.0 (Sonoma)** or later
- **Apple Silicon** or **Intel** Mac (Universal binary)

---

## Installation

1. Download **`ScreenEdge.dmg`** from the [latest release](https://github.com/IkyGit/screenedge-releases/releases/latest/download/ScreenEdge.dmg).
2. Open the `.dmg` and drag **`ScreenEdge.app`** into **`Applications`**.
3. Open **ScreenEdge** from Applications.
   - Because this app is self-signed (not notarized by Apple), macOS Gatekeeper may block the first launch.
   - Click **Done** → open **System Settings → Privacy & Security** → scroll down → click **Open Anyway** → confirm with password / Touch ID.
4. Follow the **Setup Guide** window to grant **Accessibility** permission (required to detect media keys and draw the HUD).
5. *(Optional)* Toggle **Launch at Login** inside the Setup Guide.

> **Updating:** Existing users do **not** need to re-download the `.dmg`. Open the menu bar icon and click **Check Update** (or accept the update prompt when a new version appears).

---

## Default Settings

| Section | Setting | Default |
| :--- | :--- | :--- |
| **Screen Edge** | Bottom / Top Radius · Edge Inset | `20` / `20` / `0 pt` |
| **Key Bump** | Height · Width · Peak Flatness | `8 pt` · `60 pt` · `48%` |
| **Display** | Display Mode | `Auto` |
| **HUD & Glass** | Level HUD · Hide System HUD | `On` · `On` |
| **Appearance** | Mute Effect · Glass Style | `Genie` · `Var 11` |

> **Tip:** Hold **`Option (⌥)`** while opening the menu bar popover to reveal **View Log**.

---

## Troubleshooting

- **Keys don't trigger bumps or HUD:** Make sure **ScreenEdge** is toggled **On** in **System Settings → Privacy & Security → Accessibility**, then restart the app.
- **App moved / relocated prompt:** Always run `ScreenEdge.app` from `/Applications` so **Launch at Login** and **Auto-Update** work properly.
- **Update failed:** Check `/tmp/screenedge_updater.log` or download the latest `.dmg` manually from the [Releases](https://github.com/IkyGit/screenedge-releases/releases) page.
- **Native macOS HUD still shows:** Ensure **Hide macOS System HUD** is turned on in the menu bar popover.

---

## Support

If you enjoy using this app and find it helpful, consider buying me a coffee! It helps keep the app free and actively maintained.

<a href="https://buymeacoffee.com/Ikyyyy" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="42">
</a>

---

## Distribution Notes

This repository hosts compiled release artifacts only (`.dmg` and `.zip`). Source code is kept private. `ScreenEdge.zip` is used exclusively by the built-in auto-updater; new users should download `ScreenEdge.dmg`.
